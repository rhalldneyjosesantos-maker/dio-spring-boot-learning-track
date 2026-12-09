# DIO Spring Boot - Curso 03: Spring Security (proposal-management)

## Introdução

Este módulo apresenta autenticação e autorização em aplicações Spring Boot usando Spring Security.

A implementação mantém uma estrutura orientada a DDD, para que as preocupações de segurança se integrem sem colapsar as fronteiras do domínio.

## Contexto do código

O projeto oferece uma API de gerenciamento de propostas com dois módulos principais:

- `auth`: identidade, fluxo de autenticação e configuração de autorização
- `proposal`: ciclo de vida da proposta e listagem com escopo de acesso

Fluxo típico:

1. O usuário faz login por meio de um endpoint REST.
2. O contexto da sessão é estabelecido.
3. As ações sobre propostas são autorizadas com base em papel e escopo.

## Estrutura do projeto

- `src/main/java/dio/proposalmanagement/auth`
  - Configuração de segurança e integração de usuários.
- `src/main/java/dio/proposalmanagement/proposal/domain`
  - Modelo de proposta e contratos de domínio.
- `src/main/java/dio/proposalmanagement/proposal/application`
  - Casos de uso e estratégias de listagem.
- `src/main/java/dio/proposalmanagement/proposal/infrastructure`
  - Adaptadores HTTP e JPA.

## Tópicos específicos do módulo

### Autenticação REST

- Endpoint de login: `POST /api/auth/login`.
- `RestUsernamePasswordAuthenticationFilter` lê as credenciais em JSON.
- `SecurityConfig` centraliza as regras de proteção dos endpoints.

### Modelo de sessão com estado

- O módulo usa autenticação baseada em sessão HTTP.
- Isso destaca o comportamento padrão do Spring Security antes das variantes baseadas em token.

### Sinal de fronteira de contexto

- `proposal` usa `Owner` como conceito de domínio, em vez de expor diretamente a semântica de `User`.
- Isso favorece uma evolução mais clara dos bounded contexts.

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

Exemplo de requisição de login:

```bash
curl -i -c cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"username":"fitness_vibe","password":"password"}' \
  http://localhost:8080/api/auth/login
```

## Observações

- Módulo educacional focado em aplicar segurança em arquitetura em camadas.
- A autenticação baseada em sessão pode evoluir depois para estratégias de token sem estado.
