# Backend — API REST Gerenciador de Comidas

API REST desenvolvida em **Node.js**, **Express** e **Mongoose (MongoDB)** para o gerenciamento de comidas e usuários, servindo como backend para o aplicativo mobile em React Native (Expo).

## Links do Projeto
- **API em produção (Render):** `https://backend-fullstack-9rfx.onrender.com/comidas`
- **Repositório do Frontend Mobile:** `https://github.com/ibsongomes/<NOME-DO-SEU-REPOSITORIO-FRONTEND>`

## Tecnologias Utilizadas
- Node.js
- Express
- MongoDB & Mongoose
- CORS
- Dotenv

## Estrutura do Projeto
```text
├── src/
│   ├── controllers/
│   │   ├── foodController.js   # Regras de negócio e CRUD de comidas
│   │   └── userController.js   # Regras de negócio e CRUD de usuários
│   ├── models/
│   │   ├── Food.js             # Schema do MongoDB para Comidas (nome, descricao, preco)
│   │   └── User.js             # Schema do MongoDB para Usuários
│   ├── routes/
│   │   ├── foodRoutes.js       # Rotas da entidade Comidas
│   │   └── userRoutes.js       # Rotas da entidade Usuários
│   └── server.js               # Configuração do servidor Express e conexão com o banco
├── package.json
└── README.md
