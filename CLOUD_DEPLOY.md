# Publicar o sistema na nuvem

Este projeto esta preparado para publicar o layout atual em nuvem com um unico endereco:

- Site do inventario: servido pelo Node.js.
- API: rotas `/api/...` no mesmo dominio.
- Banco de dados: PostgreSQL gerenciado na nuvem.

## Arquivos usados

- `index.html`: layout antigo atual, com menu lateral e dashboard.
- `backend/`: API Node.js + Express e servidor do site.
- `database/schema.sql`: tabelas do PostgreSQL.
- `database/seed.sql`: dados iniciais.
- `render.yaml`: modelo de publicacao.

## Opcao recomendada: Render

O `render.yaml` cria:

- servico web `sette-fibra-inventario`;
- banco PostgreSQL `sette-fibra-inventario-db`;
- variavel `DATABASE_URL` ligada automaticamente ao banco.

## Antes de publicar

Nao envie dados sensiveis para o repositorio:

- `backend/.env`
- `node_modules/`
- arquivos `.log`

Esses itens ja estao protegidos pelo `.gitignore`.

## Publicacao sem Git instalado

Se o Git nao funcionar no Windows, use o pacote `.zip` em:

```text
cloud-package/inventario-patrimonial-sette-fibra.zip
```

Extraia o zip e envie os arquivos manualmente para um repositorio privado no GitHub.

## Publicacao com Git

Na pasta do projeto:

```powershell
git init
git add .
git commit -m "Sistema de inventario patrimonial SETTE FIBRA"
git remote add origin URL_DO_REPOSITORIO
git branch -M main
git push -u origin main
```

## Passos na Render

1. Criar um novo Blueprint.
2. Selecionar o repositorio do GitHub.
3. Confirmar a leitura do arquivo `render.yaml`.
4. Aguardar a criacao do servico e do banco PostgreSQL.
5. Abrir a URL do servico `sette-fibra-inventario`.

## Criar tabelas no banco da nuvem

Depois que o banco existir, pegue a `DATABASE_URL` da Render e rode:

```powershell
$env:DATABASE_URL="postgres://USUARIO:SENHA@HOST:PORTA/BANCO"
psql "$env:DATABASE_URL" -f database/schema.sql
psql "$env:DATABASE_URL" -f database/seed.sql
```

## Variaveis de ambiente

Servico web:

```text
DATABASE_URL=postgres://...
NODE_ENV=production
```

## Teste esperado

Ao abrir a URL da nuvem:

- a tela principal abre no layout antigo;
- `/api/health` retorna `database: true`;
- cadastros, edicoes, exclusoes, movimentacoes e inventario gravam no PostgreSQL da nuvem.
