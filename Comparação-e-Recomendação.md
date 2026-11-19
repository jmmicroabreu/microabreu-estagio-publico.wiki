Esta página compara as principais formas de dar **gestão de ligações** e **alta disponibilidade** a um cluster PostgreSQL e indica quando faz sentido escolher cada uma. Para o detalhe de cada ferramenta, ver [[Pgpool-II]] e [[PgBouncer]].

---

## Ponto de partida

As opções são comparadas para um cenário típico:
- **3 servidores PostgreSQL**: 1 primário (grava os dados) + 2 réplicas (cópias que respondem a consultas);
- PostgreSQL instalado diretamente nos servidores (Linux);
- tudo **open source**: nenhuma opção tem custos de licença.

> **Porquê 3 servidores?** Com 3 nós há sempre maioria (2 de 3) para decidir quem é o primário, o que evita ter dois primários ao mesmo tempo (*split-brain*). Se um servidor falhar, continuam a existir 2 cópias dos dados.

---

## As quatro opções

| | Ferramentas | Em uma frase |
| :--- | :--- | :--- |
| **A** | Pgpool-II | Uma só ferramenta faz tudo: ligações, distribuição de leituras e failover. |
| **B** | PgBouncer + Patroni + etcd + HAProxy + keepalived | Cinco ferramentas especializadas, cada uma com uma tarefa. |
| **C** | CloudNativePG | Um operador que gere o PostgreSQL dentro de Kubernetes. |
| **D** | PgBouncer à frente + Pgpool-II atrás | A opção A com o PgBouncer a gerir as ligações. |

---

## Comparação

Escala de 1 (pior) a 5 (melhor). É uma avaliação qualitativa, não uma medição.

| Critério | A · Pgpool-II | B · PgBouncer + Patroni | C · CloudNativePG | D · PgBouncer + Pgpool-II |
| :--- | :---: | :---: | :---: | :---: |
| Custo | 5 | 5 | 4 | 5 |
| Instalar e manter | 4 | 2 | 2 | 3 |
| Alta disponibilidade | 4 | 5 | 5 | 4 |
| Desempenho | 3 | 4 | 4 | 5 |
| Impacto nas aplicações | 5 | 3 | 2 | 4 |
| Rapidez de implementação | 4 | 3 | 1 | 3 |
| **Total (máx. 30)** | **25** | **22** | **18** | **24** |

> **A contra B é discutível.** Dando mais peso à fiabilidade do failover, a opção B passa à frente. A escolha depende da prioridade de quem decide, não só dos números.

---

## Se o primário falhar

| Opção | Quem deteta | Quem decide | Como as aplicações seguem | Ponto fraco |
| :--- | :--- | :--- | :--- | :--- |
| A | Pgpool-II | Watchdog (3 nós) | Mesmo IP virtual | Scripts de failover (adaptados dos exemplos oficiais) |
| B | Patroni | Votação no etcd (2 de 3) | HAProxy envia para o novo primário | Mais peças |
| C | Operador | Operador no Kubernetes | O serviço aponta para o novo primário | Exige Kubernetes |
| D | Pgpool-II | Watchdog (3 nós) | Mesmo endereço | Igual à A |

---

## Quando escolher cada uma

| Opção | Escolher quando… |
| :--- | :--- |
| **A · Pgpool-II** | A prioridade é a **simplicidade** e o prazo é curto; as aplicações não separam leituras de escritas. |
| **B · PgBouncer + Patroni** | A prioridade é a **robustez máxima** em produção e há tempo para montar e testar várias ferramentas. |
| **C · CloudNativePG** | O PostgreSQL vai **correr em Kubernetes**. |
| **D · PgBouncer + Pgpool-II** | A opção A já funciona e o **número de ligações** começa a crescer. |

---

## Recomendação

Para um cluster de 3 servidores em Linux, gerido por uma equipa pequena:

1. **Primeiro, backups e restores**: backup completo, arquivo contínuo de WAL e um restore testado. Funcionam da mesma forma em todas as opções.
2. **Começar pela opção A (Pgpool-II)**: uma só ferramenta, sem alterações nas aplicações, e testar o failover várias vezes em laboratório (ver [[Guia de Implementação em Laboratório]]).
3. **Evoluir para a D** se o número de ligações crescer: acrescenta-se o PgBouncer sem refazer nada.
4. **Considerar a B** se a fiabilidade do failover passar a ser a prioridade, ou a **C** se as bases de dados passarem para Kubernetes.

### Perguntas que decidem a escolha

| Pergunta | O que muda com a resposta |
| :--- | :--- |
| O PostgreSQL fica nos servidores ou passa para Kubernetes? | Se passar, a C torna-se a melhor. |
| A prioridade é a simplicidade ou a robustez máxima? | Simplicidade aponta para a A; robustez para a B. |
| Quanto tempo sem conseguir gravar dados é aceitável? | Minutos: qualquer opção serve. Quase zero: pesa a favor da B. |

---

## Fontes

- [PostgreSQL: Comparison of Different Solutions](https://www.postgresql.org/docs/current/different-replication-solutions.html)
- [Pgpool-II: site oficial](https://www.pgpool.net/)
- [PgBouncer: Features](https://www.pgbouncer.org/features.html)
- [Patroni: documentação](https://patroni.readthedocs.io/)
- [CloudNativePG: Connection pooling](https://cloudnative-pg.io/docs/1.27/connection_pooling)
- [EDB: A Little Respect for Pgpool-II](https://www.enterprisedb.com/blog/little-respect-pgpool-ii)
