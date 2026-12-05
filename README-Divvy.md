# Divvy

Plataforma full-stack para dividir gastos em viagens e rolês em grupo, com simplificação de dívidas e fechamento via Pix.

> Status: em desenvolvimento. O frontend já tem as telas principais funcionando com dados de exemplo, e o backend está em construção.

## O problema

Dividir gastos em grupo sempre vira confusão: quem pagou o quê, quem deve para quem, e como acertar no final sem fazer várias transferências.

O Divvy organiza isso em um “rolê”: você cria o grupo, lança as despesas e vê quem precisa pagar para quem, com o menor número de acertos possível.

## Como funciona

- **Rolês:** crie um rolê (ex.: feriado na praia, churrasco, aniversário) com participantes e despesas.
- **Participantes:** acompanhe o status de cada pessoa — conta ativa, convidado ou link enviado.
- **Detalhes do rolê:** veja o total, as despesas por categoria e a simplificação: ex. “João paga R$ 215,00 para Maria”.
- **Fechamento via Pix:** objetivo do projeto é fechar cada acerto com Pix. Hoje a simplificação já é exibida na tela de detalhes; a integração de pagamento ainda está no roadmap.
- **Login e cadastro:** telas de login, cadastro e perfil.

## Stack

**Frontend**
- React 19 + TypeScript + Vite
- React Router 7
- Tailwind CSS 4
- Framer Motion (animações de transição e revelação)

**Backend**
- Node.js + TypeScript
- Express 5
- MongoDB com Mongoose
- Zod (validação) e bcryptjs (hash de senha)

## Estrutura

```
Divvy/
├── frontend/          # React + Vite
│   └── src/
│       ├── pages/     # Home, Role, DetalhesRole, Perfil, login, cadastro
│       ├── components/# Navbar, ParticipantsManager, StepCard...
│       ├── data/      # roles.ts — dados de exemplo usados hoje
│       └── types/
└── backend/           # Express + MongoDB
    └── src/
        ├── config/    # env, database
        ├── modules/users/ # cadastro de usuário (em construção)
        └── shared/    # erros e middlewares
```

## Como rodar

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Abra `http://localhost:5173`.

### Backend

```bash
cd backend
npm install
```

Crie um arquivo `.env` em `backend/` com:

```
PORT=3000
NODE_ENV=development
DATABASE_URL=mongodb://localhost:27017/divvy
JWT_SECRET=sua-chave-secreta
```

```bash
npm run dev
```

A rota `GET /health` responde `{ "status": "ok" }` quando a API está no ar.

> Atenção: o módulo de usuários ainda usa uma busca em memória e a rota está comentada em `src/app.ts`. O backend ainda não persiste usuários nem rolês — essa é a próxima etapa.

## Roadmap

- [x] Telas principais: Home, Rolês, Detalhes, Perfil, Login e Cadastro
- [x] Simplificação de dívidas na tela de detalhes (com dados de exemplo)
- [ ] Persistir usuários e rolês no MongoDB
- [ ] Ligar o frontend ao backend (substituir os dados de exemplo)
- [ ] Cálculo automático da simplificação no backend
- [ ] Fechamento via Pix

## Autor

João Victor Muniz — estudante do 3º ano do curso técnico em ADS na ETEC, focado em front-end com React e TypeScript.
