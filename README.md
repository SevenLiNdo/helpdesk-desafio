# NexoTI — Central de Chamados

Aplicação didática para gerenciamento de chamados técnicos, desenvolvida com Node.js, Express, HTML, CSS e JavaScript.

## Requisitos
- Node.js 22 ou superior
- npm

## Executar localmente
```bash
npm install
npm start
```
Acesse http://localhost:3000. A rota `/api/health` retorna o estado do servidor.

## Configuração
- `PORT`: porta HTTP (padrão 3000).
- `DATA_FILE`: caminho do arquivo JSON de armazenamento (padrão `data/chamados.json`).

## Persistência e hospedagem
Os chamados são gravados em arquivo JSON. Os dados só sobrevivem a reinícios e novos deploys quando `DATA_FILE` aponta para um volume/disco persistente montado na hospedagem. Em sistemas de arquivos efêmeros, os dados podem ser perdidos. Antes de usar em ambiente real, configure armazenamento persistente, autenticação e controles de acesso. Esta versão é um projeto educacional e não possui autenticação.
