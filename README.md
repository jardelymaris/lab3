# Agenda de Contatos (CLI)

Aplicacao Java de linha de comando para gerenciar contatos em uma agenda simples com 100 posicoes.

## Visao geral

Este projeto implementa uma agenda em memoria com operacoes basicas:

- cadastrar contato em uma posicao (1 a 100)
- listar contatos cadastrados
- exibir um contato por posicao
- sair da aplicacao

O foco do codigo e didatico: estrutura pequena, sem frameworks e com testes unitarios.

## Funcionalidades

- Menu interativo no terminal
- Validacao de posicao da agenda
- Sobrescrita de contato ao cadastrar na mesma posicao
- Validacao de dados do contato (nome, sobrenome e telefone nao podem ser nulos ou vazios)
- Testes unitarios para regras principais de `Agenda` e `Contato`

## Estrutura do projeto

```text
.
|-- src/
|   `-- menu/
|       |-- Menu.java
|       |-- Agenda.java
|       `-- Contato.java
|-- testes/
|   `-- menu/
|       |-- AgendaTest.java
|       `-- ContatoTest.java
|-- .project
|-- .classpath
`-- .settings/
```

## Requisitos

- Java 8 (ou compativel)
- (Opcional) Eclipse IDE para executar projeto e testes com configuracao ja existente
- JUnit 4 para execucao de testes fora da IDE

## Como executar

### Opcao 1: Eclipse (recomendado para este repositorio)

1. Importe o projeto existente (`File > Import > Existing Projects into Workspace`).
2. Execute a classe `menu.Menu` como `Java Application`.

### Opcao 2: Terminal (CLI)

No diretorio raiz do repositorio:

```bash
mkdir -p bin
javac -d bin src/menu/*.java
java -cp bin menu.Menu
```

## Como rodar testes

### Pelo Eclipse

- Execute as classes de teste em `testes/menu` como `JUnit Test`.

### Pelo terminal (exemplo com JUnit 4 instalado no sistema)

> Ajuste os caminhos dos JARs conforme seu ambiente.

```bash
mkdir -p bin
javac -d bin src/menu/*.java
javac -cp "bin:/usr/share/java/junit4.jar:/usr/share/java/hamcrest-core.jar" -d bin testes/menu/*.java
java -cp "bin:/usr/share/java/junit4.jar:/usr/share/java/hamcrest-core.jar" org.junit.runner.JUnitCore menu.AgendaTest menu.ContatoTest
```

## Fluxo da aplicacao

Classe de entrada: `menu.Menu`

Menu disponivel:

- `(C)`adastrar Contato
- `(L)`istar Contato
- `(E)`xibir Contato
- `(S)`air

## Regras importantes

- A agenda possui 100 posicoes validas (`1..100`).
- Cadastro em posicao fora do intervalo retorna falha.
- Exibicao de posicao invalida gera erro de indice.
- Exibicao de posicao vazia gera erro de referencia nula.

## Observacoes de manutencao

- O projeto nao usa Maven/Gradle neste estado atual.
- Nao ha persistencia de dados: os contatos sao perdidos ao encerrar a aplicacao.
- O repositorio esta pronto para evolucao futura com build tool e CI.
