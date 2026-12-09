# DIO Spring Boot Learning Track

Trilha de aprendizado Spring Boot da DIO (Digital Innovation One). Este repositório organiza a trilha de aprendizado Spring Boot em módulos focados, cada um com exemplos executáveis, testes e uma arquitetura consistente inspirada em DDD.

> Observação: alguns módulos ainda estão em evolução. Cada pasta de módulo contém seu próprio README com detalhes, instruções de execução e notas de implementação.

## Objetivos de aprendizado

- Aprender a modelar domínios usando DDD, incluindo entidades, objetos de valor e regras de negócio.
- Construir REST APIs com Spring Web, incluindo controllers, DTOs e tratamento de exceções.
- Aplicar Spring Data (JPA, MongoDB e Redis) para persistência.
- Proteger aplicações com Spring Security e autenticação baseada em JWT.
- Integrar serviços externos com Spring Cloud OpenFeign.
- Trabalhar com Spring AI e LLMs para recursos inteligentes.

## Módulos

| Módulo | Tópico | Descrição |
| ------ | ----- | --------- |
| [00-domain-driven-design](00-domain-driven-design/README.md) | DDD | Modelagem de domínio: entidades, objetos de valor, repositórios e casos de uso. |
| [01-spring-web](01-spring-web/README.md) | Spring Web | REST API com Spring Web, DTOs e tratamento de exceções. |
| [02-spring-data](02-spring-data/README.md) | Spring Data | Persistência com Spring Data JPA, MongoDB e Redis. |
| [03-spring-security](03-spring-security/README.md) | Spring Security | Autenticação, autorização e segurança com JWT. |
| [04-spring-cloud-openfeign](04-spring-cloud-openfeign/README.md) | OpenFeign | Integração declarativa com serviços HTTP externos. |
| [05-spring-ai](05-spring-ai/README.md) | Spring AI | Integração de LLMs com Spring AI. |

## Pré-requisitos

- JDK 21+
- Gradle (wrapper incluído em cada módulo)
- Docker (opcional, usado em alguns módulos para bancos de dados e cache)

## Executando com Docker Compose

Alguns módulos fornecem um arquivo `compose.yml` para subir serviços de infraestrutura localmente. Por exemplo:

```bash
docker compose up -d
```

Isso sobe dependências como bancos de dados ou caches de que o módulo precisa. Verifique o README de cada módulo para saber quais serviços são necessários.

## Arquitetura compartilhada

Os módulos seguem uma estrutura consistente, inspirada em DDD e arquitetura limpa:

```text
domain/            # Entities, value objects, repository contracts
application/       # Use cases and application services
infrastructure/    # Persistence, HTTP clients, and other integrations
presentation/      # REST controllers and DTOs
```

### Identificadores fortemente tipados

Em vez de passar primitivos (`UUID`, `String`) em todos os lugares, os módulos encapsulam identificadores em tipos explícitos.

Benefícios:

- Melhor segurança em tempo de compilação (menos trocas acidentais de ID).
- Assinaturas mais expressivas (`findById(TaskId id)` comunica a intenção).
- Caminho mais limpo para evolução das regras e da validação de IDs.

### Padrão Repository

O contrato do repositório pertence ao lado de negócio, enquanto as implementações específicas de tecnologia ficam em `infrastructure/`.

Padrão usado neste repositório:

- Contrato de domínio: `XxxRepository` em `domain/`.
- Implementação adaptadora: JPA/em memória/etc. em `infrastructure/`.

Impacto arquitetural:

- A lógica de negócio depende de abstrações, não de frameworks de persistência.
- Trocar a tecnologia de armazenamento passa a ser uma mudança de adaptador, não uma reescrita do domínio.
- Testar casos de uso com repositórios falsos/mock fica mais simples.

### Casos de uso e Clean Architecture

Cada caso de uso modela uma capacidade de negócio (por exemplo, criar tarefa, listar propostas, analisar risco da empresa).

Fluxo comum:

1. O controller/listener recebe uma requisição externa.
2. Ele chama um caso de uso da aplicação.
3. O caso de uso orquestra objetos de domínio e contratos de repositório/gateway.
4. Os adaptadores de infraestrutura cuidam da persistência ou das integrações externas.

Por que isso é importante:

- Fronteiras claras de responsabilidade única.
- Maior facilidade de testes e refatoração.
- Melhor legibilidade dos fluxos de negócio.

### Suporte a Docker Compose em desenvolvimento

Vários módulos incluem `compose.yml` e suporte do Spring Boot ao Docker Compose.

Papel típico no desenvolvimento local:

- Iniciar os serviços de infraestrutura necessários (banco de dados/cache/dependências de mensageria).
- Manter a configuração local reproduzível para todos os estudantes.
- Reduzir o atrito na integração, padronizando as dependências do ambiente.

Observação: o comportamento exato pode variar conforme a configuração do módulo e o perfil de execução.

---

## Início rápido

Escolha um módulo e execute suas instruções locais:

```bash
cd 01-spring-web
./gradlew test
```

Para detalhes específicos de cada módulo, consulte sempre o README de cada módulo nos links acima.
