# 📌 Executando o Sistema Localmente com Docker Compose

## ✅ **Pré-requisitos**
Antes de iniciar, você precisa ter instalado:
- [[Docker](https://docs.docker.com/get-docker/)](https://docs.docker.com/get-docker/)
- [[Docker Compose](https://docs.docker.com/compose/install/)](https://docs.docker.com/compose/install/)

⚠️ **Certifique-se de que o Docker está rodando** antes de continuar.  
Para verificar, rode:
```sh
docker --version
docker-compose --version
```

---

## 🚀 **1. Clonar o repositório**
Se ainda não tem o código localmente, faça o clone:
```sh
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

---

## 🛠️ **2. Criar ou Atualizar as Imagens do Backend e Frontend**
O sistema depende das imagens do **backend**, **frontend** e do **banco de dados (PostgreSQL)**.

Se for necessário recriar as imagens locais:
```sh
docker-compose build
```

---

## 🔄 **3. Subir os containers**
Para rodar o sistema, use:
```sh
docker-compose up --build -d
```
**Explicação**:
- `--build`: Garante que a última versão do código será usada.
- `-d`: Roda os containers em **modo background**.

---

## ✅ **4. Verificar se os containers estão rodando**
```sh
docker ps
```
Se tudo estiver correto, você verá os serviços rodando, como:
```sh
CONTAINER ID   IMAGE                          STATUS         PORTS                    NAMES
abc1234        jrrs1/backend-labon:latest     Up X minutes   0.0.0.0:5000->5000/tcp   backend
xyz5678        jrrs1/frontend-labon:latest    Up X minutes   0.0.0.0:80->80/tcp       frontend
987def         postgres:15                     Up X minutes   0.0.0.0:5432->5432/tcp   database
```

---

## 🏁 **5. Acessando a aplicação**
- **Frontend:** Abra no navegador:
  ```
  http://localhost
  ```
- **Backend:** Para testar via `curl`:
  ```sh
  curl http://localhost:5000
  ```
  Se der erro, veja os logs:
  ```sh
  docker logs backend
  ```

---

## 🛑 **6. Parar e Remover os Containers**
Se quiser parar a aplicação:
```sh
docker-compose down
```
Isso irá:
✔️ Parar os containers  
✔️ Remover os serviços ativos  
✔️ Manter os volumes persistentes (como o banco de dados)

Se quiser remover **tudo**, incluindo os volumes do banco de dados:
```sh
docker-compose down -v
```

---

## 🔄 **7. Atualizar e Rodar Novamente**
Caso faça alterações no código e precise atualizar os containers:
```sh
git pull
docker-compose up --build -d
```

---

## 📌 **Possíveis Erros e Soluções**
❌ **Porta já está em uso**  
```sh
Error response from daemon: Bind for 0.0.0.0:80 failed: port is already allocated
```
**Solução**: Verifique os processos na porta:
```sh
sudo ss -tulnp | grep :80
```
E pare o processo em execução antes de rodar o `docker-compose`.

---

## 🔥 **Conclusão**
Agora você tem um passo a passo claro de **como rodar o sistema localmente usando Docker Compose**. Basta seguir as instruções e garantir que a aplicação esteja funcionando corretamente. 🚀