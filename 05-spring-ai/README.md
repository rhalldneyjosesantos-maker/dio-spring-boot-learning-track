# DIO Spring Boot - Projeto Final 05: Spring AI (budgeting)

## Introdução

Este módulo final aplica Spring AI em uma API de orçamento, preservando a mesma arquitetura em camadas usada em toda a trilha.

O objetivo é integrar recursos de IA sem contornar as fronteiras de domínio e de casos de uso.

## Contexto do código

O projeto processa comandos de voz para criar e consultar transações financeiras.

Fluxo principal:

1. O cliente envia um arquivo de áudio.
2. O áudio é transcrito para texto.
3. O modelo seleciona uma ferramenta/caso de uso da aplicação.
4. O caso de uso persiste ou consulta os dados das transações.
5. A resposta final é convertida em áudio.

## Estrutura do projeto

- `src/main/java/dio/budgeting/domain`
  - Modelo de domínio e contrato de repositório.
- `src/main/java/dio/budgeting/application`
  - Casos de uso utilizados tanto pelo REST quanto pela chamada de ferramentas de IA.
- `src/main/java/dio/budgeting/infrastructure`
  - Adaptadores HTTP, adaptadores JPA e integração.

## Tópicos específicos do módulo

### Conversão de fala em texto

- Usa `TranscriptionModel` para transcrição de áudio.
- As configurações do modelo estão em `application.properties`.

### Chamada de ferramentas

- O `ChatClient` registra as ferramentas dos casos de uso.
- Os métodos `@Tool` expõem capacidades de negócio ao modelo.

### Conversão de texto em fala

- O `TextToSpeechModel` produz saída em MP3 a partir do texto final.
- O endpoint de IA retorna o áudio gerado.

## Documentação do Spring AI

- Spring AI Reference: https://docs.spring.io/spring-ai/reference/index.html
- ChatModel API: https://docs.spring.io/spring-ai/reference/api/chatmodel.html
- ChatClient API: https://docs.spring.io/spring-ai/reference/api/chatclient.html
- Tools API: https://docs.spring.io/spring-ai/reference/api/tools.html
- Audio Transcriptions API: https://docs.spring.io/spring-ai/reference/api/audio/transcriptions.html
- Audio Speech API: https://docs.spring.io/spring-ai/reference/api/audio/speech.html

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

- O módulo precisa de uma chave da API da OpenAI para executar os recursos de IA.
- A chave da API é fornecida por meio de variáveis de ambiente.
- O `compose.yml` define o serviço MySQL usado pelo módulo.

---

## Entrega do desafio — evolução (fork)

> Este README evoluiu a partir do fork do projeto original (ver a referência do fork no repositório).

### O que o projeto faz

Uma API de orçamento que recebe comandos de voz: o áudio é transcrito para texto, o `ChatClient` do Spring AI decide qual ferramenta usar e a resposta volta em áudio (MP3).

### Como executar

Pré-requisitos: Java 25, Docker e uma chave da API da OpenAI.

```bash
export OPENAI_API_KEY=<sua-chave>
docker compose up -d
./gradlew bootRun
```

A API sobe em `http://localhost:8080`.

### Melhoria implementada

- **Nova ferramenta `calculate-total-by-category`**: o caso de uso `CalculateTotalByCategoryUseCase` soma os valores das transações de uma categoria e devolve o total em centavos.
- **Novo endpoint `GET /transactions/{category}/total`**: retorna o total gasto na categoria, sem passar pelo fluxo de voz.
- **Prompt do sistema**: orientação para o assistente usar a ferramenta de total sempre que perguntarem pelo total gasto em uma categoria.
- **Documentação**: esta seção do README, com os endpoints, exemplos de requisições e o fluxo de testes.

### Tecnologias

Java 25, Spring Boot 4.0.5, Spring AI 2.0.0-M4 (`ChatModel`, `TranscriptionModel` e `TextToSpeechModel`), Spring Web, Spring Data JPA, MySQL (via Docker Compose) e Gradle.

### Endpoints

| Método | Endpoint | Descrição |
| ------ | -------- | --------- |
| `POST` | `/ai/voice-command` | Envia um áudio e recebe a resposta em MP3. |
| `POST` | `/transactions` | Cria uma transação. |
| `GET` | `/transactions/{category}` | Lista transações da categoria. |
| `GET` | `/transactions/{category}/total` | Retorna o total gasto na categoria. |

Categorias válidas: `FOOD`, `TRANSPORT`, `LEISURE`, `HEALTH`, `EDUCATION`, `HOUSING`, `OTHER`.

### Como testar o fluxo principal

1. Crie uma transação:

```bash
curl -X POST http://localhost:8080/transactions \
  -H "Content-Type: application/json" \
  -d '{"category":"FOOD","amount":5000,"description":"Supermercado"}'
```

2. Consulte o total:

```bash
curl http://localhost:8080/transactions/FOOD/total
```

3. Envie um comando de voz:

```bash
curl -X POST http://localhost:8080/ai/voice-command \
  -F "file=@audio.mp3" --output resposta.mp3
```

Os testes de integração (sufixo `IT`) são executados com `./gradlew test`.

### O que aprendi durante o desafio

- Integrar LLMs a uma aplicação Java com Spring AI (`ChatClient`, `ChatModel`, transcrição e síntese de voz);
- Usar Tool Calling para o modelo executar funções reais da aplicação, em vez de apenas gerar texto;
- Organizar o projeto em camadas (domínio, aplicação e infraestrutura), com portas e adaptadores;
- Configurar e testar uma API que depende de serviços externos (OpenAI) e de infraestrutura (MySQL via Docker Compose).
