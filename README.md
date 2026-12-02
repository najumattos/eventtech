# EventosTech API

API REST para gerenciamento e consulta de eventos. O projeto usa Spring Boot, persiste eventos, endereços e cupons em PostgreSQL e integra o Amazon S3 para armazenar imagens de eventos.

## Tecnologias

- Java 21
- Spring Boot e Spring Data JPA
- PostgreSQL
- Flyway para migrações do banco
- AWS SDK for Java (S3)
- Maven Wrapper

## Pré-requisitos

- JDK 21
- PostgreSQL acessível pela aplicação
- Credenciais e um bucket S3 na região configurada, caso vá enviar imagens

## Configuração

Por padrão, a aplicação espera um banco chamado `eventostech` em `localhost:5432`, com usuário `postgres` e senha `admin`. Crie o banco antes de iniciar:

```sql
CREATE DATABASE eventostech;
```

As migrações em `api/src/main/resources/db/migration` criam as tabelas de eventos, cupons e endereços automaticamente ao iniciar a aplicação.

Configure os valores conforme o seu ambiente. As propriedades podem ser substituídas por variáveis de ambiente do Spring:

| Variável | Finalidade | Valor padrão |
| --- | --- | --- |
| `SPRING_DATASOURCE_URL` | URL JDBC do PostgreSQL | `jdbc:postgresql://localhost:5432/eventostech` |
| `SPRING_DATASOURCE_USERNAME` | Usuário do banco | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | Senha do banco | `admin` |
| `AWS_REGION` | Região AWS | `us-east-1` |
| `AWS_BUCKET_NAME` | Bucket para imagens | `eventostech-imagens` |
| `AWS_ACCESS_KEY` | Chave de acesso AWS (opcional se usar a cadeia padrão de credenciais AWS) | — |
| `AWS_SECRET_KEY` | Chave secreta AWS (opcional se usar a cadeia padrão de credenciais AWS) | — |
| `ADMIN_KEY` | Chave exigida para excluir eventos | — |

Não use credenciais reais no controle de versão. Em ambientes AWS, prefira a cadeia padrão de credenciais (por exemplo, perfil local ou role da aplicação).

## Estrutura do projeto

```text
api/
├── src/main/java/com/eventostech/api/
│   ├── config/       # Configuração AWS
│   ├── domain/       # Entidades e dados de entrada
│   ├── repositories/ # Acesso a dados
│   └── service/      # Regras de negócio
└── src/main/resources/
    ├── db/migration/ # Migrações Flyway
    └── application.properties
```
