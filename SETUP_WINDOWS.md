# Ambiente Windows: Node.js + npm + PostgreSQL

Este guia prepara a máquina para rodar o sistema **Patrimônio Imobilizado SETTE FIBRA** com banco PostgreSQL e API Node.js.

## 1. Instalar Node.js com npm

Baixe o instalador LTS oficial:

https://nodejs.org/en/download

Escolha:

- Windows Installer
- 64-bit
- LTS

Depois de instalar, feche e abra o PowerShell novamente e teste:

```powershell
node -v
npm -v
```

## 2. Instalar PostgreSQL

Baixe pelo site oficial:

https://www.postgresql.org/download/windows/

Use o instalador Windows indicado na página.

Durante a instalação:

- Defina a senha do usuário `postgres`.
- Mantenha a porta padrão `5432`.
- Instale também o pgAdmin, se quiser interface visual.

Depois de instalar, feche e abra o PowerShell novamente e teste:

```powershell
psql --version
```

Se `psql` não for encontrado, adicione ao PATH o diretório parecido com:

```text
C:\Program Files\PostgreSQL\16\bin
```

ou

```text
C:\Program Files\PostgreSQL\17\bin
```

## 3. Verificar ambiente

Na pasta do projeto, rode:

```powershell
.\scripts\check-env.ps1
```

## 4. Configurar banco

Copie o arquivo de exemplo:

```powershell
Copy-Item backend\.env.example backend\.env
```

Edite `backend\.env` e confira a senha do PostgreSQL:

```text
DATABASE_URL=postgres://postgres:SUA_SENHA@localhost:5432/inventario_patrimonial
```

## 5. Criar banco e tabelas

Rode:

```powershell
.\scripts\setup-postgres.ps1
```

## 6. Instalar dependências

Rode na raiz do projeto:

```powershell
npm install
```

## 7. Rodar o sistema

Terminal 1:

```powershell
.\scripts\run-api.ps1
```

Terminal 2:

```powershell
.\scripts\run-frontend.ps1
```

Endereços:

- Frontend React: http://localhost:5173
- API Node.js: http://localhost:3333

## Observação

O arquivo `index.html` da raiz é o protótipo estático. A versão com banco de dados é a aplicação nas pastas:

- `backend`
- `frontend`
- `database`
