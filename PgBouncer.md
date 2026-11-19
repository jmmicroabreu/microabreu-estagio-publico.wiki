O **PgBouncer** é um *connection pooler* leve e *open source* para PostgreSQL. Fica **entre as aplicações e o servidor PostgreSQL** e reaproveita as ligações à base de dados, para que muitos clientes possam ser servidos com poucas ligações reais.

> **Analogia:** o PgBouncer funciona como uma **praça de táxis**. Em vez de cada pessoa comprar um carro (abrir uma ligação nova), há um número fixo de táxis que vão levando os clientes à vez. Quando um cliente sai, o táxi fica logo livre para o próximo.

- **Licença:** ISC (open source, muito permissiva)
- **Versão estável mais recente:** 1.26.1 (outubro de 2026)
- **Porta por defeito:** 6432
- **Site oficial:** <https://www.pgbouncer.org/>

---

## Porque é que é preciso

No PostgreSQL, **cada ligação é um processo** no servidor e gasta memória. Quando há muitas aplicações, ou muitas réplicas da mesma aplicação (ex.: em Kubernetes), o número de ligações cresce depressa e pode chegar ao limite `max_connections`. O PgBouncer resolve isto: aceita milhares de ligações dos clientes e usa só algumas dezenas de ligações reais ao PostgreSQL.

```
  Muitas aplicações / muitos clientes
        │  │  │  │  │  │  │  │
        ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼
   ┌──────────────────────────────┐
   │          PgBouncer           │  ← muitas ligações de clientes
   └──────────────────────────────┘
              │   │   │
              ▼   ▼   ▼            ← poucas ligações reais
        [ PostgreSQL ]
```

---

## Modos de pooling

A grande vantagem do PgBouncer é poder devolver a ligação ao "pool" **mais cedo** do que outras ferramentas.

| Modo | Quando a ligação é devolvida | Eficiência | Compatibilidade |
| :--- | :--- | :--- | :--- |
| **Sessão** (`session`) | Quando o cliente se desliga | Baixa | Total: tudo funciona como numa ligação direta |
| **Transação** (`transaction`) | No fim de cada transação | **Alta** (o mais usado) | Algumas funcionalidades de sessão deixam de funcionar (ver abaixo) |
| **Instrução** (`statement`) | No fim de cada instrução SQL | Máxima | Não permite transações com várias instruções |

### Cuidados com o modo transação
Como cada transação pode usar uma ligação diferente, tudo o que "fica guardado na sessão" pode não funcionar como esperado:
- `SET` ao nível da sessão (ex.: mudar o fuso horário);
- tabelas temporárias usadas entre transações;
- `LISTEN` / `NOTIFY`;
- *advisory locks* de sessão;
- cursores `WITH HOLD`.

> As **prepared statements** são suportadas no modo transação nas versões recentes, através do parâmetro `max_prepared_statements`. É preciso confirmar na documentação da versão instalada.

---

## O que faz e o que não faz

| Faz ✅ | Não faz ❌ |
| :--- | :--- |
| Connection pooling (sessão, transação, instrução) | Distribuir leituras pelas réplicas (load balancing) |
| Fila de espera quando todas as ligações estão ocupadas | Failover automático |
| Limitar ligações por base de dados e por utilizador | Separar leituras de escritas sozinho |
| Autenticação de clientes (incluindo SCRAM) | IP virtual / alta disponibilidade própria |
| Consola de administração (`SHOW POOLS`, `SHOW STATS`) | Cache de consultas |
| Alterar a maior parte da configuração sem reiniciar | |

Para ter alta disponibilidade, o PgBouncer é normalmente combinado com outras ferramentas:
- **Patroni + etcd**: failover automático do PostgreSQL;
- **HAProxy**: encaminha para o primário atual e distribui as leituras pelas réplicas;
- **keepalived**: IP virtual para o PgBouncer/HAProxy não ser um ponto único de falha.

---

## Vantagens

- **Muito leve:** um único processo que consome muito pouca memória e CPU.
- **Pooling muito eficiente** no modo transação: serve muitos clientes com poucas ligações.
- **Simples de configurar:** um ficheiro (`pgbouncer.ini`) e uma lista de utilizadores; funciona quase "out of the box".
- **Muito usado e testado:** é o pooler mais comum para PostgreSQL e está integrado em várias plataformas (ex.: o operador CloudNativePG).
- **Gratuito**, com licença muito permissiva e atualizações de segurança regulares.

## Desvantagens

- **Só faz pooling:** não distribui leituras nem faz failover. Para isso é preciso juntar outras ferramentas.
- **O modo transação pode partir funcionalidades de sessão.** É preciso testar as aplicações.
- **Um único processo** usa só um núcleo de CPU. Com carga muito alta pode ser preciso correr várias instâncias.
- **Sozinho, é um ponto único de falha.** Precisa de keepalived ou de outra solução para ter alta disponibilidade.

---

## Configuração mínima (exemplo)

```ini
; /etc/pgbouncer/pgbouncer.ini
[databases]
app_db = host=<ip_postgresql> port=5432 dbname=app_db

[pgbouncer]
listen_addr       = *
listen_port       = 6432
auth_type         = scram-sha-256
auth_file         = /etc/pgbouncer/userlist.txt
pool_mode         = transaction
max_client_conn   = 1000
default_pool_size = 20
admin_users       = pgbouncer_admin
```

| Parâmetro | Significado |
| :--- | :--- |
| `pool_mode` | Modo de pooling (`session`, `transaction` ou `statement`). |
| `max_client_conn` | Número máximo de clientes ligados ao PgBouncer. |
| `default_pool_size` | Ligações reais ao PostgreSQL por par base de dados/utilizador. |
| `auth_type` | Método de autenticação dos clientes. |

**Monitorização:** liga-se à base de dados especial `pgbouncer` (ex.: `psql -p 6432 -U pgbouncer_admin pgbouncer`) e usam-se os comandos `SHOW POOLS;`, `SHOW STATS;` e `SHOW CLIENTS;`.

---

## Quando usar o PgBouncer

✅ **Faz sentido quando:**
- há **muitas ligações** curtas (aplicações web, microserviços, Kubernetes);
- o servidor PostgreSQL está a chegar ao limite de ligações;
- já existe outra ferramenta para o failover (ex.: Patroni).

❌ **Sozinho não chega quando:**
- se quer **distribuir leituras** pelas réplicas;
- se quer **failover automático**.

---

## Boas práticas

1. **Começar com o modo transação** e testar bem as aplicações. Voltar ao modo sessão onde for preciso.
2. **Manter a versão atualizada.** As versões de 2026 corrigiram várias falhas de segurança, incluindo na autenticação.
3. **Garantir alta disponibilidade** com pelo menos duas instâncias e um IP virtual (keepalived).
4. **Dimensionar** `default_pool_size` de forma a que a soma dos pools fique abaixo do `max_connections` do PostgreSQL.
5. **Monitorizar** os pools: clientes em espera (`cl_waiting`) frequentes indicam que o pool é pequeno.

---

## Glossário

| Termo | Significado |
| :--- | :--- |
| **Connection pooling** | Reaproveitar ligações à base de dados em vez de abrir uma nova a cada pedido. |
| **Pool** | Conjunto de ligações reais mantidas abertas ao PostgreSQL. |
| **Modo transação** | A ligação volta ao pool no fim de cada transação. |
| **Patroni** | Ferramenta que gere o failover do PostgreSQL. |
| **etcd** | Base de dados distribuída onde os nós votam quem é o primário. |
| **HAProxy** | Balanceador de carga que encaminha ligações para os servidores certos. |
| **keepalived** | Ferramenta que gere um IP virtual partilhado entre servidores. |

---

## Fontes

- [PgBouncer: site oficial](https://www.pgbouncer.org/)
- [PgBouncer: Features](https://www.pgbouncer.org/features.html)
- [PgBouncer: Configuration](https://www.pgbouncer.org/config.html)
- [PgBouncer: Usage (consola de administração)](https://www.pgbouncer.org/usage.html)
- [PgBouncer 1.26.1: anúncio de lançamento](https://www.postgresql.org/about/news/pgbouncer-1261-cve-3403/)
- [ScaleGrid: PgBouncer vs Pgpool-II](https://dev.to/scalegrid/postgresql-connection-pooling-part-4-pgbouncer-vs-pgpool-ii-4fi2)

**Ver também:** [[Pgpool-II]] · [[Comparação e Recomendação]]
