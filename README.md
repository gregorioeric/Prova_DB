# Prova - Banco de Dados: Sistema Escolar

**Disciplina:** Banco de Dados  
**SGBD:** MySQL  
**Duração:** 2 horas  
**Valor:** 15,0 pontos

---

## Contexto

Você foi contratado para criar o banco de dados de uma escola. O sistema deve armazenar informações sobre **alunos**, **professores**, **disciplinas**, **turmas** e **matrículas**. Utilize o MySQL para implementar o banco seguindo as instruções abaixo.

---

## Questão 1 — Criação do Banco de Dados (1,0 ponto)

Escreva o comando SQL para:

a) Criar um banco de dados chamado `escola`.  
b) Selecionar o banco `escola` para uso.

---

## Questão 2 — Tabela `alunos` (1,5 pontos)

Crie a tabela `alunos` com as seguintes colunas:

| Coluna          | Tipo         | Restrições                      |
| --------------- | ------------ | ------------------------------- |
| id_aluno        | INT          | Chave primária, auto incremento |
| nome            | VARCHAR(100) | Não nulo                        |
| data_nascimento | DATE         | Não nulo                        |
| email           | VARCHAR(100) | Único                           |
| telefone        | VARCHAR(15)  |                                 |

---

## Questão 3 — Tabela `professores` (1,5 pontos)

Crie a tabela `professores` com as seguintes colunas:

| Coluna        | Tipo         | Restrições                      |
| ------------- | ------------ | ------------------------------- |
| id_professor  | INT          | Chave primária, auto incremento |
| nome          | VARCHAR(100) | Não nulo                        |
| especialidade | VARCHAR(50)  |                                 |
| email         | VARCHAR(100) | Único, não nulo                 |

---

## Questão 4 — Tabela `disciplinas` (1,0 ponto)

Crie a tabela `disciplinas` com as seguintes colunas:

| Coluna        | Tipo        | Restrições                      |
| ------------- | ----------- | ------------------------------- |
| id_disciplina | INT         | Chave primária, auto incremento |
| nome          | VARCHAR(80) | Não nulo                        |
| carga_horaria | INT         | Não nulo                        |

---

## Questão 5 — Tabela `turmas` (1,5 pontos)

Crie a tabela `turmas` com as seguintes colunas:

| Coluna        | Tipo        | Restrições                                    |
| ------------- | ----------- | --------------------------------------------- |
| id_turma      | INT         | Chave primária, auto incremento               |
| nome_turma    | VARCHAR(20) | Não nulo                                      |
| ano           | YEAR        | Não nulo                                      |
| id_professor  | INT         | Chave estrangeira referenciando `professores` |
| id_disciplina | INT         | Chave estrangeira referenciando `disciplinas` |

---

## Questão 6 — Tabela `matriculas` (1,5 pontos)

Crie a tabela `matriculas` que relaciona alunos e turmas:

| Coluna         | Tipo         | Restrições                               |
| -------------- | ------------ | ---------------------------------------- |
| id_matricula   | INT          | Chave primária, auto incremento          |
| id_aluno       | INT          | Chave estrangeira referenciando `alunos` |
| id_turma       | INT          | Chave estrangeira referenciando `turmas` |
| data_matricula | DATE         | Não nulo, valor padrão: data atual       |
| nota_final     | DECIMAL(4,2) |                                          |

---

## Questão 7 — Inserção de Dados (2,0 pontos)

Insira os seguintes registros:

a) **2 professores** com nomes e especialidades à sua escolha.

b) **3 disciplinas** com nomes e cargas horárias à sua escolha.

c) **3 alunos** com dados fictícios.

d) **2 turmas**, cada uma vinculada a um professor e uma disciplina.

e) **3 matrículas**, vinculando alunos às turmas criadas.

---

## Questão 8 — Consultas com WHERE e LIKE (1,5 pontos)

Escreva os comandos SELECT para:

a) Listar todos os alunos cujo nome **ou** email contenha "ana".

b) Listar todas as disciplinas que tenham carga horária **maior ou igual a 60**.

c) Listar todos os professores cuja especialidade contenha "Mat".

---

## Questão 9 — Consultas com AND e OR (1,5 pontos)

Escreva os comandos SELECT para:

a) Listar os alunos que nasceram **depois de 2010-06-01** e cujo nome contenha "Maria".

b) Listar as disciplinas que tenham carga horária **igual a 60 ou igual a 80**.

c) Listar os professores cujo nome contenha "Silva" **ou** cuja especialidade seja "Português".

---

## Questão 10 — Consultas combinadas (2,0 pontos)

Escreva os comandos SELECT para:

a) Listar todos os alunos que **não** possuem telefone cadastrado.

b) Listar as matrículas onde a nota final seja **maior que 7.0** e a data de matrícula seja do ano de **2026**.

c) Listar as turmas do ano de **2026** que estejam vinculadas ao professor de id **1** ou ao professor de id **2**.

d) Listar os alunos cujo email termine com **"@email.com"** e que tenham nascido **entre 2010-01-01 e 2011-12-31**.

---

**Boa prova!**
