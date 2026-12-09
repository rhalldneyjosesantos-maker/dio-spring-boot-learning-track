# DIO Spring Boot - Curso 02: Spring Data (marketplace)

## Introdução

Este módulo explora o Spring Data em uma aplicação modular orientada a DDD.

O objetivo é mostrar como diferentes bounded contexts podem usar diferentes tecnologias de persistência, preservando a consistência arquitetural.

## Contexto do código

O projeto simula um marketplace com três contextos principais:

- `registration`: cadastro de clientes
- `catalog`: catálogo de eventos e metadados
- `ticketing`: seleção de assentos e controle de bloqueio

Tecnologias de dados usadas no módulo:

- MySQL
- MongoDB
- PostgreSQL
- Redis

## Estrutura do projeto

Estrutura comum de contexto:

```text
<context>/
domain/          -> entities, value objects, contracts
application/     -> use cases and orchestration
infrastructure/  -> adapters (REST, JPA, Mongo, Redis, listeners)
```

## Tópicos específicos do módulo

### Estratégia multi-banco de dados

- Bancos relacionais e de documentos são usados conforme as necessidades de cada contexto.
- O Redis é usado para cache e cenários de bloqueio de curta duração.

### Cache e bloqueio de assentos

- Fluxos orientados à leitura podem usar anotações de cache.
- As chaves de bloqueio de assento combinam `eventId` e `seatId` com TTL para reduzir colisões de concorrência.

### Integração orientada a eventos

- O módulo demonstra a publicação/consumo de eventos entre contextos.
- Diferentes estilos de listener aparecem em pontos de integração com repositório, JPA e Mongo.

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
./gradlew bootRun
./gradlew test
```

## Observações

- Módulo educacional focado em trade-offs de persistência e arquitetura modular de dados.
- Os serviços de infraestrutura são definidos em `compose.yml` para suporte ao desenvolvimento local.
