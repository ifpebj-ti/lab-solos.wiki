# Guia de Boas Práticas de Desenvolvimento Seguro

Atualizado em: 2026-09-22
Responsavel: equipe LabOn
Commit da aplicacao: 790ee6bd8a1a32ff7e5519d591b73931f537657b

> **Revisão:** 22/09/2026<br>
> **Responsável pela revisão:** execução documental da T009<br>
> **Referência da aplicação:** [`790ee6bd8a1a32ff7e5519d591b73931f537657b`](https://github.com/ifpebj-ti/lab-solos/tree/790ee6bd8a1a32ff7e5519d591b73931f537657b)<br>
> **Documento relacionado:** [Modelagem de Ameaças do LabOn](Modelagem-de-Ameaça.md) e [Privacidade e LGPD](https://github.com/ifpebj-ti/lab-solos/wiki/Privacidade-e-LGPD)<br>
> **Estado:** processo e controles conferidos documentalmente; a execução de CI, a instalação de teste e as confirmações reservadas não são presumidas.

## Propósito e linguagem de estado

Este guia descreve práticas aplicáveis ao estado observado da aplicação e ao processo de contribuição. Não transforma recomendações históricas em capacidades existentes, não substitui a revisão de código e não autoriza compartilhar segredos.

Cada controle usa exatamente um dos estados abaixo:

- **Implementado:** há fonte versionada que demonstra o controle no escopo indicado. Isso não significa que a implantação ou todos os cenários foram testados.
- **Planejado:** a necessidade foi identificada, mas não há implementação verificável suficiente para tratá-la como proteção ativa.
- **Não aplicável:** não se aplica ao mecanismo atual, com a justificativa registrada; deve ser reavaliado se a arquitetura mudar.

## Processo seguro vigente

### 1. Planejar e revisar a mudança

1. Relacione a mudança à issue e aos fluxos/ativos da [modelagem de ameaças](Modelagem-de-Ameaça.md).
2. Confirme se a mudança afeta autenticação, autorização, credenciais, dados, logs, Compose, imagens ou integrações externas.
3. Mantenha segredos somente no ambiente autorizado. Use exemplos sintéticos em documentação, testes e evidências públicas.
4. Faça revisão por pull request; não trate a existência do workflow como prova de que os checks são obrigatórios na proteção de `develop`.

### 2. Desenvolver com os controles existentes

- Use a autenticação JWT e as políticas de autorização já definidas; não crie endpoints administrativos sem política explícita.
- Preserve o hash de senha provido por `PasswordHasher<Usuario>`, a política de comprimento/lista de senhas comuns e a invalidação por `VersaoSessao`.
- Valide modelos de entrada e mantenha o acesso ao banco por EF Core; não concatene entrada do usuário em SQL.
- Não registre senha, token ou cabeçalho `Authorization`. O middleware atual mascara campos identificados como senha e remove o cabeçalho, mas isso não substitui uma revisão do novo payload.
- Mantenha a separação de redes e não publique o PostgreSQL em produção. Use o guia Docker e os procedimentos OCI/migrações como fontes canônicas, sem duplicar comandos divergentes.

### 3. Validar no pull request

O estado atual da CI é o seguinte. As referências apontam para o commit de aplicação analisado; a execução de cada run deve ser conferida no GitHub quando houver uma mudança candidata.

| Workflow | Quando roda | Controles observados | Permissões/limites |
|---|---|---|---|
| [`container-ci.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/workflows/container-ci.yml) | Pull request para `develop` em `opened`, `synchronize`, `reopened`, `edited` e `ready_for_review`; `merge_group`; manual. | Testes, lint e build do frontend; restore/build/testes .NET; integração com PostgreSQL; E2E de autenticação em stack sintética; contratos Python, manual e baseline; construção e política Trivy das imagens. | `contents: read`; o job E2E derruba somente seu projeto sintético. É o principal gate de qualidade pré-merge configurado. |
| [`codeql-quality.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/workflows/codeql-quality.yml) | Pull request para `develop` em `opened`, `synchronize`, `reopened` e `ready_for_review`; push em `develop`; `merge_group`; manual. | CodeQL para C# e JavaScript/TypeScript, com build manual do backend. | `contents: read`; o job de análise recebe `actions: read` e `security-events: write` apenas para publicar SARIF. |
| [`security-dependencies.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/workflows/security-dependencies.yml) | Pull request para `develop` apenas quando os caminhos de dependências/configuração listados mudam; `merge_group`; manual. | `npm audit` em nível high, auditoria NuGet em nível high, testes/lint/build e normalizador de relatório. | `contents: read`; o filtro de caminhos significa que uma alteração somente documental pode não disparar este workflow. Isso é uma limitação, não uma aprovação do estado de dependências. |
| [`dependabot.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/dependabot.yml) | Configuração para GitHub Actions, npm e NuGet; frequência e branches estão declaradas no arquivo. | Mantém uma política automatizada de atualização, mas a configuração não prova que não existem vulnerabilidades nem que a revisão reservada ocorreu. | Consulta autenticada em 29/09/2026: zero alertas abertos, inclusive altos e críticos. Essa evidência tem data e deve ser renovada na entrega; não comprova a ausência de riscos no código da aplicação. |

As ações usadas nos workflows de qualidade estão fixadas por SHA. Os jobs não recebem segredos de produção e não executam scripts da Wiki como código. A CI é evidência de contrato e de configuração; não substitui validação da implantação, SMTP, DNS/TLS, backup ou revisão humana.

### 4. Integrar e operar

- Só considere uma mudança pronta depois de revisar os checks relevantes e os alertas de segurança do run.
- A publicação de imagens e a operação OCI são posteriores à integração; rollback de imagens não desfaz migrações nem restaura o banco.
- Use os procedimentos de backup, restauração e migração em ambiente isolado. Não use `docker system prune`, `docker volume prune` ou remoção global de volumes.
- Registre incidentes e falhas sem anexar valores de segredos, tokens, e-mails reais ou logs brutos que revelem dados pessoais.

## Matriz de controles

| Controle | Estado | Justificativa e limite | Responsável | Evidência |
|---|---|---|---|---|
| Hash de senhas com `PasswordHasher<Usuario>` | **Implementado** | O serviço usa o hasher do ASP.NET para criar/verificar o hash; o documento não afirma bcrypt. | Equipe backend | [`SecurityServiceCollectionExtensions.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/Security/SecurityServiceCollectionExtensions.cs), [`CredentialService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/Security/CredentialService.cs) |
| Política de senha e bloqueio de senhas comuns | **Implementado** | A política observada exige 15–128 caracteres e rejeita entradas da lista embarcada; não é uma prova de revisão reservada de credenciais. | Equipe backend | [`PasswordPolicy.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/Security/PasswordPolicy.cs) |
| Validação de JWT | **Implementado** | A API valida emissor, audiência, validade e chave de assinatura, sem tolerância de relógio; os valores vêm da configuração protegida do ambiente. | Equipe backend/operador | [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs), [`JwtService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/JwtService.cs) |
| Invalidação por status e versão de sessão | **Implementado** | Cada token validado é comparado ao usuário habilitado e à `VersaoSessao`; troca de credencial incrementa a versão. | Equipe backend | [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs), [`CredentialService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/Security/CredentialService.cs) |
| Autorização por papel e política | **Implementado** | Controllers usam `Authorize` e políticas para administradores, responsáveis, dependentes e troca da própria senha; cada novo endpoint deve ser revisado. | Equipe backend/revisor | [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs), [`AuditoriaController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuditoriaController.cs) |
| Recuperação com token temporário | **Implementado** | O token é aleatório, persiste como SHA-256, expira em 15 minutos e é comparado em tempo constante; não há valores de token na documentação. | Equipe backend | [`CredentialService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/Security/CredentialService.cs) |
| Auditoria administrativa e mascaramento básico | **Implementado** | O middleware registra ações e remove `Authorization` e campos de senha; o endpoint de consulta exige administrador. Retenção e análise centralizada não estão demonstradas. | Equipe backend/operador | [`AuditoriaMiddleware.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Middlewares/AuditoriaMiddleware.cs), [`AuditoriaController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuditoriaController.cs) |
| HTTPS, HSTS e cabeçalhos de borda em produção | **Implementado** | Caddy encaminha `/api/*`, aplica HSTS e cabeçalhos configurados; a API usa redirecionamento/HSTS fora de desenvolvimento. DNS, certificado e execução real continuam validação operacional. | Operador OCI | [`Caddyfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/Caddyfile), [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs) |
| Segmentação da rede e banco não publicado em produção | **Implementado** | Produção mantém o banco somente na rede privada e expõe frontend/API via proxy; desenvolvimento publica a porta do banco deliberadamente. | Operador OCI | [`docker-compose-prod.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-prod.yml), [`docker-compose-dev.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-dev.yml) |
| Testes, lint, build, E2E e contratos no PR | **Implementado** | `container-ci.yml` define eventos pré-merge, testes frontend/backend, PostgreSQL, E2E sintético, contratos e Trivy. A obrigatoriedade na proteção da branch não foi presumida. | Maintainers/CI | [`container-ci.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/workflows/container-ci.yml) |
| Análise estática CodeQL | **Implementado** | O workflow analisa C# e JavaScript/TypeScript em PR, push de `develop`, merge queue e execução manual. | Maintainers/DevSecOps | [`codeql-quality.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/workflows/codeql-quality.yml) |
| Auditoria de dependências e imagens | **Implementado** | Há gate de npm/NuGet condicionado a caminhos e política Trivy nos contêineres; o filtro de dependências pode não rodar em PR somente documental. | Maintainers/DevSecOps | [`security-dependencies.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/workflows/security-dependencies.yml), [`container-ci.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/workflows/container-ci.yml) |
| Atualizações automatizadas via Dependabot | **Implementado** | Existe configuração para Actions, npm e NuGet e PRs de atualização observados. Consulta autenticada de 29/09/2026: zero alertas abertos. A atualização automática de segurança está desabilitada na configuração remota; a monitoração de alertas e os PRs de versão são evidências distintas. | Nathan/maintainer | [`dependabot.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/.github/dependabot.yml); consulta autenticada de 29/09/2026, registrada na issue #425 |
| Autenticação multifator | **Planejado** | Os documentos históricos recomendavam MFA, mas não foi localizado fluxo, endpoint ou configuração que permita classificá-la como ativa. | Responsável de segurança | Nenhuma fonte de implementação no commit de referência; reavaliar em mudança de produto |
| Rate limiting, proteção contra força bruta e WAF | **Planejado** | Não foram evidenciados limites de requisição, WAF ou mitigação dedicada na API/Compose. Não declarar resistência a abuso ou DDoS. | Equipe backend/operador | Lacuna registrada; revisar arquitetura antes de implementar |
| Monitoramento centralizado e resposta a incidentes | **Planejado** | Há logs de auditoria e health checks, mas não há evidência de SIEM, alerta, retenção ou runbook de incidentes integrado. | Operador/DevSecOps | [`AuditoriaMiddleware.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Middlewares/AuditoriaMiddleware.cs); procedimentos operacionais posteriores |
| Proteção CSRF por token | **Não aplicável** | O fluxo documentado usa JWT bearer no cabeçalho e não cookie de autenticação automática. Reavaliar se a autenticação mudar para cookie ou se o browser passar a enviar credenciais automaticamente. | Equipe backend | [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs), [`AuthController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuthController.cs) |

## Responsabilidades e evidências

- Desenvolvedor: manter o controle aplicável, atualizar testes e indicar a fonte no pull request.
- Revisor: conferir fronteiras, autorização, exposição de dados e o resultado dos checks; não aceitar uma recomendação como funcionalidade atual.
- Maintainer/DevSecOps: manter workflows, ações fixadas, permissões mínimas e política de dependências; a configuração do Dependabot não substitui a confirmação reservada.
- Operador: proteger `.env`, volumes, imagens e acesso à VM; validar DNS/TLS, SMTP, backup e restauração em ambiente apropriado.
- Nathan/maintainer: renovar a consulta do Dependabot na entrega e registrar os resultados; a consulta de 29/09/2026 não contém alertas abertos. Não registrar credenciais nas evidências.
## O que este guia não comprova

## Revisão complementar da primeira entrega

Em 29/09/2026, a consulta autenticada à API de alertas do Dependabot retornou zero alertas abertos. O modelo Threat Dragon mantém riscos abertos que exigem tratamento independente dos alertas de dependência. Os relatórios de imagem devem incluir vulnerabilidades sem correção disponível; a issue [#425](https://github.com/ifpebj-ti/lab-solos/issues/425) registra a alteração da política e sua validação.
