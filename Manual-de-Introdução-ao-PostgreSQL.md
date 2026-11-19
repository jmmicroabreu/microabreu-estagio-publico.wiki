> Guia para quem não é da área de informática.

---

## 1. Primeiro: o que é uma base de dados?

Uma **base de dados** é um sítio organizado onde se guarda informação para a poder encontrar depressa mais tarde.

**Analogia:** pense num **arquivo de secretaria com gavetas e fichas**:

- O **arquivo** inteiro é a **base de dados**.
- Cada **gaveta** é uma **tabela**, por exemplo "Alunos", "Inscrições" ou "Pagamentos".
- Cada **ficha** dentro da gaveta é uma **linha** (um registo), por exemplo um aluno.
- Cada **campo da ficha** é uma **coluna**: nome, data de nascimento, turma…

Parece-se com uma folha de Excel, com uma grande diferença: **muitas pessoas e programas podem ler e escrever ao mesmo tempo**, sem estragar os dados e sem se perderem informações.

---

## 2. O que é o PostgreSQL?

O **PostgreSQL** (lê-se *"póst-gres-quiu-él"*, ou só *"Postgres"*) é o **programa que gere a base de dados**. É ele que guarda a informação, responde aos pedidos e garante que nada se perde.

- É **gratuito e open source**: não se paga licença e o código é público.
- Existe com este nome **há cerca de 30 anos** (desde 1996) e é usado por empresas, bancos, governos e universidades em todo o mundo.
- É conhecido por ser **muito fiável**: se o servidor desligar a meio de uma operação, os dados não ficam corrompidos.
- **Versão mais recente:** a **19**, lançada a 19 de novembro de 2026. A 18 continua suportada e é a mais usada nos guias de instalação.

---

## 3. Para que serve no dia a dia?

Quase todos os programas que usamos guardam informação numa base de dados. Alguns exemplos onde o PostgreSQL pode ser usado:

- **gestão escolar**: alunos, turmas, inscrições e notas;
- **faturação e vendas**: produtos, preços, faturas e pagamentos;
- **sites e aplicações**: contas de utilizador, encomendas, mensagens.

Sempre que alguém consulta um registo ou faz um pagamento, o programa está a **ler** ou a **escrever** na base de dados.

---

## 4. Como "se fala" com o PostgreSQL: o SQL

Os programas falam com o PostgreSQL numa linguagem chamada **SQL**. São frases curtas, quase em inglês. Exemplos:

| O que se quer | Em SQL |
| :--- | :--- |
| Ver todos os alunos da turma 7A | `SELECT * FROM alunos WHERE turma = '7A';` |
| Inscrever um aluno novo | `INSERT INTO alunos (nome, turma) VALUES ('Ana Silva', '7A');` |
| Mudar a turma de um aluno | `UPDATE alunos SET turma = '7B' WHERE nome = 'Ana Silva';` |

- **Ler** dados (`SELECT`) é uma **leitura**.
- **Criar, alterar ou apagar** dados (`INSERT`, `UPDATE`, `DELETE`) é uma **escrita**.

Esta diferença é importante mais à frente.

---

## 5. Quem pode entrar: utilizadores e permissões

Tal como num edifício nem todos têm a chave de todas as salas, no PostgreSQL cada **utilizador** tem **permissões** diferentes:

- um utilizador de um programa de vendas pode só **registar vendas**;
- um utilizador da secretaria pode **consultar e alterar** dados de alunos;
- o **administrador** pode fazer tudo, incluindo criar utilizadores e fazer cópias de segurança.

Cada utilizador entra com o seu **nome de utilizador** e a sua **palavra-passe**.

---

## 6. Porque é que se usam vários servidores? (replicação)

Em sistemas importantes é comum ter **vários servidores PostgreSQL** (por exemplo, 3) com **os mesmos dados**. A isto chama-se **replicação**.

**Analogia:** é como ter **o mesmo documento em 3 cofres diferentes**. Se um cofre ficar inacessível, os outros dois continuam a ter tudo.

- Um dos servidores é o **primário**: é o único que **aceita escritas**.
- Os outros dois são **standby** (réplicas): recebem continuamente uma cópia de tudo o que o primário escreve e podem responder a **leituras**.
- Se o primário falhar, uma réplica pode **passar a primário**. A isto chama-se **failover**.

Os servidores sincronizam-se por uma **rede interna própria**, separada da rede das aplicações, para que a cópia de dados não torne as aplicações lentas.

---

## 7. Cópias de segurança: backup e restore

Ter 3 servidores **não substitui as cópias de segurança**. Se alguém apagar um aluno por engano, a replicação copia esse erro para os 3 servidores em segundos.

- **Backup:** tirar uma "fotografia" da base de dados num certo momento e guardá-la noutro sítio.
- **Restore:** usar essa fotografia para repor os dados como estavam.

**Analogia:** a replicação é ter 3 cópias do caderno **atualizadas ao minuto**. O backup é **tirar fotocópias ao caderno todos os dias** e guardá-las numa gaveta. Se escrever asneira no caderno, as fotocópias de ontem ainda estão certas.

---

## 8. Gerir as ligações: o "pooler"

Cada vez que um programa fala com o PostgreSQL abre uma **ligação**, e abrir ligações gasta tempo e memória. Com muitos utilizadores e programas ao mesmo tempo, isto pesa.

Um **pooler** (ex.: **Pgpool-II** ou **PgBouncer**) funciona como uma **receção**: mantém algumas ligações sempre abertas e vai-as emprestando a quem precisa.

- O **PgBouncer** é uma receção **simples e rápida**: só gere as ligações.
- O **Pgpool-II** é uma receção **mais completa**: também distribui as leituras pelos 3 servidores e trata do failover automaticamente.

Mais detalhes em [[Pgpool-II]], [[PgBouncer]] e [[Comparação e Recomendação]].

---

## 9. Glossário

| Termo | Significado simples |
| :--- | :--- |
| **Base de dados** | Conjunto organizado de informação. |
| **Tabela** | "Gaveta" com informação do mesmo tipo (ex.: Alunos). |
| **Linha / registo** | Uma "ficha" dentro da tabela (ex.: um aluno). |
| **Coluna** | Um campo da ficha (ex.: nome). |
| **SQL** | Linguagem usada para pedir ou alterar dados. |
| **Servidor** | Computador onde o PostgreSQL está a funcionar. |
| **Primário** | Servidor principal, o único que aceita escritas. |
| **Standby / réplica** | Servidor com cópia dos dados, pronto a substituir o primário. |
| **Replicação** | Cópia contínua dos dados do primário para as réplicas. |
| **Failover** | Passagem automática ou manual de uma réplica a primário quando o primário falha. |
| **Backup** | Cópia de segurança dos dados num determinado momento. |
| **Restore** | Reposição dos dados a partir de um backup. |
| **Pooler** | Programa que gere e reaproveita as ligações à base de dados. |
| **Utilizador** | Conta com nome e palavra-passe para entrar na base de dados. |

---

## 10. Para saber mais

- [Site oficial do PostgreSQL](https://www.postgresql.org/)
- [Documentação oficial (em inglês)](https://www.postgresql.org/docs/)
