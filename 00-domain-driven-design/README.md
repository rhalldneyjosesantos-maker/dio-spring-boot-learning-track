# DIO Spring Boot - Curso 00: Introdução ao DDD (catalog)

## Introdução

Este módulo inicia a trilha com os fundamentos de Domain-Driven Design (DDD) em uma pequena aplicação Spring Boot.

O objetivo é compreender os limites entre domínio/aplicação/infraestrutura antes de introduzir APIs web.

## Contexto do código

Este projeto modela um fluxo simples de catálogo: adicionar um livro a partir de um ISBN.

Fluxo principal:

1. Criar um objeto de valor `Isbn`.
2. Executar `AddBookToCatalogUseCase`.
3. Buscar dados externos usando `BookSearchGateway`.
4. Construir a entidade de domínio `Book`.
5. Persistir por meio de `BookRepository`.

## Estrutura do projeto

- `src/main/java/dio/catalog/domain`
  - Modelo de domínio e contratos.
- `src/main/java/dio/catalog/application`
  - Casos de uso e portas de aplicação.
- `src/main/java/dio/catalog/infrastructure`
  - Adaptadores técnicos (JPA, cliente externo).

## Tópicos específicos do módulo

### Ponto de entrada test-first

Não há camada web neste módulo.

Comece por:

- `src/test/java/dio/catalog/application/AddBookToCatalogUseCaseTest.java`

### Testes de integração com Testcontainers

O teste principal usa um contêiner PostgreSQL real para validar o comportamento de persistência.

## Referências de arquitetura compartilhada

Os conceitos comuns de arquitetura estão documentados no README raiz:

- [DDD layers](../README.md#ddd-layered-architecture)
- [Class vs record](../README.md#java-class-vs-java-record-in-domain-modeling)
- [Strong typed identifiers](../README.md#strong-typed-identifiers)
- [Repository pattern](../README.md#repository-pattern)
- [Use cases and Clean Architecture](../README.md#use-cases-and-clean-architecture)
- [Docker Compose support](../README.md#docker-compose-support-in-development)

## Como executar

Execute o teste do cenário principal:

```bash
./gradlew test --tests "dio.catalog.application.AddBookToCatalogUseCaseTest"
```

## Observações

- Projeto educacional focado nos fundamentos de arquitetura.
