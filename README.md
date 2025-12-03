# Guia de Estudos: Banco de Dados

Este guia foi elaborado a partir do questionário enviado, abordando os principais conceitos de bancos de dados relacionais e não relacionais, SQL e JSON.

## 1. Fundamentos de SQL

Nesta seção, vamos abordar os comandos e conceitos básicos de SQL que apareceram no questionário.

### 1.1. `CREATE TABLE`

O comando `CREATE TABLE` é utilizado para criar uma nova tabela em seu banco de dados. Ao criar uma tabela, você define as colunas que ela terá e os tipos de dados que cada coluna pode armazenar.

**Exemplo:**

```sql
CREATE TABLE clientes (
  id_cliente INT AUTO_INCREMENT PRIMARY KEY,
  nome_cliente VARCHAR(255),
  idade_cliente INT(3)
);
```

Neste exemplo, criamos uma tabela chamada `clientes` com três colunas:

*   `id_cliente`: um número inteiro que se auto incrementa e é a chave primária da tabela.
*   `nome_cliente`: um texto de até 255 caracteres para armazenar o nome do cliente.
*   `idade_cliente`: um número inteiro de até 3 dígitos para a idade do cliente.

### 1.2. `INSERT INTO`

O comando `INSERT INTO` é usado para adicionar novos registros (linhas) a uma tabela existente.

**Exemplo:**

```sql
INSERT INTO clientes (nome_cliente, idade_cliente) VALUES ('Marina', 25);
```

Este comando insere uma nova linha na tabela `clientes`, com o `nome_cliente` 'Marina' e a `idade_cliente` 25.

### 1.3. `PRIMARY KEY`

A `PRIMARY KEY` (Chave Primária) é uma restrição que identifica de forma única cada registro em uma tabela. A coluna definida como chave primária não pode conter valores nulos e deve ter um valor único para cada linha.

### 1.4. `AUTO_INCREMENT`

O `AUTO_INCREMENT` é um recurso que permite que um número único seja gerado automaticamente quando um novo registro é inserido em uma tabela. Geralmente, é usado em colunas de chave primária.

### 1.5. `VARCHAR(n)`

`VARCHAR(n)` é um tipo de dado de caractere de comprimento variável. O `n` representa o número máximo de caracteres que a coluna pode armazenar. Por exemplo, `VARCHAR(255)` pode armazenar qualquer texto com até 255 caracteres.

## 2. Junções (JOINs) em SQL

As junções são usadas para combinar linhas de duas ou mais tabelas com base em uma coluna relacionada entre elas.

### 2.1. `INNER JOIN`

O `INNER JOIN` retorna registros que têm valores correspondentes em ambas as tabelas. Se um registro na Tabela A não tiver uma correspondência na Tabela B, ele não será incluído no resultado.

**Conceito-chave:** Retorna apenas a interseção entre as duas tabelas.

### 2.2. `LEFT JOIN`

O `LEFT JOIN` (ou `LEFT OUTER JOIN`) retorna todos os registros da tabela da esquerda (a primeira tabela mencionada) e os registros correspondentes da tabela da direita. Se não houver correspondência, o resultado é `NULL` no lado direito.

**Conceito-chave:** Ideal para quando você quer todos os dados de uma tabela principal (à esquerda), independentemente de terem uma correspondência na tabela secundária (à direita). Por exemplo, listar todos os clientes e seus pedidos, incluindo clientes que ainda não fizeram pedidos.

### 2.3. `RIGHT JOIN`

O `RIGHT JOIN` (ou `RIGHT OUTER JOIN`) é o oposto do `LEFT JOIN`. Ele retorna todos os registros da tabela da direita (a segunda tabela mencionada) e os registros correspondentes da tabela da esquerda. Se não houver correspondência, o resultado é `NULL` no lado esquerdo.

**Conceito-chave:** Útil quando o foco está na tabela secundária. Por exemplo, listar todos os pedidos e os clientes que os fizeram, incluindo pedidos que, por algum motivo, não estão associados a nenhum cliente.

## 3. Chaves e Operações

### 3.1. `FOREIGN KEY`

A `FOREIGN KEY` (Chave Estrangeira) é uma chave usada para vincular duas tabelas. É um campo (ou coleção de campos) em uma tabela que se refere à `PRIMARY KEY` em outra tabela. A tabela que contém a chave estrangeira é chamada de tabela filha, e a tabela que contém a chave primária é chamada de tabela pai.

**Conceito-chave:** Garante a integridade referencial dos dados, ou seja, que um valor que aponta para outra tabela realmente exista nessa outra tabela.

### 3.2. Operações Matemáticas em SQL

O SQL permite a execução de operações matemáticas diretamente nas suas consultas, o que é útil para criar relatórios e análises.

*   **Soma (`+`):** Adiciona dois valores numéricos.
*   **Subtração (`-`):** Subtrai um valor numérico de outro.
*   **Multiplicação (`*`):** Multiplica dois valores numéricos.
*   **Divisão (`/`):** Divide um valor numérico por outro.

## 4. Bancos de Dados Relacionais vs. Não Relacionais (NoSQL)

O questionário aborda as diferenças fundamentais entre esses dois tipos de bancos de dados.

| Característica | Bancos de Dados Relacionais (SQL) | Bancos de Dados Não Relacionais (NoSQL) |
| :--- | :--- | :--- |
| **Estrutura** | Dados organizados em tabelas com linhas e colunas. Esquema rígido e predefinido. | Modelos de dados flexíveis: documentos (JSON), grafos, chave-valor, etc. Esquema dinâmico. |
| **Linguagem** | SQL (Structured Query Language) como padrão. | Varia de acordo com o banco (ex: MQL para MongoDB), mas muitas vezes com APIs próprias. |
| **Escalabilidade** | Geralmente escalam verticalmente (aumentando os recursos de um único servidor). | Geralmente escalam horizontalmente (distribuindo a carga entre vários servidores). |
| **Exemplos** | MySQL, PostgreSQL, SQL Server, Oracle. | MongoDB, Cassandra, Redis, Neo4j. |

**Ponto principal:** A escolha entre relacional e NoSQL depende da aplicação. Aplicações que exigem consistência e transações complexas (como sistemas financeiros) se beneficiam do modelo relacional. Aplicações que precisam de alta flexibilidade, grandes volumes de dados e escalabilidade rápida (como redes sociais ou big data) costumam usar NoSQL.

## 5. MongoDB e Strings de Conexão

O MongoDB é um dos bancos de dados NoSQL mais populares, e a forma como as aplicações se conectam a ele é através de uma string de conexão.

### 5.1. String de Conexão

Uma string de conexão é um endereço que contém todas as informações necessárias para que uma aplicação possa se conectar a um servidor de banco de dados. Ela geralmente inclui:

*   **Protocolo:** O tipo de banco de dados (ex: `mongodb://`).
*   **Host:** O endereço do servidor (ex: `localhost` ou um IP).
*   **Porta:** A porta em que o servidor está escutando (a padrão do MongoDB é `27017`).
*   **Credenciais (opcional):** Nome de usuário e senha.
*   **Nome do banco (opcional):** O banco de dados específico a ser acessado.

**Exemplo:**

`mongodb://localhost:27017`

Esta string indica que a aplicação deve se conectar a um servidor MongoDB que está rodando na mesma máquina (`localhost`) na porta `27017`.

## 6. JSON (JavaScript Object Notation)

JSON é um formato de dados leve e de fácil leitura para humanos e máquinas. É amplamente utilizado para a troca de informações em aplicações web e é o formato padrão para documentos no MongoDB.

### 6.1. Estrutura do JSON

O JSON é construído sobre duas estruturas:

*   **Pares chave-valor:** Um conjunto de pares onde uma `chave` (sempre uma string entre aspas duplas) é associada a um `valor`. Ex: `"nome": "João"`.
*   **Listas ordenadas (Arrays):** Uma coleção de valores, separados por vírgulas e dentro de colchetes `[]`.

**Exemplo de um documento JSON válido:**

```json
{
  "nome": "João",
  "idade": 20,
  "tecnologias": ["Python", "SQL", "JavaScript"]
}
```

**Atenção:** As chaves (keys) devem sempre estar entre aspas duplas.

### 6.2. Tipos de Dados em JSON

Os tipos de dados mais comuns que um valor pode ter em JSON são:

*   **String:** Texto entre aspas duplas (ex: `"Olá, mundo!"`).
*   **Número:** Inteiro ou ponto flutuante (ex: `100`, `3.14`).
*   **Booleano:** `true` ou `false`.
*   **Array:** Uma lista de valores (ex: `[1, 2, 3]`).
*   **Objeto:** Um novo conjunto de pares chave-valor (ex: `{"cidade": "São Paulo"}`).
*   **Null:** Representa um valor nulo ou vazio.

### 6.3. Consultas no MongoDB com Sintaxe JSON

O MongoDB utiliza uma sintaxe semelhante ao JSON para realizar consultas. Os operadores de consulta são prefixados com um cifrão (`$`).

**Exemplo de consulta:**

```json
{ "idade": { "$gte": 17 } }
```

Esta consulta retorna todos os documentos da coleção onde o campo `idade` tem um valor **maior ou igual a (`$gte`)** 17.

*   `$gte`: Greater Than or Equal (Maior ou Igual a)
*   `$gt`: Greater Than (Maior que)
*   `$lte`: Less Than or Equal (Menor ou Igual a)
*   `$lt`: Less Than (Menor que)
*   `$eq`: Equal (Igual a)
*   `$ne`: Not Equal (Diferente de)
