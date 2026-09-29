# Modelagem de Ameaças do LabOn

Atualizado em: 2026-09-22
Responsavel: equipe LabOn
Commit da aplicacao: 790ee6bd8a1a32ff7e5519d591b73931f537657b

> **Revisão:** 22/09/2026<br>
> **Responsável pela revisão:** execução documental da T009<br>
> **Referência da aplicação:** [`790ee6bd8a1a32ff7e5519d591b73931f537657b`](https://github.com/ifpebj-ti/lab-solos/tree/790ee6bd8a1a32ff7e5519d591b73931f537657b)<br>
> **Arquitetura de referência:** [Arquitetura e Modelagem de Dados](Arquitetura-e-Modelagem-de-Dados.md)<br>
> **Estado:** revisão documental local; instalação, publicação da Wiki e confirmações reservadas não são presumidas.

## Objetivo e limites

Esta página descreve as ameaças relevantes para os fluxos implementados no commit de referência. Ela separa o que foi observado no código e na configuração do que continua planejado ou depende de uma confirmação operacional. Não é uma autorização para executar testes ofensivos, alterar a infraestrutura ou divulgar segredos.

O modelo usa como fontes a arquitetura consolidada, os dois Compose, o `Caddyfile`, a inicialização da API, os fluxos de credenciais, o middleware de auditoria e os workflows de CI. A matriz de controles e suas responsabilidades está no [Guia de Boas Práticas de Desenvolvimento Seguro](Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro.md); as duas páginas devem ser lidas em conjunto.

## Ativos

| ID | Ativo | Confidencialidade, integridade e disponibilidade | Fonte de referência |
|---|---|---|---|
| A-01 | Identidades, hashes de senha, tokens de redefinição e estado de sessão | Confidencialidade alta; integridade necessária para impedir acesso indevido; disponibilidade necessária para recuperação de acesso. | [`Usuario.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Usuario.cs), [`CredentialService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/Security/CredentialService.cs) |
| A-02 | Inventário, lotes, empréstimos e notificações | Integridade e rastreabilidade são essenciais para que retiradas, aprovações e disponibilidade de materiais não sejam adulteradas. | [`AppDbContext.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Data/Context/AppDbContext.cs), [modelagem física](Arquitetura-e-Modelagem-de-Dados.md) |
| A-03 | Logs de auditoria e indicadores de atividade suspeita | Integridade, disponibilidade e acesso restrito sustentam a investigação de operações administrativas. | [`AuditoriaMiddleware.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Middlewares/AuditoriaMiddleware.cs), [`AuditoriaController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuditoriaController.cs) |
| A-04 | Banco PostgreSQL, volumes e dados de configuração | Confidencialidade dos dados e dos segredos; integridade durante migrações; disponibilidade para a aplicação. | [`docker-compose-dev.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-dev.yml), [`docker-compose-prod.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-prod.yml) |
| A-05 | Frontend, API, proxy e endpoints de saúde | Disponibilidade e integridade do caminho de acesso; respostas de saúde são sinais operacionais e não prova de segurança ou de funcionamento completo. | [Arquitetura e Modelagem de Dados](Arquitetura-e-Modelagem-de-Dados.md), [`Caddyfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/Caddyfile) |
| A-06 | Imagens, releases e estado de implantação | Integridade da cadeia de entrega e capacidade de recuperar a versão anterior das imagens, sem confundir rollback com restauração do banco. | [`deploy-release.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/deploy-release.sh), [README da OCI](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/README.md) |
| A-07 | Mensagens de recuperação e notificações SMTP | Confidencialidade dos destinatários e dos tokens; disponibilidade da recuperação de acesso. A entrega efetiva depende do serviço externo. | [`EmailService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/EmailService.cs) |

## Atores

| Ator | Capacidade legítima ou ameaça considerada | Relação de confiança |
|---|---|---|
| Visitante não autenticado | Acessa a borda pública e endpoints explicitamente públicos; pode tentar enumeração, abuso de credenciais e exploração de entradas. | Fora da aplicação e da rede privada. |
| Usuário autenticado | Consulta e executa operações permitidas ao seu papel; um usuário comprometido pode tentar elevar privilégios ou alterar dados indevidamente. | Confiável somente após autenticação, autorização e estado de sessão válidos. |
| Administrador ou responsável | Executa operações administrativas previstas pelas políticas; é um ator de alto impacto e deve ter suas ações auditáveis. | Confiável por privilégio mínimo, não por identidade isolada. |
| Operador da VM/OCI | Controla `.env`, volumes, Compose, systemd e releases; pode afetar todos os ativos da implantação. | Dentro da fronteira administrativa da VM. |
| Serviços externos | SMTP, DNS/TLS, GitHub Releases/GHCR e runners fornecem integrações; podem falhar ou retornar dados indisponíveis. | Fora da aplicação; não são tratados como prova de disponibilidade. |
| CI e revisores de pull request | Executam validações automatizadas e avaliam mudanças; os workflows documentados não recebem segredos de produção. | Ambiente de automação com permissões declaradas por workflow. |

## Fluxos atuais

| ID | Fluxo | Dados e componentes | Resultado de segurança esperado |
|---|---|---|---|
| F-01 | Acesso web em produção | Navegador → Caddy em `APP_DOMAIN` → frontend ou `/api/*` → API. | Caddy concentra a entrada pública; somente a API alcança o PostgreSQL. |
| F-02 | Acesso direto em desenvolvimento | Navegador → frontend/Nginx e API publicada pelo Compose; o banco pode ser publicado para desenvolvimento. | O Compose de desenvolvimento não equivale à exposição de produção; portas e dados são responsabilidade do ambiente de teste. |
| F-03 | Persistência da aplicação | API → `backend:8080`/PostgreSQL pela rede privada → volumes do banco. | O banco não é encaminhado pelo Caddy em produção e não recebe chamadas do navegador. |
| F-04 | Autenticação e sessão | Login → JWT; cada requisição protegida passa por validação de emissor, audiência, validade, assinatura, status e `VersaoSessao`. | Token inválido, usuário desabilitado ou versão de sessão divergente não deve autorizar a requisição. |
| F-05 | Recuperação e troca de senha | API → hash do token e estado do usuário → SMTP externo; troca altera hash, expiração, flag de troca e versão de sessão. | O material público não contém tokens ou credenciais; o SMTP continua uma dependência externa. |
| F-06 | Auditoria | Middleware captura método, caminho, metadados e corpo limitado; remove cabeçalhos `Authorization` e campos cujo nome indica senha antes de persistir o log. | Logs administrativos ficam sob política de acesso; a sanitização tem escopo explícito e não substitui revisão de retenção. |
| F-07 | Entrega de release | Operador/systemd → GitHub Releases/GHCR → `docker compose pull/up` na VM → health check HTTP. | A verificação e o rollback descritos tratam imagens; não desfazem migrações nem restauram o banco. |
| F-08 | Validação de mudança | Pull request → Container CI, CodeQL e, quando os caminhos correspondem, o gate de dependências. | Workflows usam permissões declaradas e artefatos sintéticos; o resultado da execução deve ser conferido no próprio run. |

## Fronteiras de confiança

| ID | Fronteira | Elementos | Risco introduzido |
|---|---|---|---|
| B-01 | Borda pública | Internet, DNS/TLS, Caddy, frontend e rotas públicas. | Entrada não confiável, abuso de endpoints e dependência de DNS/TLS externos. |
| B-02 | Rede pública Docker | Caddy, frontend e backend em produção; frontend e backend em desenvolvimento. | Tráfego da aplicação deve ser encaminhado apenas pelos destinos configurados; não é a zona do banco. |
| B-03 | Rede privada Docker | Backend e PostgreSQL. | Comprometimento da API aumenta o impacto sobre os dados; o banco não deve ser publicado em produção. |
| B-04 | Fronteira da API | Controladores, middleware, autenticação, autorização e serviços. | Erros de validação, política ou tratamento de exceções podem permitir alteração, vazamento ou negação de serviço. |
| B-05 | Administração da VM | Operador, systemd, Docker, `.env`, volumes e scripts OCI. | Acesso administrativo equivale a controle operacional dos ativos; segredos não pertencem à Wiki. |
| B-06 | Integrações externas e CI | SMTP, GitHub/GHCR, runners e ferramentas de análise. | Falha, alteração ou indisponibilidade externa não pode ser convertida em garantia local. |

## Ameaças e tratamento atual

| ID | Ativo/fluxo | Ameaça | Fronteira | Tratamento e estado |
|---|---|---|---|---|
| T-01 | A-01/F-04/F-05 | Roubo, reutilização ou redefinição indevida de credenciais e tokens. | B-01, B-04 e B-06 | Hash de senha, política de senha, token de recuperação armazenado como hash, expiração e invalidação por versão de sessão estão implementados. MFA e controles de abuso permanecem planejados. |
| T-02 | A-01/F-04 | Token JWT válido usado depois de desabilitação do usuário ou troca de credencial. | B-04 | Validação consulta status e `VersaoSessao`; implementado no escopo da API. Não é uma garantia de revogação fora desse fluxo. |
| T-03 | A-02/F-01/F-04 | Escalada de privilégio ou operação administrativa por papel incorreto. | B-01 e B-04 | Políticas e roles `ApenasAdministradores`, `ApenasResponsaveis` e `ApenasDependentes`; implementado e auditado conforme as fontes. Revisão de autorização continua necessária quando novos endpoints forem criados. |
| T-04 | A-02/F-03 | Injeção, alteração de consulta ou entrada malformada. | B-01 e B-04 | API com validação de modelo e acesso EF Core; controle implementado no escopo observado. Não declarar sanitização universal de toda saída sem evidência específica. |
| T-05 | A-03/F-06 | Log conter senha, token, autorização ou ser acessível por usuário comum. | B-04 | Middleware remove `Authorization` e campos identificados como senha; endpoint de auditoria exige política administrativa. Retenção, monitoramento centralizado e revisão periódica são planejados. |
| T-06 | A-02/A-04/F-03 | Exposição do PostgreSQL ou dos volumes por configuração inadequada. | B-02/B-03/B-05 | Produção mantém o banco na rede privada e sem porta publicada; desenvolvimento publica a porta por escolha do Compose. Revisão de ambiente e backup permanecem responsabilidade do operador. |
| T-07 | A-05/F-01 | Interceptação, roteamento incorreto ou cabeçalhos inseguros na borda. | B-01 | Caddy aplica HTTPS automático conforme ambiente e cabeçalhos configurados; API usa redirecionamento/HSTS fora de desenvolvimento. DNS, certificado e execução real ainda exigem validação operacional. |
| T-08 | A-06/F-07/F-08 | Dependência, ação ou imagem comprometida na cadeia de entrega. | B-05/B-06 | CI roda testes, CodeQL, Trivy e gate de dependências conforme os arquivos atuais; ações são fixadas por SHA e permissões são restritas. Dependabot ainda aguarda confirmação de Nathan. |
| T-09 | A-05/A-06/F-07 | Indisponibilidade ou rollback incompleto após release. | B-05/B-06 | Health check e rollback de imagem existem nos scripts; banco e migrações não são revertidos. Backup/restauração e teste operacional pertencem às tarefas posteriores. |
| T-10 | A-07/F-05 | SMTP, DNS ou serviço externo indisponível, vazando ou não entregando recuperação. | B-06 | Configuração é externa e o health check simples não comprova entrega. Monitoramento, teste de integração e procedimento de incidente são planejados. |
| T-11 | A-05/A-06 | DDoS, abuso de endpoint ou exaustão de recursos. | B-01/B-02 | Limites, rate limiting, WAF e proteção dedicada não foram evidenciados nesta revisão; permanecem planejados. Não declarar resistência a DDoS. |

## Decisões e pendências

- O caminho público de produção é Caddy → frontend/API; PostgreSQL permanece na rede privada. O acesso direto ao banco e as portas do Compose de desenvolvimento não devem ser copiados para produção.
- `/health` e `/api/System/health` são sinais diferentes. Nenhum deles, sozinho, comprova login, migração, banco íntegro, SMTP ou ausência de vulnerabilidades.
- A aplicação usa `PasswordHasher<Usuario>`; não há base nesta revisão para afirmar bcrypt, MFA, WAF, SIEM ou proteção de DDoS como capacidades implementadas.
- O Dependabot possui configuração versionada, mas a conclusão “sem vulnerabilidades” depende da verificação reservada de Nathan. O resultado permanece **pendente até T014** e o **CA-009 não está aprovado**.
- A ausência de confirmação do Dependabot, de instalação operacional ou de revisão reservada não deve ser convertida em conclusão da issue #355.

## Fontes principais

- [Arquitetura e Modelagem de Dados](Arquitetura-e-Modelagem-de-Dados.md), incluindo componentes e fronteiras.
- [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs), [`AuthController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuthController.cs), [`JwtService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/JwtService.cs) e serviços de segurança.
> A versão estruturada e importável no OWASP Threat Dragon está em [Modelo de Ameaças do LabOn no Threat Dragon](Modelo-de-Ameacas-Threat-Dragon.md). Consulte essa página para o resumo atualizado, limites da análise e acesso ao JSON.

