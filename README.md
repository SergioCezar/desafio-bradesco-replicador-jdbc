# Replicador de Banco de Dados - Integração de Postos de Combustível

> **Desafio Técnico — Java (Júnior / Pleno / Sênior)**
>
> Sistema de replicação de dados assíncrona focado em consistência, arquitetura de software e alta performance utilizando JDBC puro.

---

## Sobre o Projeto

Este software foi desenvolvido para simular um cenário real de integração de sistemas. Ele atua como um **motor de replicação de banco de dados**, responsável por copiar dados operacionais do sistema de um posto de combustível (Banco Origem) para um ou múltiplos bancos de backup/análise (Bancos Destino).

Toda a orquestração do sistema — quais tabelas replicar, de onde e para onde — é gerenciada dinamicamente através de um **Banco de Controle**, garantindo uma arquitetura limpa, configurável e altamente escalável.

## Arquitetura do Sistema

O ecossistema é estritamente dividido em três papéis de banco de dados (PostgreSQL):

1. **Banco de Controle (Gerencial):** O "cérebro" do replicador. Armazena as conexões JDBC, configurações de processos, mapeamento de tabelas (Origem x Destino) e os status de habilitação das direções.

2. **Banco Origem (Operacional):** O sistema do posto de combustível. Contém as tabelas de negócio (`funcionarios`, `clientes`, `bombas`, `abastecimentos`).

3. **Bancos Destino (Clones):** Os bancos que recebem as cópias fiéis dos dados. O sistema suporta replicação de 1 Origem para N Destinos simultaneamente.

## Funcionalidades e Requisitos Atendidos

- [x] **Configuração Dinâmica:** Leitura de propriedades e conexões via Banco de Controle, sem *hardcode* de credenciais no motor.
- [x] **Replicação Completa (Full Load) e Incremental:** Estratégia resiliente de *Upsert* utilizando `INSERT`, `UPDATE` e sincronização incremental para garantir consistência dos dados.
- [x] **Execução Multiplataforma:**
    - **Interface Gráfica (Windows/Desktop):** Telas nativas em Java Swing para cadastrar, editar e excluir configurações e visualizar processos.
    - **Serviço Headless (Linux/Servidores):** Execução em *background* sem dependência de interface gráfica.
- [x] **Motor Assíncrono:** Execução automática via `Threads` nativas do Java, operando em loops controlados com *sleep* parametrizado.
- [x] **Múltiplos Destinos:** Processamento isolado. Se a replicação para um destino falhar, os demais continuam operando normalmente.
- [x] **JDBC Puro (Sem ORM):** Utilização de `PreparedStatement`, `ResultSetMetaData`, `Batch Processing` (`addBatch` / `executeBatch`) e SQL dinâmico.
- [x] **Controle Transacional (ACID):** Uso de `setAutoCommit(false)`, `commit()` e `rollback()` para garantir integridade em operações em lote.
- [x] **Replicação Incremental:** Estrutura preparada para sincronização baseada em fila (`replication_queue`) utilizando operações de INSERT, UPDATE e DELETE.

## Tecnologias Utilizadas

- **Linguagem:** Java 21
- **Interface Gráfica:** Java Swing
- **Acesso a Dados:** JDBC (Java Database Connectivity)
- **Padrão de Projeto:** DAO (Data Access Object)
- **Banco de Dados:** PostgreSQL 18
- **Concorrência:** Java Threads / Runnable

---

## Como Configurar o Ambiente

### 1. Preparação dos Bancos de Dados

Dentro da pasta `scripts_sql` do projeto encontram-se os scripts necessários para criação das estruturas do sistema.

Crie os seguintes bancos no PostgreSQL:

- `controle`
- `origem`
- `destino`

Depois:

1. Execute o script `01_script_controle.sql` no banco `controle`.
2. Execute o script `02_script_origem_destino.sql` nos bancos `origem` e `destino`.

Os bancos de origem e destino devem possuir exatamente a mesma estrutura relacional.

---

### 2. Configuração do Projeto

- Instale o **JDK 21**
- Adicione o driver JDBC do PostgreSQL ao classpath:

```text
postgresql-42.x.x.jar
```

---

## ▶️ Como Executar

O sistema possui dois modos de execução.

### Windows — Interface Gráfica

Modo ideal para:
- configuração
- cadastro de direções
- gerenciamento visual dos processos

Execute a classe `Main` sem parâmetros:

```bash
java -cp ".;postgresql-42.x.x.jar" Main
```

---

### Linux / Produção — Serviço em Background

Modo ideal para execução contínua em servidores.

Execute com:

```bash
java -cp ".:postgresql-42.x.x.jar" Main servico=yes
```

Neste modo o sistema:
- inicia a thread de replicação
- consulta o banco de controle periodicamente
- executa os ciclos automáticos de sincronização

---

## Funcionamento da Replicação

O sistema realiza:

1. Leitura das configurações no banco de controle.
2. Conexão dinâmica com banco origem e destino.
3. Leitura dos dados da origem via SQL parametrizado.
4. Replicação utilizando:
    - `INSERT`
    - `UPDATE`
    - `DELETE`
5. Controle incremental através da tabela:

```text
replication_queue
```

A replicação ocorre de forma assíncrona e transacional.

---

## 📂 Estrutura do Projeto

```text
src/
 ├── database/
 │    ├── dao/
 │    │     ├── DirecaoDAO.java
 │    │     ├── OrigemDAO.java
 │    │     ├── ProcessoTabelaDAO.java
 │    │     └── ReplicacaoProcessoDAO.java
 │    │
 │    └── model/
 │          ├── TB_REPLICACAO_DIRECAO.java
 │          ├── TB_REPLICACAO_PROCESSO.java
 │          └── TB_REPLICACAO_PROCESSO_TABELA.java
 │
 ├── service/
 │    └── ReplicacaoExecutar.java
 │
 ├── view/
 │    ├── TelaReplicacaoDirecaoView.java
 │    ├── TelaReplicacaoProcessoTabelaView.java
 │    └── TelaReplicacaoProcessoView.java
 │
 └── Main.java

scripts_sql/
 ├── 01_script_controle.sql
 └── 02_script_origem_destino.sql
```

---

## Conceitos Aplicados

- JDBC puro
- SQL dinâmico
- Processamento em lote
- Programação concorrente
- Arquitetura multicamadas
- DAO Pattern
- Controle transacional
- Replicação assíncrona
- Sincronização incremental
- Tratamento de falhas
- Separação de responsabilidades

---