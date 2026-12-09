# DIO Spring Boot - Final Project 05: Spring AI (budgeting)


## Introduction


This final module applies Spring AI in a budgeting API while preserving the same layered architecture used across the track.

The goal is to integrate AI capabilities without bypassing domain and use case boundaries.

## Code Context

The project processes voice commands to create and query financial transactions.

Primary flow:

1. Client uploads an audio file.
2. Audio is transcribed into text.
3. The model selects an application tool/use case.
4. The use case persists or queries transaction data.
5. The final response is converted to audio.

## Project Structure

- `src/main/java/dio/budgeting/domain`
  - Domain model and repository contract.
- `src/main/java/dio/budgeting/application`
  - Use cases used by both REST and AI tool calling.
- `src/main/java/dio/budgeting/infrastructure`
  - HTTP adapters, JPA adapters, and integration glue.

## Module-Specific Topics

### Speech-to-text

- Uses `TranscriptionModel` for audio transcription.
- Model settings are configured in `application.properties`.

### Tool calling

- `ChatClient` registers use-case tools.
- `@Tool` methods expose business capabilities to the model.

### Text-to-speech

- `TextToSpeechModel` produces MP3 output from final text.
- AI endpoint returns generated audio.

## Spring AI Documentation

- Spring AI Reference: https://docs.spring.io/spring-ai/reference/index.html
- ChatModel API: https://docs.spring.io/spring-ai/reference/api/chatmodel.html
- ChatClient API: https://docs.spring.io/spring-ai/reference/api/chatclient.html
- Tools API: https://docs.spring.io/spring-ai/reference/api/tools.html
- Audio Transcriptions API: https://docs.spring.io/spring-ai/reference/api/audio/transcriptions.html
- Audio Speech API: https://docs.spring.io/spring-ai/reference/api/audio/speech.html

## Shared Architecture References

Common architecture concepts are documented in the root README:

- [DDD layers](../README.md#ddd-layered-architecture)
- [Class vs record](../README.md#java-class-vs-java-record-in-domain-modeling)
- [Strong typed identifiers](../README.md#strong-typed-identifiers)
- [Repository pattern](../README.md#repository-pattern)
- [Use cases and Clean Architecture](../README.md#use-cases-and-clean-architecture)
- [Docker Compose support](../README.md#docker-compose-support-in-development)

## How to Run

Set your OpenAI API key:

```bash
export OPENAI_API_KEY="your_api_key_here"
```

Run the application and tests:

```bash
./gradlew bootRun
./gradlew test
```

## Notes

- Educational final project focused on AI plus architectural discipline.
- External provider integration tests may require active credentials.

---

## Entrega do desafio — evolução (fork)

> Esta seção documenta a entrega do Desafio de Projeto "Desenvolvendo sua API Inteligente com Reconhecimento de Fala e Spring Boot", do bootcamp Itaú - Java com Inteligência Artificial (DIO).

### O que o projeto faz

Uma API de orçamento que recebe comandos de voz: o áudio é transcrito para texto, o `ChatClient` do Spring AI interpreta a intenção do comando e executa funções reais por Tool Calling — registrar uma transação, listar transações por categoria e, nesta evolução, calcular o total gasto em uma categoria — persistindo os dados e devolvendo a resposta final em áudio (Text-to-Speech).

### Como executar

Pré-requisitos: Java 25, Docker e uma chave da API da OpenAI.

```bash
export OPENAI_API_KEY=<sua-chave>
docker compose up -d
./gradlew bootRun
```

A API sobe em `http://localhost:8080`.

### Melhoria implementada

- **Nova ferramenta `calculate-total-by-category`**: o caso de uso `CalculateTotalByCategoryUseCase` soma os valores de todas as transações de uma categoria (valores em centavos) e foi registrado como ferramenta do `ChatClient`, para que o assistente responda perguntas como "quanto gastei com mercado?".
- **Novo endpoint `GET /transactions/{category}/total`**: retorna o total gasto na categoria, sem passar pela IA.
- **Prompt do sistema**: orientação para o assistente usar a ferramenta de total sempre que perguntarem o total gasto em uma categoria.
- **Documentação**: esta seção do README, com os endpoints, exemplos de requisições e o fluxo de testes.

### Tecnologias

Java 25, Spring Boot 4.0.5, Spring AI 2.0.0-M4 (`ChatModel`, `TranscriptionModel` e `TextToSpeechModel` da OpenAI: chat `gpt-4o-mini`, transcrição `whisper-1` em português, voz `gpt-4o-mini-tts` com voz `nova`), Spring Web, Spring Data JPA, MySQL (via Docker Compose) e Gradle.

### Endpoints

| Método | Endpoint | Descrição |
| ------ | -------- | ---------- |
| POST | `/transactions` | Registra uma transação (`description`, `amount` em centavos, `category`) |
| GET | `/transactions/{category}` | Lista as transações de uma categoria |
| GET | `/transactions/{category}/total` | Total gasto em uma categoria (novo) |
| POST | `/transactions/ai` | Envia um áudio (`multipart/form-data`, campo `file`) e recebe a resposta em MP3 |

Categorias: `GROCERIES`, `TRANSPORTATION`, `ENTERTAINMENT`, `UTILITIES`, `HEALTHCARE`, `EDUCATION` e `OTHER`.

### Como testar o fluxo principal

```bash
# 1. Registrar uma transação (ex.: R$ 250,00 em mercado)
curl -X POST http://localhost:8080/transactions \
  -H "Content-Type: application/json" \
  -d '{"description": "Supermercado", "amount": 25000, "category": "GROCERIES"}'

# 2. Listar as transações da categoria
curl http://localhost:8080/transactions/GROCERIES

# 3. Consultar o total gasto na categoria
curl http://localhost:8080/transactions/GROCERIES/total

# 4. Fluxo por voz: enviar um áudio com um comando e receber a resposta em MP3
curl -X POST http://localhost:8080/transactions/ai \
  -F "file=@comando.mp3" --output resposta.mp3
```

Os testes de integração (sufixo `IT`) são executados com `./gradlew test`.

### O que aprendi durante o desafio

- Integrar LLMs a uma aplicação Java com Spring AI (`ChatClient`, `ChatModel`, transcrição e síntese de voz);
- Usar Tool Calling para o modelo executar funções reais da aplicação, em vez de apenas gerar texto;
- Organizar o projeto em camadas (domínio, aplicação e infraestrutura), com portas e adaptadores;
- Configurar e testar uma API que depende de serviços externos (OpenAI) e de infraestrutura (MySQL via Docker Compose).
