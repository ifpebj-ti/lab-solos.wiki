# 🐳 Guia de Execução e Configuração com Docker e Docker Compose

## 📋 Pré-requisitos
- Docker Engine (versão 20.10.0+)
- Docker Compose (versão 2.0.0+)
- 4GB RAM disponível (recomendado)
- Conexão com a internet para baixar imagens

## ⚙ Configuração do Ambiente

### 1. Arquivo .env (Obrigatório)
Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```env
# Configurações do Banco de Dados PostgreSQL
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=labsolos
DB_PORT=5432

# Configurações da Aplicação
ASPNETCORE_ENVIRONMENT=Production
FRONTEND_PORT=80
BACKEND_PORT=5000

# Configurações de E-mail
EMAIL_SMTP_HOST=smtp.gmail.com
EMAIL_SMTP_PORT=587
EMAIL_USUARIO=seu-email@gmail.com
EMAIL_SENHA=sua-senha-de-aplicativo
EMAIL_DE=seu-email@gmail.com

# Configurações de JWT
JWT_KEY=sua-chave-jwt-aqui #HS256
JWT_ISSUER=labsolos-api
JWT_AUDIENCE=labsolos-frontend
JWT_EXPIRES_IN_MINUTES=60

# Hosts Permitidos
ALLOWED_HOSTS=*

# URL da API para o Frontend
VITE_API_URL=http://localhost:{BACKEND_PORT}/api/ #Mudar para a porta escolhida anteriormente

```

### 2. Acesso de administrador

No ambiente de produção ([LabOn](https://labon.nmvr.me)), a conta de administrador configurada é:

- **E-mail**: `admin@nmvr.me`
- **Senha**: solicite ao responsável pelo ambiente por um canal privado. Senhas de produção não devem ser publicadas nesta wiki.

Conta conferida na configuração de produção em 16/09/2026. A conta anteriormente documentada foi substituída nesta orientação.

Para instalações próprias, configure `SEED_ADMIN_EMAIL` e `SEED_ADMIN_PASSWORD` no ambiente do backend antes do primeiro provisionamento. Não presuma que as credenciais de produção se aplicam à instalação local.

## 🚀 Primeiros Passos

### 1. Clone o repositório
```bash
git clone https://github.com/ifpebj-ti/lab-solos
cd lab-solos
```

### 2. Inicie os containers
```bash
docker compose up -d
```

### 3. Verifique os serviços
```bash
docker compose ps
```

Saída esperada:
```
NAME                SERVICE             STATUS              PORTS
frontend            frontend            running             0.0.0.0:80->80/tcp
backend             backend             running             0.0.0.0:5000->5000/tcp
database            db                  running             0.0.0.0:5432->5432/tcp
```

## 🌐 Acessando a Aplicação

- **Frontend**: http://localhost:80
- **Backend API**: http://localhost:5000/swagger (documentação da API)
- **Banco de Dados**: postgresql://labsolos_user:labsolos_senha!@123@localhost:5432/labsolos

## 🔧 Gerenciamento do Sistema

### Comandos Úteis

| Comando | Descrição |
|---------|-----------|
| `docker compose logs -f service` | Monitora logs em tempo real |
| `docker compose stop` | Para os serviços mantendo os containers |
| `docker compose down` | Remove containers e redes |
| `docker compose down -v` | Remove tudo incluindo volumes |
| `docker compose exec backend bash` | Acessa o container do backend |

### Reset do Banco de Dados
Para limpar completamente os dados:
```bash
docker compose down -v
docker volume prune -f
docker compose up -d
```

## ⚠ Solução de Problemas Comuns

### 1. Portas em uso
**Solução**: Altere as portas no `.env`:
```env
FRONTEND_PORT=8080
BACKEND_PORT=5001
DB_PORT=5433
```

### 2. Erros de conexão com o banco
Verifique se:
- As credenciais no `.env` estão corretas
- O container do banco está saudável:
  ```bash
  docker compose logs db
  ```

### 3. Problemas de build
Se precisar reconstruir as imagens:
```bash
docker compose up -d --build
```

## 🔄 Atualização do Sistema

Para atualizar para a versão mais recente:
```bash
docker compose down
git pull origin main
docker compose up -d
```

## 📊 Estrutura do Projeto

```
lab-solos/
├── backend/           # Código fonte do backend
├── frontend/          # Código fonte do frontend
├── docker-compose.yml # Configuração dos containers
├── .env               # Configurações de ambiente (não versionado)
└── README.md          # Esta documentação
```
