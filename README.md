# revisao-docker

Aplicação Node.js com Express, preparada para rodar localmente ou via Docker.

## Visão geral

O servidor expõe uma rota HTTP simples na porta `3001`:

- `GET /` retorna `Hello world!`

## Requisitos

- Node.js 18 ou superior
- npm
- Docker e Docker Compose, se quiser rodar com containers

## Instalação local

1. Instale as dependências:

```bash
npm install
```

2. Inicie a aplicação:

```bash
node index.js
```

3. Acesse:

```text
http://localhost:3001
```

## Execução com Docker

1. Construa a imagem:

```bash
docker build -t revisao-docker .
```

2. Execute o container:

```bash
docker run -p 3001:3001 revisao-docker
```

## Execução com Docker Compose

O arquivo `docker-compose.yml` sobe a aplicação e também um banco PostgreSQL.

```bash
cp .env.example .env   # defina a senha do banco
docker compose up --build
```

Depois, a aplicação fica disponível em:

```text
http://localhost:3001
```

## Estrutura do projeto

- `index.js`: aplicação Express
- `package.json`: dependências do projeto
- `Dockerfile`: imagem da aplicação
- `docker-compose.yml`: ambiente com aplicação e banco PostgreSQL

## Observação

O `docker-compose.yml` já define `DATABASE_URL` e um serviço PostgreSQL, mas a aplicação atual ainda não faz uso do banco no código.
