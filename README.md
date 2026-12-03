# HelpDesk – desafio de hospedagem
Requisitos: Node.js 22 ou superior e npm.
Na raiz, execute `npm install` e `npm start`. Abra http://localhost:3000.
O servidor utiliza PORT (padrão 3000) e DATA_FILE (padrão data/chamados.json).
A rota /api/health permite verificar a disponibilidade do servidor.
O armazenamento JSON permanece entre reinícios apenas quando o disco é persistente. Em hospedagens com disco efêmero, os dados podem desaparecer em reinícios ou novos deploys. Use somente dados fictícios: esta aplicação didática não possui autenticação e permite alterações públicas. Não é adequada para produção real.
