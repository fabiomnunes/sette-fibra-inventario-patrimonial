# Sistema de Inventário Patrimonial

Primeira versão real do sistema sob medida, separada do protótipo `index.html`.

## Arquitetura

- `frontend/`: React + Vite, dashboard e telas operacionais.
- `backend/`: Node.js + Express, API REST.
- `database/`: schema PostgreSQL e dados iniciais.

## Recursos incluídos

- Cadastro de bens com número patrimonial.
- Código de barras / QR Code para leitura por coletor.
- Setor, localização, responsável, categoria e estado.
- Depreciação linear por data de aquisição, vida útil e valor residual.
- Histórico de movimentação.
- Inventário via leitura/digitação de número patrimonial ou QR Code.
- Termo de responsabilidade em HTML pronto para impressão/PDF.
- Dashboard patrimonial.

## Como rodar com PostgreSQL + Node.js

No Windows, siga primeiro o guia:

[SETUP_WINDOWS.md](SETUP_WINDOWS.md)

Para publicar na nuvem, siga:

[CLOUD_DEPLOY.md](CLOUD_DEPLOY.md)

1. Crie um banco PostgreSQL ou suba com Docker:

```bash
docker compose up -d
```

2. Copie `backend/.env.example` para `backend/.env` e ajuste `DATABASE_URL`.
3. Instale dependências em uma máquina com Node.js e npm:

```bash
npm install
```

4. Crie as tabelas e dados iniciais:

```bash
npm run db:schema
npm run db:seed
```

5. Rode a API e o frontend em terminais separados:

```bash
npm run dev:api
npm run dev
```

Frontend: `http://localhost:5173`

API: `http://localhost:3333`

## Campos gravados no banco

A tabela `assets` grava os dados principais do imobilizado:

- número patrimonial;
- código de barras / QR Code (`barcode_value`);
- nome do bem;
- categoria;
- estado;
- setor;
- localização;
- responsável;
- número de série;
- data e valor de aquisição;
- vida útil;
- valor residual;
- foto por URL ou base64;
- data do último inventário.

As movimentações ficam em `asset_movements`.

As conferências de inventário ficam em `inventory_events`.

## Observação sobre o protótipo atual

O arquivo `index.html` da raiz é o protótipo estático que roda em `http://localhost:4173` e salva dados no navegador.

A versão com banco de dados é a aplicação em:

- `backend/`
- `frontend/`
- `database/`

Observacao atual: no PowerShell deste Windows, prefira `npm.cmd` quando `npm` for bloqueado por politica de execucao.

Observação: neste ambiente do Codex o comando `npm` não está disponível no PATH, então a instalação das dependências não foi executada aqui. Os arquivos do projeto, scripts e schema estão prontos para rodar em uma instalação Node.js completa.
