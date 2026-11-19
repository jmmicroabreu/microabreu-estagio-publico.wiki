Guia passo a passo para montar, **em laboratório**, um cluster PostgreSQL com **1 primário + 2 réplicas** e **Pgpool-II** com watchdog (IP virtual e failover automático).

> ⚠️ **Valores de exemplo.** Todos os IPs, nomes e palavras-passe entre `< >` têm de ser substituídos pelos do vosso laboratório. **Nunca** coloquem palavras-passe reais nesta wiki.
>
> Este guia segue o exemplo oficial *"Pgpool-II + Watchdog Setup Example"* da documentação do Pgpool-II. Em caso de dúvida, a documentação oficial prevalece. Validem cada passo no laboratório antes de o usarem noutro ambiente.

---

## 0. Ambiente de laboratório

| Servidor | Função | IP (exemplo) | `pgpool_node_id` |
| :--- | :--- | :--- | :---: |
| `server1` | PostgreSQL primário + Pgpool-II | `<ip_server1>` | 0 |
| `server2` | PostgreSQL réplica + Pgpool-II | `<ip_server2>` | 1 |
| `server3` | PostgreSQL réplica + Pgpool-II | `<ip_server3>` | 2 |
| — | **IP virtual (VIP)** das aplicações | `<vip>` | — |

- **Sistema operativo:** Linux da família RHEL (ex.: Oracle Linux, Rocky Linux, AlmaLinux) versão 9.
- **PostgreSQL:** 18 (pasta de dados `/var/lib/pgsql/18/data`).
- **Pgpool-II:** 4.7 (versão estável mais recente).
- Os 3 servidores estão na **mesma rede** e resolvem os nomes uns dos outros (DNS ou `/etc/hosts`).

### Portas a abrir na firewall

| Porta | Protocolo | Para quê |
| :--- | :--- | :--- |
| 5432 | TCP | PostgreSQL |
| 9999 | TCP | Pgpool-II (ligações das aplicações) |
| 9898 | TCP | PCP (gestão do Pgpool-II) |
| 9000 | TCP | Watchdog |
| 9694 | UDP | Heartbeat do watchdog |

```bash
# [todos os servidores]
sudo firewall-cmd --permanent --add-port={5432,9999,9898,9000}/tcp
sudo firewall-cmd --permanent --add-port=9694/udp
sudo firewall-cmd --reload
```

---

## 1. Instalar o PostgreSQL

```bash
# [todos os servidores] repositório oficial do PostgreSQL
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo dnf -qy module disable postgresql
sudo dnf install -y postgresql18-server
```

**Só no `server1`** (o primário) inicializa-se a base de dados. As réplicas vão ser criadas a partir dele no passo 4.

```bash
# [server1]
sudo /usr/pgsql-18/bin/postgresql-18-setup initdb
sudo systemctl enable --now postgresql-18
```

---

## 2. Configurar o primário

### 2.1 `postgresql.conf`

```ini
# [server1] /var/lib/pgsql/18/data/postgresql.conf
listen_addresses = '*'
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
hot_standby = on
wal_log_hints = on            # necessário para o pg_rewind
```

### 2.2 Utilizadores

```sql
-- [server1] sudo -iu postgres psql
SET password_encryption = 'scram-sha-256';
CREATE ROLE pgpool WITH LOGIN;
CREATE ROLE repl WITH REPLICATION LOGIN;
\password pgpool
\password repl
\password postgres
GRANT pg_monitor TO pgpool;
```

| Utilizador | Para quê |
| :--- | :--- |
| `repl` | Replicação entre servidores |
| `pgpool` | Verificações de saúde do Pgpool-II (health check e replicação) |
| `postgres` | Administração e online recovery |

### 2.3 `pg_hba.conf`

```ini
# [server1] /var/lib/pgsql/18/data/pg_hba.conf  (rede do laboratório)
host    all           all     <rede_lab>/24    scram-sha-256
host    replication   all     <rede_lab>/24    scram-sha-256
```

```bash
sudo systemctl restart postgresql-18
```

---

## 3. SSH sem palavra-passe entre servidores

Os scripts de failover e de online recovery precisam que o utilizador `postgres` consiga entrar por SSH nos outros servidores sem palavra-passe.

```bash
# [todos os servidores] como utilizador postgres
sudo -iu postgres
mkdir -p ~/.ssh && chmod 700 ~/.ssh && cd ~/.ssh
ssh-keygen -t rsa -f id_rsa_pgpool -N ""
ssh-copy-id -i id_rsa_pgpool.pub postgres@server1
ssh-copy-id -i id_rsa_pgpool.pub postgres@server2
ssh-copy-id -i id_rsa_pgpool.pub postgres@server3
```

Testar: `ssh -i ~/.ssh/id_rsa_pgpool postgres@server2 hostname`. Deve entrar sem pedir palavra-passe.

---

## 4. Criar as réplicas

```bash
# [server2] e [server3]  (a pasta de dados tem de estar vazia)
sudo -iu postgres
pg_basebackup -h server1 -U repl -D /var/lib/pgsql/18/data -R -X stream -P
exit
sudo systemctl enable --now postgresql-18
```

- `-R` cria a configuração para a réplica seguir o primário.
- `-X stream` copia também os registos de alterações (WAL) durante a cópia.

**Confirmar a replicação:**

```sql
-- [server1] deve mostrar 2 linhas (server2 e server3)
SELECT client_addr, state FROM pg_stat_replication;

-- [server2] e [server3] deve devolver "t" (true = é réplica)
SELECT pg_is_in_recovery();
```

> Alternativa: o exemplo oficial cria as réplicas mais tarde, com o **online recovery** do Pgpool-II (`pcp_recovery_node`). As duas formas funcionam.

---

## 5. Instalar o Pgpool-II

```bash
# [todos os servidores]
# Instalar o repositório do Pgpool-II 4.7 e depois o pacote para o PostgreSQL 18.
# O endereço do RPM do repositório está em https://www.pgpool.net/ (secção Download / Yum repository).
sudo dnf install -y <rpm_do_repositorio_pgpool_4.7>
sudo dnf install -y pgpool-II-pg18-*
```

> Confirmem o nome exato dos pacotes na página de downloads do Pgpool-II.

### 5.1 Identificar cada nó

```bash
# [server1]
echo 0 | sudo tee /etc/pgpool-II/pgpool_node_id
# [server2]
echo 1 | sudo tee /etc/pgpool-II/pgpool_node_id
# [server3]
echo 2 | sudo tee /etc/pgpool-II/pgpool_node_id
```

Desde a versão 4.2, o `pgpool.conf` é **igual em todos os servidores**; é este ficheiro que diz a cada nó quem ele é.

---

## 6. Configurar o Pgpool-II

### 6.1 `pgpool.conf` (igual nos 3 servidores)

```ini
# /etc/pgpool-II/pgpool.conf
backend_clustering_mode = 'streaming_replication'
listen_addresses = '*'
port = 9999

# --- Servidores PostgreSQL ---
backend_hostname0 = 'server1'
backend_port0 = 5432
backend_weight0 = 1
backend_data_directory0 = '/var/lib/pgsql/18/data'
backend_flag0 = 'ALLOW_TO_FAILOVER'
backend_application_name0 = 'server1'

backend_hostname1 = 'server2'
backend_port1 = 5432
backend_weight1 = 1
backend_data_directory1 = '/var/lib/pgsql/18/data'
backend_flag1 = 'ALLOW_TO_FAILOVER'
backend_application_name1 = 'server2'

backend_hostname2 = 'server3'
backend_port2 = 5432
backend_weight2 = 1
backend_data_directory2 = '/var/lib/pgsql/18/data'
backend_flag2 = 'ALLOW_TO_FAILOVER'
backend_application_name2 = 'server3'

# --- Verificações ---
sr_check_user = 'pgpool'
health_check_period = 5
health_check_timeout = 30
health_check_user = 'pgpool'
health_check_max_retries = 3

# --- Load balancing ---
load_balance_mode = on

# --- Failover ---
failover_command = '/etc/pgpool-II/failover.sh %d %h %p %D %m %H %M %P %r %R %N %S'
follow_primary_command = '/etc/pgpool-II/follow_primary.sh %d %h %p %D %m %H %M %P %r %R'

# --- Online recovery ---
recovery_user = 'postgres'
recovery_1st_stage_command = 'recovery_1st_stage'

# --- Watchdog ---
use_watchdog = on
hostname0 = 'server1'
wd_port0 = 9000
pgpool_port0 = 9999
hostname1 = 'server2'
wd_port1 = 9000
pgpool_port1 = 9999
hostname2 = 'server3'
wd_port2 = 9000
pgpool_port2 = 9999

heartbeat_hostname0 = 'server1'
heartbeat_port0 = 9694
heartbeat_hostname1 = 'server2'
heartbeat_port1 = 9694
heartbeat_hostname2 = 'server3'
heartbeat_port2 = 9694

delegate_ip = '<vip>'
if_up_cmd = '/usr/bin/sudo /sbin/ip addr add $_IP_$/24 dev <interface> label <interface>:0'
if_down_cmd = '/usr/bin/sudo /sbin/ip addr del $_IP_$/24 dev <interface>'
arping_cmd = '/usr/bin/sudo /usr/sbin/arping -U $_IP_$ -w 1 -I <interface>'

failover_when_quorum_exists = on
failover_require_consensus = on
```

> `<interface>` é o nome da placa de rede onde o VIP vai ficar (ex.: `ens4`). Ver com `ip addr`.
> O utilizador que corre o Pgpool-II tem de poder executar `ip` e `arping` com `sudo` sem palavra-passe. O exemplo oficial mostra como configurar o `sudoers`.

### 6.2 Scripts de failover e recovery

O pacote do Pgpool-II traz **scripts de exemplo** em `/etc/pgpool-II/sample_scripts/`. Copiam-se e ajusta-se a variável `PGHOME` (ex.: `PGHOME=/usr/pgsql-18`).

```bash
# [todos os servidores]
sudo cp -p /etc/pgpool-II/sample_scripts/failover.sh.sample       /etc/pgpool-II/failover.sh
sudo cp -p /etc/pgpool-II/sample_scripts/follow_primary.sh.sample /etc/pgpool-II/follow_primary.sh
sudo chown postgres:postgres /etc/pgpool-II/{failover.sh,follow_primary.sh}

# [server1] scripts de online recovery ficam na pasta de dados do primário
sudo cp -p /etc/pgpool-II/sample_scripts/recovery_1st_stage.sample   /var/lib/pgsql/18/data/recovery_1st_stage
sudo cp -p /etc/pgpool-II/sample_scripts/pgpool_remote_start.sample  /var/lib/pgsql/18/data/pgpool_remote_start
sudo chown postgres:postgres /var/lib/pgsql/18/data/{recovery_1st_stage,pgpool_remote_start}
```

```sql
-- [server1] extensão necessária para o online recovery
-- (no exemplo oficial cria-se na base de dados template1)
CREATE EXTENSION pgpool_recovery;
```

| Script | Quando corre |
| :--- | :--- |
| `failover.sh` | Quando um servidor falha; se for o primário, promove uma réplica. |
| `follow_primary.sh` | Depois do failover, põe a outra réplica a seguir o novo primário. |
| `recovery_1st_stage` | No online recovery, reconstrói uma réplica a partir do primário. |
| `pgpool_remote_start` | Arranca o PostgreSQL no servidor recuperado. |

### 6.3 Autenticação

```bash
# [todos os servidores] palavras-passe que o Pgpool-II usa para entrar no PostgreSQL
# (o exemplo oficial usa pg_enc com uma chave guardada em ~/.pgpoolkey)
sudo -iu postgres
echo '<chave_secreta>' > ~/.pgpoolkey && chmod 600 ~/.pgpoolkey
pg_enc -m -k ~/.pgpoolkey -u pgpool -p
pg_enc -m -k ~/.pgpoolkey -u postgres -p
exit

# utilizador e palavra-passe da gestão (PCP)
echo "pgpool:$(pg_md5 <palavra_passe_pcp>)" | sudo tee -a /etc/pgpool-II/pcp.conf
```

E no `pool_hba.conf`, autorizar a rede do laboratório:

```ini
# /etc/pgpool-II/pool_hba.conf
host    all    all    <rede_lab>/24    scram-sha-256
```

---

## 7. Arrancar o Pgpool-II

```bash
# [todos os servidores] arrancar primeiro no server1, depois nos outros
sudo systemctl enable --now pgpool-II
```

Verificar o estado:

```bash
# Nós do PostgreSQL vistos pelo Pgpool-II
psql -h <vip> -p 9999 -U pgpool postgres -c "SHOW pool_nodes;"

# Estado do watchdog (quem é o líder e quem tem o VIP)
pcp_watchdog_info -h <vip> -p 9898 -U pgpool -v
```

**Resultado esperado:** `SHOW pool_nodes` mostra os 3 nós com `status = up`, um `primary` e dois `standby`. O `pcp_watchdog_info` mostra um líder (`LEADER`) e dois em espera (`STANDBY`).

---

## 8. Testes

| # | Teste | Como | Resultado esperado |
| :---: | :--- | :--- | :--- |
| 1 | Ligação pelo VIP | `psql -h <vip> -p 9999 -U pgpool postgres` | Liga sem erros. |
| 2 | Leituras distribuídas | Correr várias vezes `SELECT 1;` e depois `SHOW pool_nodes;` | `select_cnt` a subir em vários nós. |
| 3 | Escritas no primário | `CREATE TABLE teste(id int); INSERT INTO teste VALUES (1);` | A tabela aparece nas 2 réplicas. |
| 4 | **Failover do primário** | No `server1`: `sudo systemctl stop postgresql-18` | Uma réplica passa a `primary`; a outra segue-a; o VIP continua a responder. |
| 5 | **Falha do líder do Pgpool-II** | No líder: `sudo systemctl stop pgpool-II` | O VIP passa para outro servidor (`pcp_watchdog_info`). |
| 6 | Recuperar o antigo primário | `pcp_recovery_node -h <vip> -p 9898 -U pgpool -n 0` | O `server1` volta como `standby`. |
| 7 | Carga | `pgbench -i` e `pgbench -c 20 -T 60` contra o VIP | Sem erros de ligação. |

> Registem os tempos de cada failover: são a resposta à pergunta "quanto tempo sem conseguir gravar dados?".

---

## 9. Problemas comuns

| Sintoma | Causa provável | O que verificar |
| :--- | :--- | :--- |
| O VIP não aparece | Sem quórum ou sem permissões no `ip`/`arping` | `pcp_watchdog_info`; `sudoers`; nome da interface |
| Nó fica `down` sem razão | Health check a falhar | Utilizador `pgpool`, `pg_hba.conf`, firewall na 5432 |
| Failover não promove ninguém | Script com erro ou SSH sem chave | Registos (`journalctl -u pgpool-II`); testar o SSH do passo 3 |
| Online recovery falha | Extensão ou scripts em falta no primário | `pgpool_recovery`; `recovery_1st_stage` na pasta de dados |
| Leituras só no primário | `load_balance_mode` desligado ou réplica atrasada | `SHOW pool_nodes` (coluna `replication_delay`) |

---

## 10. Próximos passos

- **Backups:** backup completo com `pg_basebackup`, arquivo contínuo de WAL e **um restore testado**. A replicação não substitui os backups.
- **Monitorização:** `pgpool2_exporter` e `postgres_exporter` com Prometheus e Grafana.
- **Ver também:** [[Pgpool-II]] · [[PgBouncer]] · [[Comparação e Recomendação]]

---

## Fontes

- [Pgpool-II 4.7: Pgpool-II + Watchdog Setup Example](https://www.pgpool.net/docs/47/en/html/example-cluster.html)
- [PostgreSQL: repositório Yum](https://www.postgresql.org/download/linux/redhat/)
- [PostgreSQL: pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
- [PostgreSQL: Log-Shipping Standby Servers](https://www.postgresql.org/docs/current/warm-standby.html)
