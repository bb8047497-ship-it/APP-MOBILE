# APP MOBILE — Painel Free Fire

Site mobile-first para Android, com tema neon azul/roxo e acesso dos jogadores por KEY.

## Recursos
- Login de jogador por KEY.
- Acesso do dono com senha separada.
- Criar KEY com validade de 1, 7, 15, 30, 90 ou 365 dias.
- Bloquear, desbloquear e excluir KEY.
- Registro simples de atividades.
- Gerador de sensibilidade de referência e ferramentas informativas de treino/otimização.

As ferramentas não alteram o Free Fire, não automatizam mira, não manipulam inimigos e não prometem aumentar FPS/Hz além do que o aparelho suporta.

## Publicação
- Serviço: Node.js 18 ou superior.
- Build command: `npm install`
- Start command: `npm start`
- Variáveis obrigatórias no painel do provedor: `OWNER_PASSWORD` (mínimo 12 caracteres), `TOKEN_SECRET` (mínimo 32 caracteres), `NODE_ENV=production`.
- Não envie o arquivo `.env` ao GitHub. Use `.env.example` apenas como modelo.

## Banco de dados
O projeto usa SQLite em `data/panel.sqlite`. Em hospedagens com disco temporário, as KEYs e os logs podem ser perdidos quando o serviço reiniciar ou for implantado novamente. Para uso permanente, configure um disco persistente no provedor ou migre o banco para PostgreSQL antes de abrir o acesso ao público.

## Teste local
Copie `.env.example` para `.env`, preencha os valores, e execute:

```bash
npm install
npm start
```

Abra `http://localhost:3000`.
