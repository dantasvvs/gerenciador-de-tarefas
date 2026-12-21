# Gerenciador de Tarefas

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

Aplicação full stack de lista de tarefas: cada usuário cria uma conta, faz login e
gerencia apenas as próprias tarefas. API REST em Node.js com Express e Prisma, e
interface em React com Vite.

## O que faz

- Cadastro de usuário com senha criptografada (bcrypt).
- Login que devolve um token JWT válido por 1 dia.
- Rotas protegidas no back-end (middleware JWT) e no front-end (`ProtectedRoute`).
- Criar, listar, editar, excluir e marcar tarefas como concluídas ou pendentes.
- Cada tarefa pertence a um usuário; um usuário não acessa tarefas de outro.
- Tarefas listadas da mais recente para a mais antiga.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Back-end | Node.js, Express, Prisma ORM, SQLite, JSON Web Token, bcryptjs, CORS, dotenv |
| Front-end | React 18, React Router, Vite, CSS |

## API

Base: `http://localhost:3001`

| Método | Rota | Autenticação | Descrição |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Não | Cria usuário (`name`, `email`, `password`) e retorna o token |
| `POST` | `/auth/login` | Não | Faz login (`email`, `password`) e retorna o token |
| `GET` | `/auth/me` | Sim | Dados do usuário logado |
| `GET` | `/tasks` | Sim | Lista as tarefas do usuário |
| `POST` | `/tasks` | Sim | Cria tarefa (`title` obrigatório, `description` opcional) |
| `PUT` | `/tasks/:id` | Sim | Atualiza `title`, `description` ou `done` |
| `DELETE` | `/tasks/:id` | Sim | Exclui a tarefa |

Rotas autenticadas esperam o cabeçalho `Authorization: Bearer <token>`.

## Como rodar

O código fica na pasta `New project/`. Requer Node.js 18 ou superior.

### 1. Back-end

```bash
cd "New project/backend"
npm install
```

Crie o arquivo `New project/backend/.env`:

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="troque-por-um-segredo"
PORT=3001
```

Gere o cliente do Prisma, crie o banco e inicie a API:

```bash
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```

A API sobe em `http://localhost:3001`.

### 2. Front-end

Em outro terminal:

```bash
cd "New project/frontend"
npm install
npm run dev
```

Abra `http://localhost:5173`. Por padrão o front-end chama a API em
`http://localhost:3001`; para mudar, defina `VITE_API_URL` em `New project/frontend/.env`.

### Scripts na pasta `New project/`

| Script | O que faz |
| --- | --- |
| `npm run dev:backend` | Inicia a API com nodemon |
| `npm run dev:frontend` | Inicia o Vite |
| `npm run build:frontend` | Gera o build de produção do front-end |

## Estrutura

```text
New project/
├── backend/
│   ├── prisma/schema.prisma     # modelos User e Task
│   └── src/
│       ├── controllers/         # regras de autenticação e tarefas
│       ├── middleware/          # validação do JWT e tratamento de erros
│       ├── routes/              # /auth e /tasks
│       ├── utils/generateToken.js
│       ├── app.js
│       └── server.js
└── frontend/
    └── src/
        ├── components/          # Navbar, ProtectedRoute
        ├── context/AuthContext.jsx
        ├── pages/               # Login, Cadastro, Painel de tarefas
        └── services/api.js      # chamadas à API com o token
```
