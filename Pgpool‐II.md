O **Pgpool-II** é uma ferramenta *open source* que fica **entre as aplicações e os servidores PostgreSQL** e acrescenta funcionalidades que o PostgreSQL não tem sozinho: gestão de ligações, distribuição de carga e alta disponibilidade.

> **Analogia:** o Pgpool-II funciona como a **receção de uma clínica**. O doente (a aplicação) não escolhe o médico (o servidor). Fala com a receção, que o encaminha para quem está disponível. Se um médico faltar, a receção envia os doentes para os outros e ninguém fica à porta.

- **Projeto:** Pgpool Global Development Group
- **Licença:** open source, gratuita
- **Versão estável mais recente:** 4.7.3 (outubro de 2026)
- **Site oficial:** <https://www.pgpool.net/>

---

## Onde fica na arquitetura

Sem Pgpool-II, cada aplicação liga-se diretamente a um servidor PostgreSQL. Com Pgpool-II, todas as aplicações ligam-se a um **único endereço**, e o Pgpool-II encaminha cada pedido para o servidor certo:

```
   Aplicações
        │
        ▼
 ┌──────────────┐
 │  Pgpool-II   │  ← um só endereço para todas as aplicações
 └──────────────┘
   │     │     │
   ▼     ▼     ▼
 [Primário] [Standby] [Standby]     ← servidores PostgreSQL
   escritas    leituras   leituras
```

---

## O que faz

| Funcionalidade | O que é | Na prática |
| :--- | :--- | :--- |
| **Connection pooling** | Mantém ligações abertas ao PostgreSQL e reaproveita-as. | Abrir uma ligação nova é lento e gasta memória; reaproveitar é rápido. |
| **Load balancing** | Distribui as consultas de **leitura** (`SELECT`) por vários servidores. | As réplicas também trabalham, em vez de estarem paradas. |
| **Separação leitura/escrita** | Envia as **escritas** (`INSERT`, `UPDATE`, `DELETE`) sempre para o servidor primário. | A aplicação não precisa de saber qual é o primário. |
| **Failover automático** | Deteta quando o primário falha e promove um standby a novo primário. | O serviço continua com pouca ou nenhuma intervenção humana. |
| **Online recovery** | Reconstrói um servidor que falhou e volta a juntá-lo ao grupo. | Não é preciso parar o serviço para recuperar um nó. |
| **Watchdog** | Vários Pgpool-II vigiam-se mutuamente e partilham um IP virtual. | Elimina o Pgpool-II como ponto único de falha. |
| **Query cache** | Guarda em memória o resultado de consultas repetidas. | Respostas mais rápidas para pedidos iguais. |
| **Fila de ligações** | Quando o limite de ligações é atingido, põe os pedidos em espera. | Os pedidos aguardam um pouco em vez de serem recusados. |

---

## Watchdog e IP virtual (alta disponibilidade)

Um único Pgpool-II seria um **ponto único de falha**: se fosse abaixo, nenhuma aplicação chegava às bases de dados. O **watchdog** resolve isso:

1. Instalam-se **vários Pgpool-II** (normalmente 3), que comunicam entre si.
2. Um deles é o **líder** e "segura" um **IP virtual (VIP)**. É a esse IP que as aplicações se ligam.
3. Se o líder falhar, os outros detetam a falha e **um deles assume o VIP**. As aplicações continuam a usar o mesmo endereço.

**Porque 3 nós?** O watchdog decide por **maioria (quórum)**. A documentação oficial indica que o número de nós deve ser **ímpar e no mínimo 3**. Sem quórum, o VIP não é ativado, o que evita que dois nós achem ao mesmo tempo que são o líder (*split-brain*).

---

## Vantagens

- **Tudo numa só ferramenta:** pooling, distribuição de leituras, failover e alta disponibilidade.
- **Aproveita as réplicas:** os servidores standby passam a responder a leituras.
- **Transparente para as aplicações:** basta mudar o endereço da base de dados para o IP virtual. Não é preciso alterar o código.
- **Alta disponibilidade integrada:** com watchdog e VIP não é preciso outra ferramenta para o failover.
- **Gratuito e open source**, com atualizações regulares.

## Desvantagens

- **Configuração complexa:** tem muitos parâmetros e é preciso afiná-los para ter bom desempenho.
- **Mais consumo de recursos:** usa **um processo por cada ligação de cliente**, o que gasta mais memória do que um pooler leve como o PgBouncer.
- **Pooling menos eficiente:** só faz pooling **por sessão**. O PgBouncer também faz pooling **por transação**, que serve mais clientes com menos ligações.
- **Analisa cada pedido SQL** para decidir para onde o enviar. Isto acrescenta um pequeno atraso, e algumas consultas podem precisar de regras extra para serem encaminhadas bem.
- **Exige testes cuidadosos:** um failover mal configurado pode causar problemas maiores do que a própria falha.

---

## Pgpool-II vs PgBouncer

| Critério | Pgpool-II | PgBouncer |
| :--- | :--- | :--- |
| Objetivo | Pooling + load balancing + alta disponibilidade | Só connection pooling |
| Arquitetura | Um processo por ligação | Um único processo, muito leve |
| Modos de pooling | Sessão | Sessão, transação e instrução |
| Distribui leituras pelas réplicas | ✅ Sim | ❌ Não (precisa de HAProxy ou semelhante) |
| Failover automático | ✅ Sim | ❌ Não (precisa de Patroni, repmgr…) |
| IP virtual / alta disponibilidade própria | ✅ Watchdog | ❌ Não |
| Facilidade de configuração | Mais difícil | Simples |
| Consumo de recursos | Maior | Muito baixo |

**Em resumo:**
- O **PgBouncer** é a melhor escolha quando o problema é **ter muitas ligações** a um servidor.
- O **Pgpool-II** é a melhor escolha quando se quer **aproveitar réplicas e ter failover automático** sem juntar várias ferramentas.
- As duas ferramentas **podem ser usadas em conjunto**: o PgBouncer à frente para gerir ligações e o Pgpool-II atrás para load balancing e failover.

---

## Quando usar o Pgpool-II

✅ **Faz sentido quando:**
- existem **réplicas** (1 primário + 1 ou mais standby);
- há **muitas leituras** e poucas escritas;
- se quer **failover automático** sem acrescentar outras ferramentas;
- as aplicações não sabem separar leituras de escritas.

❌ **Não é a melhor opção quando:**
- só existe **um servidor** PostgreSQL;
- o único problema é o **número de ligações** (o PgBouncer resolve melhor);
- a equipa não tem tempo para **testar e manter** a configuração.

---

## Boas práticas

1. **Usar pelo menos 3 nós Pgpool-II com watchdog**, em número ímpar.
2. **Manter a versão atualizada.** As versões de outubro de 2026 corrigiram falhas de segurança, incluindo no watchdog.
3. **Testar o failover** antes de pôr em produção: desligar o primário de propósito e confirmar que tudo continua a funcionar.
4. **Separar a rede de replicação** da rede das aplicações, para a cópia de dados não tornar as aplicações lentas.
5. **Continuar a fazer backups.** A replicação copia também os erros: se alguém apagar dados, o apagamento passa para todas as réplicas.
6. **Monitorizar** o estado dos nós com os comandos PCP (ex.: `pcp_node_info`, `pcp_watchdog_info`).

---

## Glossário

| Termo | Significado |
| :--- | :--- |
| **Primário** | Servidor PostgreSQL que aceita escritas. |
| **Standby / réplica** | Servidor com cópia dos dados do primário, que pode responder a leituras. |
| **Replicação em streaming** | Envio contínuo das alterações do primário para os standby. |
| **Failover** | Promoção de um standby a primário quando o primário falha. |
| **Pooling** | Reaproveitamento de ligações à base de dados. |
| **Load balancing** | Distribuição de pedidos por vários servidores. |
| **Watchdog** | Mecanismo do Pgpool-II que vigia os outros nós Pgpool-II. |
| **VIP (IP virtual)** | Endereço que passa de um servidor para outro em caso de falha. |
| **Quórum** | Maioria de nós necessária para tomar decisões. |
| **Split-brain** | Situação perigosa em que dois nós julgam ser o líder ao mesmo tempo. |

---

## Fontes

- [Pgpool-II: site oficial](https://www.pgpool.net/)
- [Pgpool-II: documentação do watchdog](https://www.pgpool.net/docs/42/en/html/tutorial-watchdog-intro.html)
- [Pgpool-II 4.7.3: anúncio de lançamento](https://www.postgresql.org/about/news/pgpool-ii-473-468-4513-4418-and-4321-released-3390/)
- [ScaleGrid: PgBouncer vs Pgpool-II](https://dev.to/scalegrid/postgresql-connection-pooling-part-4-pgbouncer-vs-pgpool-ii-4fi2)
- [EDB: Pgpool vs PgBouncer](https://www.enterprisedb.com/blog/pgpool-vs-pgbouncer)
- [CYBERTEC: Connection pooling intro, PgBouncer e pgpool-II](https://www.cybertec-postgresql.com/connection-pooling-intro-pgbouncer-and-pgpool-ii/)

**Ver também:** [[PgBouncer]] · [[Comparação e Recomendação]] · [[Guia de Implementação em Laboratório]]
