# Ponto Controle

Projeto do PI (Projeto Integrador). É um sistema de controle de ponto com um app Android para os funcionários e uma API em Spring Boot que guarda os registros num banco PostgreSQL.

A ideia é que o funcionário bata o ponto pelo celular. Na hora de registrar, o app tira uma foto e pega a localização pelo GPS, e a API só aceita o registro se a pessoa estiver perto do local de trabalho.

## Funcionalidades

- Login com e-mail e senha (token JWT)
- Dois perfis: **gerente** e **funcionário**
- O gerente cadastra os funcionários (nome, matrícula, cargo, foto de perfil e uma senha temporária)
- No primeiro acesso o funcionário é obrigado a trocar a senha temporária
- Registro de **entrada** e **saída** com foto e localização
- A API recusa o ponto se a pessoa estiver fora do raio do local de trabalho (padrão 150 m) ou se a precisão do GPS estiver ruim
- Só dá pra registrar uma entrada e uma saída por dia, e a saída só depois da entrada
- Listagem dos registros e dos funcionários com status do dia

## Tecnologias

**Backend**
- Java 21
- Spring Boot 4 (Web, Security, Data JPA, Validation, Actuator)
- PostgreSQL 17
- Flyway para as migrations
- Swagger (springdoc) para documentar a API
- Testcontainers nos testes de integração

**Android**
- Kotlin
- Jetpack Compose (Material 3)
- Retrofit + OkHttp
- CameraX para a foto
- Android 8.0 (API 26) ou superior

**Outros**
- Docker e Docker Compose para subir a API e o banco

## Estrutura do projeto

```
ponto-controle-pi/
├── backend/        API em Spring Boot
├── android/        App Android
├── compose.yaml    Sobe o banco e a API com Docker
└── .env.example    Modelo das variáveis de ambiente
```

## Como rodar

### Pré-requisitos

- Docker e Docker Compose
- Android Studio (para o app)
- JDK 21 (só se for rodar o backend fora do Docker)

### 1. Configurar o `.env`

Copie o arquivo de exemplo e troque os valores:

```bash
cp .env.example .env
```

As variáveis principais são:

| Variável | Para que serve |
|---|---|
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | Usuário e senha do banco |
| `MANAGER_EMAIL` / `MANAGER_PASSWORD` | Login do gerente, criado na primeira vez que a API sobe (senha com no mínimo 12 caracteres) |
| `JWT_SECRET_BASE64` | Chave do JWT. Dá pra gerar com `openssl rand -base64 32` |
| `WORKPLACE_LATITUDE` / `WORKPLACE_LONGITUDE` | Coordenadas do local de trabalho |
| `WORKPLACE_RADIUS_METERS` | Distância máxima para aceitar o ponto (padrão 150) |
| `WORKPLACE_MAX_ACCURACY_METERS` | Precisão mínima do GPS aceita (padrão 50) |

### 2. Subir a API e o banco

```bash
docker compose up -d --build
```

A API fica em `http://localhost:8080`. Para ver se está tudo certo:

- Health check: http://localhost:8080/actuator/health
- Swagger: http://localhost:8080/swagger-ui.html

Para parar:

```bash
docker compose down
```

### 3. Rodar o app Android

1. Abra a pasta `android/` no Android Studio
2. Espere o Gradle sincronizar
3. Rode no emulador (variante debug)

Na versão debug o app aponta para `http://10.0.2.2:8080/`, que é o endereço do computador visto de dentro do emulador. Se for testar num celular de verdade, precisa mudar o `API_BASE_URL` no `android/app/build.gradle.kts` e liberar o IP no `network_security_config.xml`.

Como o ponto depende do GPS, no emulador dá pra definir a localização em *Extended controls > Location* usando as mesmas coordenadas que estão no `.env`.

## Rotas da API

Todas começam com `/api/v1`.

| Método | Rota | Quem pode usar |
|---|---|---|
| POST | `/auth/login` | Todos |
| POST | `/auth/change-password` | Usuário com senha temporária |
| GET | `/me` | Usuário logado |
| POST | `/employees` | Gerente |
| GET | `/employees` | Gerente |
| GET | `/employees/{id}/photo` | Usuário logado |
| POST | `/attendance` | Funcionário |
| GET | `/attendance` | Usuário logado |
| GET | `/attendance/{id}/photo` | Usuário logado |

Os detalhes de cada rota (campos, respostas e erros) estão no Swagger.

## Testes

Backend (precisa do Docker rodando por causa do Testcontainers):

```bash
cd backend
./mvnw test
```

Android:

```bash
cd android
./gradlew test
```

No Windows use `mvnw.cmd` e `gradlew.bat`.
