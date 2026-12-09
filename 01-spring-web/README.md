# DIO Spring Boot - Curso 01: Spring Web (task-manager)

## Introdução

Este módulo apresenta o desenvolvimento de REST API com Spring Boot, preservando os limites de arquitetura estabelecidos no Curso 00.

O foco é conectar endpoints HTTP a casos de uso sem mover regras de negócio para os controllers.

## Contexto do código

O projeto implementa uma API de gerenciamento de tarefas com operações CRUD:

- create task
- list tasks
- get task by id
- update task
- delete task

## Estrutura do projeto

- `src/main/java/dio/taskmanager/domain`
  - Modelo de domínio e contratos.
- `src/main/java/dio/taskmanager/application`
  - Casos de uso e modelos de entrada/saída.
- `src/main/java/dio/taskmanager/infrastructure`
  - Controller HTTP, mapeamento de exceções e adaptadores técnicos.

## Tópicos específicos do módulo

### Adaptador Spring Web

- `TaskController` expõe os endpoints `/tasks`.
- A validação das requisições usa `@Valid` e Jakarta Validation.
- `GlobalExceptionHandler` mapeia erros de domínio/aplicação para respostas HTTP.

### Documentação da API com Spring REST Docs

- `TaskControllerTest` gera snippets em `build/generated-snippets`.
- O Asciidoctor monta a documentação a partir do comportamento testado.

## Referências de arquitetura compartilhada

Os conceitos comuns de arquitetura estão documentados no README raiz:

- [DDD layers](../README.md#ddd-layered-architecture)
- [Class vs record](../README.md#java-class-vs-java-record-in-domain-modeling)
- [Strong typed identifiers](../README.md#strong-typed-identifiers)
- [Repository pattern](../README.md#repository-pattern)
- [Use cases and Clean Architecture](../README.md#use-cases-and-clean-architecture)
- [Docker Compose support](../README.md#docker-compose-support-in-development)

## Como executar

```bash
./gradlew test
./gradlew asciidoctor
./gradlew bootRun
```

Caminhos úteis:

- `build/generated-snippets`
- `src/docs/asciidoc/index.adoc`

## Observações

- Use `./gradlew test` para executar os testes da API.
- O projeto foi inicialmente criado a partir de um módulo anterior do curso (spring-data) e depois foi ajustado para Spring Web.
