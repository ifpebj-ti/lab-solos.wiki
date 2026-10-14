# Guia de Execução e Configuração com Docker e Docker Compose

Atualizado em: 2026-10-13
Responsavel: equipe LabOn
Commit da aplicacao: 790ee6bd8a1a32ff7e5519d591b73931f537657b

> Revisão: 2026-09-22 · Responsável: equipe LabOn · Referência da aplicação: [`790ee6bd8a1a32ff7e5519d591b73931f537657b`](https://github.com/ifpebj-ti/lab-solos/tree/790ee6bd8a1a32ff7e5519d591b73931f537657b)

Este guia descreve a execução reproduzível do LabOn em desenvolvimento e a operação da implantação de produção. Os valores nos blocos `.env` são sintéticos, destinam-se somente à validação estrutural ou a um ambiente de teste descartável e não podem ser reutilizados em produção.

Complemento operacional de 2026-10-13: os exemplos Compose incorporam a proteção de autenticação da [PR #441](https://github.com/ifpebj-ti/lab-solos/pull/441), revisada no candidato `e4418aa22519df3b1dcd8fa5006144a032bbf4bb`. A referência editorial acima identifica a entrega documental de base; o complemento não comprova publicação nem aceite do candidato. Antes de iniciar os serviços, siga o [runbook de chaves, migração e validação](https://github.com/ifpebj-ti/lab-solos/blob/e4418aa22519df3b1dcd8fa5006144a032bbf4bb/.codex/docs/specs/protecao-acesso-autenticacao/operacao.md).

## Escolha do ambiente

| Ambiente | Arquivo Compose obrigatório | Acesso público | Imagens | Persistência |
| --- | --- | --- | --- | --- |
| Desenvolvimento | `docker-compose-dev.yml` | Frontend, API e PostgreSQL publicam portas locais | Frontend e backend são construídos localmente; PostgreSQL usa `postgres:15` | Volume nomeado `pg_data` |
| Produção | `docker-compose-prod.yml` | Somente Caddy publica 80/443; frontend, API e PostgreSQL ficam internos | Caddy `2.10-alpine`, PostgreSQL `15` e imagens versionadas do GHCR | `pg_data`, `caddy_data` e `caddy_config` |

Não existe um `docker-compose.yml` canônico nesta referência. Todo comando deve informar explicitamente o arquivo correspondente. Na produção, não faça `git pull` para trocar a aplicação: a atualização é feita por uma release de imagem conforme o [procedimento OCI](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/README.md).

## Pré-requisitos e segurança operacional

- Docker Engine com servidor Linux ativo e Docker Compose v2; confirme com `docker info` e `docker compose version`.
- Bash POSIX para os comandos de operação, backup e restauração abaixo. Os comandos `docker compose config`, `ps` e `logs` também podem ser executados no PowerShell, adaptando a sintaxe de variáveis.
- No Git Bash do Windows, preserve os caminhos internos do contêiner (`/tmp/...`) acrescentando `MSYS_NO_PATHCONV=1` somente às chamadas `docker compose exec`/`docker exec` que os recebem; deixe a conversão normal no destino local de `docker compose cp`. Em Bash Linux/WSL, execute os comandos sem esse ajuste.
- Git e acesso ao repositório para desenvolvimento; acesso ao GHCR para imagens privadas, se o responsável pelo ambiente assim configurar.
- DNS apontando para a VM e portas 80/443 liberadas para produção com Caddy. Um domínio `.invalid` dos exemplos não habilita TLS nem serve como instalação real.
- Nunca cole arquivos `.env`, tokens, senhas ou logs completos em issues, commits ou evidências. Os segredos reais devem ser fornecidos somente no ambiente do operador.

## Variáveis de configuração

As variáveis são interpoladas pelos Compose e encaminhadas ao backend com os nomes de configuração equivalentes. `SEGREDO` significa que o valor deve ser tratado como segredo fora do teste; `NÃO` indica configuração não sensível.

| Variável | Finalidade | Ambiente | Regra de preenchimento | Segredo |
| --- | --- | --- | --- | --- |
| `DB_NAME` | Nome do banco PostgreSQL | Ambos | Banco existente ou novo do ambiente | NÃO |
| `DB_USER` | Usuário do PostgreSQL | Ambos | Usuário dedicado ao LabOn | SIM |
| `DB_PASSWORD` | Senha do PostgreSQL | Ambos | Gerar e armazenar fora do Git | SIM |
| `DB_PORT` | Porta local do PostgreSQL | Desenvolvimento | Porta livre; não é publicada na produção | NÃO |
| `ASPNETCORE_ENVIRONMENT` | Ambiente do ASP.NET Core | Ambos | `Development` ou `Production` | NÃO |
| `ALLOWED_HOSTS` | Hosts aceitos pelo backend | Ambos | Hostnames do ambiente, sem usar `*` em produção | NÃO |
| `FRONTEND_PORT` | Porta local do frontend | Desenvolvimento | Porta livre, mapeada para 80 no contêiner | NÃO |
| `BACKEND_PORT` | Porta local da API | Desenvolvimento | Porta livre, mapeada para 8080 no contêiner | NÃO |
| `VITE_API_URL` | URL base usada pelo frontend | Ambos | Desenvolvimento aponta para a API local; produção aponta para `/api/` no domínio | NÃO |
| `EMAIL_SMTP_HOST` | Host do SMTP | Ambos | Provedor ou servidor de teste controlado | NÃO |
| `EMAIL_SMTP_PORT` | Porta do SMTP | Ambos | Porta compatível com o provedor, por exemplo 2525/587 | NÃO |
| `EMAIL_USUARIO` | Usuário SMTP | Ambos | Conta do ambiente | SIM |
| `EMAIL_SENHA` | Senha SMTP | Ambos | Segredo fornecido fora do Git | SIM |
| `EMAIL_DE` | Remetente | Ambos | Endereço autorizado pelo provedor | NÃO |
| `JWT_KEY` | Chave de assinatura JWT | Ambos | Chave aleatória mantida fora do Git | SIM |
| `JWT_ISSUER` | Emissor do token | Ambos | Identificador estável do ambiente | NÃO |
| `JWT_AUDIENCE` | Público do token | Ambos | Identificador do cliente autorizado | NÃO |
| `JWT_EXPIRES_IN_MINUTES` | Validade do JWT | Ambos | Número positivo em minutos | NÃO |
| `SEED_ADMIN_EMAIL` | E-mail do administrador inicial | Ambos | Necessário somente para banco sem usuários | NÃO |
| `SEED_ADMIN_PASSWORD` | Senha temporária do administrador inicial | Ambos | Pelo menos 15 caracteres e não comum; trocar no primeiro acesso | SIM |
| `APP_DOMAIN` | Domínio usado pelo Caddy | Produção | Domínio real com DNS e TLS preparados | NÃO |
| `LABON_IMAGE_VERSION` | Tag SemVer das imagens do frontend/backend | Produção | Obrigatória; substituir o valor sintético por uma release existente | NÃO |
| `LABON_FRONTEND_IMAGE` | Repositório opcional da imagem frontend | Produção | O padrão é o GHCR oficial | NÃO |
| `LABON_BACKEND_IMAGE` | Repositório opcional da imagem backend | Produção | O padrão é o GHCR oficial | NÃO |
| `AUTHENTICATION_THROTTLE_KEY_FILE` | Caminho no host do arquivo da chave HMAC das cotas | Ambos | Arquivo provisionado fora do Git e montado somente para leitura; conteúdo é segredo | Caminho NÃO; conteúdo SIM |
| `RECOVERY_ENCRYPTION_KEYS_FILE` | Caminho no host do mapa versionado de chaves da recuperação | Ambos | Arquivo provisionado fora do Git; preservar chaves usadas por trabalhos pendentes | Caminho NÃO; conteúdo SIM |
| `PUBLIC_NETWORK_SUBNET` | Sub-rede da rede do proxy | Produção | Confirmar ausência de colisão com redes do host | NÃO |
| `PUBLIC_NETWORK_DYNAMIC_RANGE` | Faixa de alocação dinâmica da rede do proxy | Produção | Deve estar dentro da sub-rede e excluir o IP fixo do Caddy | NÃO |
| `CADDY_PROXY_IP` | IP fixo do proxy confiável | Produção | Endereço pertencente à sub-rede; mesmo valor encaminhado à configuração da API | NÃO |

### Bloco `.env` canônico de desenvolvimento

Este bloco contém valores fictícios executáveis apenas para `docker compose config` ou para um ambiente local de teste. Salve-o como `.env.dev` sem versionar:

```env
DB_NAME=labsolos_dev
DB_USER=labsolos_dev
DB_PASSWORD=SenhaSinteticaDevT005
DB_PORT=55432
ASPNETCORE_ENVIRONMENT=Development
ALLOWED_HOSTS=localhost
FRONTEND_PORT=5173
BACKEND_PORT=5080
VITE_API_URL=http://localhost:5080/api/
EMAIL_SMTP_HOST=mail.example.invalid
EMAIL_SMTP_PORT=2525
EMAIL_USUARIO=labon.docs@example.invalid
EMAIL_SENHA=SenhaSinteticaDevT005
EMAIL_DE=labon.docs@example.invalid
JWT_KEY=chave-sintetica-dev-t005-nao-reutilizar
JWT_ISSUER=labsolos-dev
JWT_AUDIENCE=labsolos-dev-web
JWT_EXPIRES_IN_MINUTES=60
SEED_ADMIN_EMAIL=admin.dev@example.invalid
SEED_ADMIN_PASSWORD=SenhaSinteticaAdminDevT005
AUTHENTICATION_THROTTLE_KEY_FILE=./secrets/dev-authentication-throttle-key
RECOVERY_ENCRYPTION_KEYS_FILE=./secrets/dev-recovery-encryption-keys.json
```

### Bloco `.env` canônico de produção

O bloco abaixo é completo para a interpolação do Compose, mas não é uma configuração de produção pronta. `0.0.0` é uma tag sintética para `config`; antes de iniciar produção, substitua-a por uma release SemVer existente e preencha os segredos no host:

```env
APP_DOMAIN=labon.example.invalid
VITE_API_URL=https://labon.example.invalid/api/
LABON_FRONTEND_IMAGE=ghcr.io/ifpebj-ti/lab-solos-frontend
LABON_BACKEND_IMAGE=ghcr.io/ifpebj-ti/lab-solos-backend
LABON_IMAGE_VERSION=0.0.0
ASPNETCORE_ENVIRONMENT=Production
DB_NAME=labsolos_prod
DB_USER=labsolos_prod
DB_PASSWORD=SenhaSinteticaProdT005
EMAIL_SMTP_HOST=mail.example.invalid
EMAIL_SMTP_PORT=2525
EMAIL_USUARIO=labon.docs@example.invalid
EMAIL_SENHA=SenhaSinteticaProdT005
EMAIL_DE=labon.docs@example.invalid
JWT_KEY=chave-sintetica-producao-t005-nao-reutilizar
JWT_ISSUER=labsolos-prod
JWT_AUDIENCE=labsolos-prod-web
JWT_EXPIRES_IN_MINUTES=60
SEED_ADMIN_EMAIL=admin.prod@example.invalid
SEED_ADMIN_PASSWORD=SenhaSinteticaAdminProdT005
ALLOWED_HOSTS=labon.example.invalid
PUBLIC_NETWORK_SUBNET=172.29.240.0/24
PUBLIC_NETWORK_DYNAMIC_RANGE=172.29.240.128/25
CADDY_PROXY_IP=172.29.240.2
AUTHENTICATION_THROTTLE_KEY_FILE=./secrets/authentication-throttle-key
RECOVERY_ENCRYPTION_KEYS_FILE=./secrets/recovery-encryption-keys.json
```

`LABON_FRONTEND_IMAGE` e `LABON_BACKEND_IMAGE` são opcionais porque os Compose têm os repositórios oficiais como padrão. A ausência de `LABON_IMAGE_VERSION` é intencionalmente um erro: o Compose deve rejeitar a configuração de produção antes de baixar imagens. `config --quiet` valida somente a interpolação e a estrutura; não comprova política de senha, DNS/TLS, existência da tag, conexão SMTP ou funcionamento do backend.

Os caminhos de chaves são exemplos sem conteúdo de segredo. Antes de executar `up`, provisione os arquivos conforme o runbook: arquivo binário com no mínimo 32 bytes aleatórios para HMAC e mapa JSON com `activeKeyId` e chaves AES de 32 bytes codificadas em Base64. Restrinja as permissões e preserve as chaves necessárias ao estado persistido. A aplicação recusa configuração ausente ou inválida; a validação estrutural do Compose não garante a validade dos arquivos. A sub-rede, a faixa dinâmica e o IP ilustrativos também precisam ser ajustados ao host. A faixa dinâmica deve excluir o IP fixo do Caddy para impedir colisão durante a inicialização. Alterar o IPAM de uma rede existente exige recriar os contêineres ligados a ela e a própria rede, preservando os volumes.

Copie também `infra/proxy/security-headers.caddy` para a implantação: o Compose monta esse snippet somente para leitura no caminho importado pelo Caddyfile.

## Validação estrutural isolada

A partir da raiz do repositório, com os arquivos `.env.dev` e `.env.prod` criados a partir dos blocos acima, valide sem iniciar contêineres:

```bash
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml config --quiet
docker compose --env-file .env.prod -p labon-prod -f docker-compose-prod.yml config --quiet
```

Para confirmar a regra de versão, copie `.env.prod` para um arquivo temporário, remova `LABON_IMAGE_VERSION` e execute o segundo comando. O resultado esperado é falha de interpolação; não substitua essa falha por uma tag padrão.

## Execução em desenvolvimento

1. Revise as portas livres e o bloco `.env.dev` e provisione os dois arquivos de chaves. Os nomes fixos `frontend`, `backend` e `database` impedem dois ambientes de desenvolvimento simultâneos com esses arquivos; não pare contêineres de outros projetos para liberar uma porta.
2. Valide e inicie o projeto:

   ```bash
   docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml config --quiet
   docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml up -d --build
   docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml ps
   ```

3. Acesse o frontend em `http://localhost:5173` e a API diretamente em `http://localhost:5080`. A API é publicada pelo mapeamento local para a porta 8080 do contêiner.
4. O PostgreSQL fica disponível localmente em `localhost:55432` e persiste no volume nomeado `pg_data`. Não compartilhe a URL de conexão com a senha em logs ou evidências.

## Execução em produção

1. Prepare o `.env` da VM com valores reais fornecidos pelo responsável, incluindo `APP_DOMAIN`, `LABON_IMAGE_VERSION`, `JWT_KEY`, credenciais SMTP e credenciais do banco. Provisione os dois arquivos de chaves e confira a sub-rede e o IP do proxy. Mantenha permissões restritas e não versione os segredos.
2. Confira DNS, firewall, disponibilidade das imagens e a configuração sem iniciar uma release incorreta:

   ```bash
   docker compose --env-file .env -p labon-prod -f docker-compose-prod.yml config --quiet
   docker compose --env-file .env -p labon-prod -f docker-compose-prod.yml pull frontend backend
   docker compose --env-file .env -p labon-prod -f docker-compose-prod.yml up -d --remove-orphans
   docker compose --env-file .env -p labon-prod -f docker-compose-prod.yml ps
   ```

3. Caddy é o único serviço público e encaminha `/api/*` para `backend:8080`; as demais rotas vão para `frontend:80`. `caddy_data` e `caddy_config` preservam certificados e estado do proxy.
4. Em uma implantação pública, verifique `https://<APP_DOMAIN>/` e `https://<APP_DOMAIN>/api/System/health`. O domínio deve resolver para a VM e o Caddy precisa conseguir emitir/renovar o certificado; `example.invalid` é apenas exemplo.

## Primeiro acesso e seed

Na inicialização, `Database.Migrate()` aplica as migrações pendentes. Em `Development` ou `Production`, o seed consulta `Usuarios`: se já existir qualquer usuário, não cria outro administrador e alterações posteriores em `SEED_ADMIN_EMAIL` ou `SEED_ADMIN_PASSWORD` não substituem credenciais existentes.

Em banco vazio, o seed exige e-mail válido e senha válida. A política atual aceita de 15 a 128 caracteres e rejeita senhas comuns. O administrador é criado habilitado com `ExigeTrocaSenha=true`; use os valores que você mesmo configurou no `.env`, faça login e conclua a troca obrigatória pela aplicação. Não existe credencial administrativa compartilhada nem atalho para contornar autenticação.

Se o banco já possui usuários, o provisionamento inicial termina nesse ponto. Para recuperar acesso, use o fluxo de recuperação por e-mail com SMTP funcional ou o procedimento reservado do responsável; não apague o volume para recriar um administrador em uma instalação que contenha dados.

## Diagnóstico

Execute os comandos no mesmo projeto Compose usado para iniciar os serviços:

```bash
set -a
. ./.env.dev
set +a
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml ps
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml logs --tail 50 backend
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml logs --tail 50 db
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml exec -T db pg_isready -U "$DB_USER" -d "$DB_NAME"
curl --fail --silent http://localhost:5080/api/System/health
curl --fail --silent http://localhost:5080/health
```

Para produção, troque `.env.dev`, `labon-dev`, o arquivo e a URL pelos equivalentes de produção. Pelo proxy, use somente `/api/System/health`: `/health` do ASP.NET Core não é encaminhado pelo `Caddyfile` e cairá no frontend. A resposta `{"status":"healthy 1.0"}` é um sinal HTTP simples; não prova contagens, migrações, login ou SMTP.

- Falha no `config`: revise nomes, aspas e variáveis obrigatórias sem imprimir os valores.
- `db` não fica saudável: confira `ps`, `logs --tail 50 db`, volume e disponibilidade da porta; não recrie o volume antes de decidir sobre a perda de dados.
- Seed rejeitado: confira formato do e-mail e a política de 15 caracteres sem expor a senha.
- Health responde, mas login falha: confira se o banco foi migrado, se o seed foi ignorado por haver usuários e se JWT/`ALLOWED_HOSTS` estão coerentes.
- E-mail falha: confirme host, porta, usuário, remetente e conectividade com um SMTP de teste; configuração aceita pelo Compose não demonstra entrega.

## Atualização por release

Em desenvolvimento, altere o código na branch de trabalho e recrie somente o ambiente do projeto:

```bash
git pull --ff-only origin develop
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml up -d --build
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml ps
```

Na OCI, use a release SemVer pelo script canônico; ele valida Compose e imagens, atualiza frontend/backend, executa o health check e grava a versão implantada somente depois do sucesso:

```bash
cd /opt/labon
bash ./infra/oci/scripts/deploy-release.sh 2.0.5
```

O serviço automático consulta a release estável e pode ser conferido com:

```bash
systemctl status labon-update.timer
systemctl show labon-update.service -p Result -p ExecMainStatus
cat /opt/labon/.deployed-version
```

Faça backup e confira a compatibilidade do esquema antes de uma release que contenha migrações. O rollback automático do script só tenta retornar à versão anterior das imagens quando o health check falha; ele não restaura o banco, não desfaz migrações e pode não existir quando não houver uma versão anterior válida. Consulte o [README da OCI](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/README.md) para os limites operacionais.

## Backup e restauração

O roteiro abaixo usa Bash e PostgreSQL 15. O dump é criado pela ferramenta em formato customizado (`-Fc`) e copiado como arquivo binário; não use `>` no `pg_dump`, `Get-Content`, `Set-Content` ou qualquer conversão textual. Execute primeiro em teste e confirme espaço, permissões e destino do arquivo.

### Backup do projeto

Carregue somente o `.env` do projeto escolhido em uma sessão local:

```bash
set -a
. ./.env.dev
set +a
BACKUP_DIR="$PWD/backup-t005"
mkdir -p "$BACKUP_DIR"
BACKUP_FILE="$BACKUP_DIR/labsolos-$(date +%Y%m%d-%H%M%S).dump"

docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml \
  exec -T -e PGPASSWORD=senha-sintetica-descartavel db \
  pg_dump --format=custom --file=/tmp/labsolos-t005.dump \
  --username="$DB_USER" --dbname="$DB_NAME"
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml \
  cp db:/tmp/labsolos-t005.dump "$BACKUP_FILE"
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml \
  exec -T db rm -f /tmp/labsolos-t005.dump
test -s "$BACKUP_FILE"
```

Para produção, use o mesmo procedimento substituindo `.env.dev`/`labon-dev` por `.env`/`labon-prod`, sem executar comandos de descarte no processo. Preserve o arquivo de dump em armazenamento protegido e registre somente nome, data, versão e resultado do teste de restauração.

### Restauração isolada para teste

Nunca restaure sobre o banco produtivo para validar um backup. Crie um PostgreSQL 15 separado, restaure o arquivo e confira esquema/contagens com dados sintéticos:

```bash
RESTORE_NAME=labon-t005-restore
RESTORE_USER=restore_user
RESTORE_PASSWORD=senha-sintetica-descartavel
RESTORE_DB=labsolos_restore

docker run --detach --name "$RESTORE_NAME" \
  --env POSTGRES_USER="$RESTORE_USER" \
  --env POSTGRES_PASSWORD=senha-sintetica-descartavel \
  --env POSTGRES_DB="$RESTORE_DB" postgres:15
until docker exec "$RESTORE_NAME" pg_isready -U "$RESTORE_USER" -d "$RESTORE_DB" >/dev/null; do sleep 2; done
docker cp "$BACKUP_FILE" "$RESTORE_NAME:/tmp/labsolos-t005.dump"
docker exec "$RESTORE_NAME" pg_restore --list /tmp/labsolos-t005.dump
docker exec -e PGPASSWORD=senha-sintetica-descartavel "$RESTORE_NAME" \
  pg_restore --exit-on-error --clean --if-exists --no-owner \
  --username "$RESTORE_USER" --dbname "$RESTORE_DB" /tmp/labsolos-t005.dump
docker exec -e PGPASSWORD=senha-sintetica-descartavel "$RESTORE_NAME" \
  psql --username "$RESTORE_USER" --dbname "$RESTORE_DB" \
  --command 'SELECT COUNT(*) FROM "Usuarios";'
```

Compare o esquema esperado, a contagem sanitizada e o acesso de teste. O `pg_restore` deve terminar sem erro. Remova somente o contêiner de restauração isolado depois da conferência:

```bash
docker rm -f "$RESTORE_NAME"
```

Para o procedimento de banco legado, baseline e limites das migrações, siga o [README de migrações](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Data/Migrations/README.md). A restauração não autoriza marcar uma baseline sem comparação do esquema nem reverter `VersaoSessao`.

## Encerramento e descarte

Encerramento normal preserva os volumes e os dados:

```bash
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml stop
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml down
```

O comando a seguir é destrutivo e só é permitido para descartar explicitamente o ambiente de teste `labon-dev`, depois de revisar o projeto e confirmar que o backup não é mais necessário:

```bash
# AVISO: remove os volumes nomeados deste projeto e todos os dados nele contidos.
docker compose --env-file .env.dev -p labon-dev -f docker-compose-dev.yml down --volumes --remove-orphans
```

Não use `docker system prune`, `docker volume prune`, remoção global de volumes ou comandos equivalentes. Não pare contêineres de terceiros e não use `down --volumes` em produção como procedimento de rollback.

## Fontes e limites da documentação

- [Compose de desenvolvimento](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-dev.yml) e [Compose de produção](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-prod.yml) definem portas, redes, volumes, healthcheck e variáveis.
- [`Caddyfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/Caddyfile) define o roteamento do proxy.
- [Atualização OCI](https://github.com/ifpebj-ti/lab-solos/tree/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci) define release, diagnóstico e rollback limitado a imagens.
