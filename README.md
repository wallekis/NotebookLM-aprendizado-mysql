# 🗃️ Caderno de Estudos: MySQL para Análise de Dados

## 🎯 Contexto e Objetivos

Este repositório contém o material de estudos e a documentação do projeto desenvolvido para o Desafio de Projeto da DIO. O foco principal deste caderno temático é o **MySQL voltado para banco de dados e análise de dados**.

### Objetivos de Aprendizado:
* Compreender os conceitos fundamentais de bancos de dados relacionais e linguagem SQL.
* Dominar a escrita de consultas analíticas utilizando cláusulas de filtragem e agregação (`SELECT`, `WHERE`, `GROUP BY`, `HAVING`).
* Entender a relação entre tabelas por meio de chaves e operadores de junção (`JOINs`).
* Explorar o uso da Inteligência Artificial (NotebookLM) como ferramenta de aprendizagem ativa e curadoria de conhecimento.

## 📚 Curadoria de Fontes

Para alimentar a base de conhecimento no NotebookLM e realizar as análises, foram selecionadas as seguintes fontes de estudo:

* [Documentação Oficial do MySQL] https://dev.mysql.com/doc/ - Consultas oficiais sobre comandos DQL e agregadores.
* [Como instalar o ambiente mysql] https://www.youtube.com/watch?v=Mse2gw4Tx5U - instalação do mysql
* [Curso banco de dados mysql Gustavo Guanabara] https://www.youtube.com/playlist?list=PLHz_AreHm4dkBs-795Dsgvau_ekxg8g1r - Curso completo para iniciantes
* [Documentação primeiros passos mysql] https://dev.mysql.com/doc/mysql-getting-started/en/ - Mysql
* [Manual de referência mysql] https://dev.mysql.com/doc/refman/9.7/en/keywords.html - Mysql
* [Guia de backup e restauração] https://dev.to/jeanmfdias/guia-completo-de-backup-e-restauracao-no-mysql-3ie - Backup e restauração
* [Guia basico mysql] https://www.devmedia.com.br/guia/tecnologia-mysql/34335 - Introdução ao mysql
* [Guia completo mysql feito por DIO] https://www.dio.me/articles/mysql-e-sql-guia-completo-com-conceitos-e-principais-comandos-f220aaaa1d4e - Guia completo
* [Ebook mysql completo] https://ler.amazon.com.br/kp/card?asin=B0GMRSVCFB&preview=inline&linkCode=kpe&tag=tpltrs-20&ref_=cm_sw_r_kb_dp_PSGXyb2MC8RPW - Ebook
* [Arquitetura completa] https://dev.to/farhadrahimiklie/mysql-the-complete-guide-for-developers-2025-edition-19li - Arquitetura
* [Padronização de bancos] https://dev.to/felipecezar01/normalizacao-de-banco-de-dados-das-origens-as-5-formas-normais-bcnf-com-exemplos-praticos-4k0f - Padronização de banco de dados
* [Utilizando Stored Procedures, Views e Triggers no MySQL] https://www.devmedia.com.br/utilizando-stored-procedures-views-e-triggers-no-mysql/16471

## 🛠️ Engenharia de Prompts e Cicatrizes (Troubleshooting)

Nesta seção estão documentados os testes de comunicação com a Inteligência Artificial, destacando a evolução das perguntas e a gestão das limitações da ferramenta com base nas fontes carregadas.

### 🧪 Teste de Prompts Eficientes
* **Prompt de Agregação:** *"Com base no material enviado, explique como as cláusulas GROUP BY e HAVING são utilizadas na análise de dados e qual a diferença entre WHERE e HAVING."*
  * **Resultado:** A IA entregou uma distinção clara entre a filtragem de linhas (`WHERE`) e a filtragem de grupos agregados (`HAVING`).
* **Prompt de Glossário:** *"Crie uma tabela de glossário explicando de forma objetiva os seguintes termos em MySQL: Primary Key, Foreign Key, INNER JOIN, LEFT JOIN e INDEX."*
  * **Resultado:** Gerou uma tabela concisa e ideal para consultas rápidas.

### ⚡ Cicatriz / Troubleshooting (Limitação de Contexto e Escopo)
* **Objetivo do Teste:** Consultar a aplicação de *Window Functions* (`AVG() OVER()`) para análises móveis/temporais em MySQL.
* **Prompt Utilizado:** *"Como faço para criar uma janela móvel (Window Function como AVG() OVER()) no MySQL?"*
* **Resultado Obtido:** A IA identificou que as palavras-chave `OVER` e `WINDOW` constavam nas fontes, mas apontou que os arquivos não traziam detalhes práticos ou exemplos de código sobre *Window Functions*, cobrindo apenas agregações tradicionais com `GROUP BY`.
* **Aprendizado Técnico:** O NotebookLM respeita rigorosamente a curadoria fornecida. Para abordar conceitos avançados (como `PARTITION BY` e `ROWS BETWEEN`), faz-se necessário expandir o acervo de fontes da base de conhecimento.

## 📖 Miniguia de Estudo: MySQL (Entrega Final)

### 📌 Resumo Estruturado: Estrutura de Consultas DQL
Para realizar análises de dados eficientes em MySQL, a ordem de execução lógica e de escrita dos comandos segue a estrutura:

1. **`SELECT`**: Define as colunas ou agregações a serem exibidas.
2. **`FROM`**: Especifica a tabela de origem dos dados.
3. **`JOIN`**: Conecta tabelas relacionadas por meio de chaves primárias/estrangeiras.
4. **`WHERE`**: Filtra as linhas individuais com base em condições antes da agregação.
5. **`GROUP BY`**: Agrupa os dados com base em uma ou mais colunas categorizadas.
6. **`HAVING`**: Filtra os grupos resultantes da agregação (usado com `SUM`, `AVG`, `COUNT`, etc.).
7. **`ORDER BY`**: Ordena o resultado de forma ascendente (`ASC`) ou descendente (`DESC`).

---

### 📚 Glossário de Conceitos Fundamentais

| Termo | Descrição |
| :--- | :--- |
| **Primary Key (PK)** | Identificador único de um registro em uma tabela. |
| **Foreign Key (FK)** | Chave que estabelece a relação entre duas tabelas. |
| **INNER JOIN** | Retorna apenas os registros que possuem correspondência em ambas as tabelas. |
| **LEFT JOIN** | Retorna todos os registros da tabela à esquerda e os correspondentes da direita. |
| **INDEX** | Estrutura de otimização que acelera a busca e consulta de dados no banco. |

---

### 🔄 Prompts Reutilizáveis para Revisão Futura
Guarde estes prompts para utilizar em futuras sessões de estudo com IA:

* **Para Explicação de Sintaxe:** *"Atue como um DBA Senior e me explique a diferença de performance e uso entre o INNER JOIN e o LEFT JOIN com exemplos em MySQL."*
* **Para Resolução de Problemas:** *"Tenho a seguinte consulta em MySQL [inserir código] que está lenta. Como posso otimizá-la usando índices ou reestruturando as cláusulas?"*
* **Para Criação de Cenários:** *"Gere um script fictício de tabela de vendas e escreva 3 exercícios de consultas SQL com nível fácil, médio e difícil para eu praticar."*
