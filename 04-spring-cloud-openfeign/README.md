# DIO Spring Boot - Curso 04: Spring Cloud OpenFeign (compliance)

## Introdução

Este módulo foca na integração com serviços externos usando Spring Cloud OpenFeign.

O cenário de negócio é um fluxo de onboarding de compliance com verificações de KYC e AML.

## Contexto do código

O projeto analisa o risco de empresas combinando regras internas com serviços externos de triagem.

Fluxo principal:

1. Receber os dados de cadastro da empresa.
2. Chamar os endpoints externos de KYC e AML por meio de clientes Feign.
3. Mapear as respostas externas para estruturas de domínio.
4. Avaliar o risco usando políticas de compliance.
5. Persistir a avaliação de risco.

## Estrutura do projeto

- `src/main/java/dio/compliance/domain`
  - Modelo central, políticas e contratos de repositório.
- `src/main/java/dio/compliance/application`
  - Caso de uso principal de orquestração (`AnalyzeCompanyRiskUseCase`).
- `src/main/java/dio/compliance/infrastructure`
  - Clientes Feign, DTOs e adaptadores de persistência.

## Tópicos específicos do módulo

### Clientes OpenFeign

- Interfaces HTTP declarativas reduzem o boilerplate de integração.
- Cada cliente encapsula um contrato externo.

### Tradução de fronteira

- Os DTOs de integração são convertidos em estruturas orientadas ao domínio.
- A lógica de domínio não depende dos formatos das APIs externas.

### Estratégia de resiliência

- O comportamento de fallback do Feign oferece degradação graciosa em falhas remotas.
- O caso de uso permanece previsível em interrupções parciais de integração.

## Referências de arquitetura compartilhada

Os conceitos comuns de arquitetura estão documentados no README raiz:

- [DDD layers](../README.md#ddd-layered-architecture)
- [Class vs record](../README.md#java-class-vs-java-record-in-domain-modeling)
- [Strong typed identifiers](../README.md#strong-typed-identifiers)
- [Repository pattern](../README.md#repository-pattern)
- [Use cases and Clean Architecture](../README.md#use-cases-and-clean-architecture)
- [Docker Compose support](../README.md#docker-compose-support-in-development)

## Configuração do Mockoon (simulação de API local)

Este módulo pode simular os serviços externos de KYC e AML localmente usando o Mockoon.

### Para que o Mockoon é usado aqui

- Simular endpoints externos de compliance sem chamar provedores reais.
- Manter o desenvolvimento local e as demonstrações reproduzíveis.
- Testar o comportamento da integração Feign com respostas controladas.

### Como instalar o Mockoon

- Acesse o site oficial: https://mockoon.com/
- Baixe o aplicativo Desktop para o seu sistema operacional e instale-o.
- Se preferir usar a CLI, siga as instruções de instalação da documentação oficial do Mockoon.

### Como usar neste projeto

1. Abra o Mockoon.
2. Importe os arquivos de ambiente em:
   - `src/main/resources/mockoon_kyc.json`
   - `src/main/resources/mockoon_aml.json`
3. Inicie os dois ambientes mock.
4. Execute a aplicação Spring Boot e chame o fluxo de compliance.

## Como executar

```bash
./gradlew bootRun
./gradlew test
```

## Observações

- Use o Mockoon para simular as integrações externas enquanto executa os testes localmente.
- O projeto é um exercício educacional de design de integração e não deve ser usado para fins de produção sem a devida validação de segurança.
