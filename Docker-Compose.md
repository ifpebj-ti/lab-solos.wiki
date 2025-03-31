Aqui está uma documentação completa em formato **README.md** que você pode incluir no seu repositório. Basta copiar este conteúdo para um arquivo `README.md` na raiz do projeto:

---

# 🐳 Projeto Docker Compose - Guia de Implementação

## 📋 Pré-requisitos
- Docker Engine 
- Docker Compose 
- Git (opcional)
- 4GB RAM disponível (recomendado)

## 🚀 Primeiros Passos

### 1. Clone o repositório (se aplicável)
```bash
git clone https://github.com/ifpebj-ti/lab-solos
cd lab-solos
```
### 2. Configure o ambiente
Crie um arquivo `.env` 

Edite o `.env` com seus valores (use um editor de texto):
```bash
nano .env  # ou vim, code, etc.
```

### 3. Construa e inicie os containers
```bash
docker compose up -d --build
```

## 🔍 Verificação dos Serviços

Verifique se todos os containers estão rodando:
```bash
docker compose ps
```

Saída esperada:
```
NAME                SERVICE             STATUS              PORTS
frontend            frontend            running             0.0.0.0:80->80/tcp
backend             backend             running             5289/tcp
database            db                  running             5432/tcp
```

## 🌐 Acessando a Aplicação

- **Frontend**: http://localhost:80
- **Backend API**: http://localhost:5289 (se exposto)
- **PGAdmin** (opcional): http://localhost:5050 (se configurado)

## 🛠 Comandos Úteis

| Comando | Descrição |
|---------|-----------|
| `docker compose logs -f` | Mostra logs em tempo real |
| `docker compose stop` | Para os serviços |
| `docker compose down` | Remove containers e redes |
| `docker compose down -v` | Remove containers, redes e volumes |
| `docker compose exec backend bash` | Acessa o container do backend |

## ⚠ Solução de Problemas

### Problema: Portas conflitantes
**Solução**: Altere as portas no `.env`:
```env
FRONTEND_PORT=8080
DB_PORT=5433
```

### Problema: Erros de permissão
**Solução**: Execute com sudo ou configure seu usuário no grupo docker:
```bash
sudo usermod -aG docker $USER
newgrp docker
```

## 🔒 Segurança (Para Produção)

1. **NUNCA** use senhas padrão
2. Gere novas credenciais:
   ```bash
   openssl rand -base64 32 | head -c 32  # Para senhas do DB
   ```
3. Restrinja acesso ao banco:
   ```yaml
   # No compose.yml
   db:
     ports:
       - "127.0.0.1:${DB_PORT}:5432"
   ```

## ♻️ Atualização
Para atualizar quando houver mudanças:
```bash
docker compose down
git pull origin main  # Se aplicável
docker compose up -d --build
```

## 📊 Monitoramento (Opcional)
Adicione ao `docker-compose.yml`:
```yaml
services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
```
