### Plano de Testes do LabOn

#### 1. Objetivo e escopo

Verificar as funcionalidades de cadastro e gestão de insumos, controle de acesso, empréstimos e retiradas, além do comportamento da interface e dos controles de segurança. O plano também prevê avaliar o desempenho sob carga. A configuração da esteira e os comandos foram conferidos no commit [`4590c7e`][revisao] de `develop`, em 25/11/2026. A execução pós-merge do Container CI [#45719221935](https://github.com/ifpebj-ti/lab-solos/actions/runs/45719221935) terminou com sucesso no mesmo SHA, incluindo Quality gate, Coverage policy, publicação dos badges, Semgrep e segurança de navegador com ZAP passivo. Essa aprovação histórica é anterior ao alinhamento da fonte de backend ao `Summary.json` e não comprova que o novo gate baseado nessa fonte foi atendido. A navegação humana pelo perfil de avaliação foi dispensada pelo usuário e não é declarada como realizada; os resultados aqui registrados vêm da execução automatizada e de seus artefatos. [Workflow em `develop`][ci-current]

#### 2. Quando a CI executa e onde consultar

- **Container CI** executa em PR para `develop` em `opened`, `synchronize`, `reopened`, `edited`, `ready_for_review`, em `merge_group` e por execução manual. O workflow no commit revisado inclui Vitest, xUnit, integração PostgreSQL, Playwright, Trivy, política de cobertura, Semgrep e ZAP passivo. A execução pós-merge #45719221935 concluiu esses jobs e o Quality gate com sucesso. Isso comprova a execução no SHA indicado, mas não a configuração dos checks obrigatórios nas regras de proteção, que não foi consultada. [Execuções][ci-execucoes] · [Workflow base conferido][ci]
- **CodeQL quality for develop** executa em PR para `develop` em `opened`, `synchronize`, `reopened`, `ready_for_review`, em push para `develop`, em `merge_group` e por execução manual. [Execuções][codeql-execucoes] · [Workflow][codeql]
- **Dependency security gate** tem os mesmos eventos do Container CI. Em PR para `develop`, aplica um filtro de caminhos que abrange os manifestos e o lockfile npm, os projetos e a solução .NET, o script de auditoria, os testes de contrato e o próprio workflow. Em PRs da aplicação que só alterem documentação, confira se algum dos caminhos monitorados mudou. [Execuções][deps-execucoes] · [Workflow][deps]

No PR da aplicação, abra **Checks** e selecione o job da camada, ou use o histórico do workflow em **Actions**. Confira o commit e a tentativa da execução. Abra os logs do job para identificar a etapa que falhou e consulte **Summary** e **Artifacts** quando a camada os publicar. Para repetir uma execução, use **Re-run failed jobs** quando a opção estiver disponível para sua conta e compare a nova tentativa. Se um artefato tiver expirado, consulte a conclusão da execução e os logs enquanto estiverem disponíveis.

No workflow, o job **Quality gate** exige sucesso de frontend, backend, cobertura, Semgrep, E2E de autenticação, segurança do navegador, contratos e matriz Trivy. O job de segurança do navegador inclui o ZAP passivo. CodeQL e auditoria têm conclusões nos próprios workflows. O **Quality gate** passou em #45719221935. A exigência de cada check nas regras de proteção de `develop` depende da configuração remota, que não foi consultada nesta retomada. [Configuração do gate][ci]

#### 3. Testes funcionais, de interface e de regressão

##### Vitest e React Testing Library

- **Ambiente e dados.** Ubuntu com Node 20 no job **Frontend quality** do Container CI. O Vitest usa `jsdom`, fixtures e respostas simuladas pelo MSW. A configuração exclui os arquivos de E2E.
- **Execução.** Em `frontend`, rode `npm ci` e `npm run test -- --run --coverage`. No job, o script `.github/scripts/collect_frontend_coverage.py` normaliza linhas e branches de `frontend/src` em schema v2, identificando módulo, SHA, `run_id` e `run_attempt`. O job também executa lint e build.
- **Falhas e consulta.** Assertivas, instalação, lint, build ou coleta inválida podem reprovar o job. Na CI, consulte `frontend-coverage` para o JSON normalizado e `coverage-html` para os relatórios HTML de frontend/backend, ambos retidos por 30 dias; `coverage-summary` registra o resultado do gate. [Configuração Vitest][vitest] · [Setup de testes][vitest-setup] · [Coletor de cobertura][coverage-frontend]

##### xUnit

- **Ambiente e dados.** Ubuntu com .NET SDK 8.0.419 no job **Backend quality**. Os testes unitários usam valores sintéticos e, conforme o caso, Moq ou EF Core InMemory.
- **Execução.** O job restaura as ferramentas e `backend/backend.sln`, compila em Release e roda a integração PostgreSQL separadamente. A coleta de cobertura usa o projeto real de testes: `dotnet test backend/Tests/Tests.csproj -c Release --nologo --disable-build-servers --collect:"XPlat Code Coverage" --results-directory ".tmp/coverage/backend/${GITHUB_RUN_ID}/${GITHUB_RUN_ATTEMPT}"`. ReportGenerator produz o HTML e o `Summary.json` do backend; o JSON normalizado em schema v2 usado pelo gate e pelo badge copia as contagens desse sumário, mantendo a mesma revisão, execução e tentativa.
- **Falhas e consulta.** Falhas de restauração, compilação, assertivas ou coleta reprovam o job. Consulte os logs de **Run backend test project with coverage**, baixe `backend-coverage` para o JSON normalizado e `coverage-html` para as páginas detalhadas de ambos os módulos. Os artefatos ficam retidos por 30 dias; `coverage-summary` mostra a decisão do gate. [Solução .NET][solution] · [Projeto de testes][xunit] · [Coletor de cobertura][coverage-backend]

##### Integração PostgreSQL

- **Ambiente e dados.** O job **Backend quality** verifica o Docker com `docker info`. Testcontainers sobe PostgreSQL descartável com dados sintéticos e a fixture encerra o contêiner após o uso.
- **Execução.** Antes da suíte completa, o job roda a seleção de integração e migração de credenciais.

  ```bash
  dotnet test backend/Tests/Tests.csproj --no-build --no-restore -c Release --nologo --disable-build-servers --filter "FullyQualifiedName~Integration|FullyQualifiedName~CredentialLifecycleMigrationTests"
  ```

- **Falhas e consulta.** Indisponibilidade do Docker ou do banco, falhas de migração ou assertivas interrompem o job. Consulte os logs de **Verify Docker for PostgreSQL integration tests** e **Test PostgreSQL integration and credential migrations**. [Fixture PostgreSQL][postgres] · [Workflow][ci]

##### Playwright — autenticação e interface

- **Ambiente e dados.** Ubuntu, Node 20, Chromium e `docker-compose-e2e.yml` no job **Authentication E2E**. O projeto `real` usa frontend e API da composição, PostgreSQL descartável, Mailpit e dados de teste sintéticos. O projeto `ui` inclui cenários com respostas de API simuladas.
- **Execução.** O job inicia a composição com `docker compose -f docker-compose-e2e.yml up -d --build --wait` e roda `npm run test:e2e -- --project=real --project=ui` em `frontend`. A etapa de limpeza roda mesmo após falha, com `docker compose -f docker-compose-e2e.yml down --volumes --remove-orphans`.
- **Falhas e consulta.** Falhas de inicialização, prontidão ou assertivas reprovam o job. Consulte os logs da execução e, se gerado em uma falha, baixe `auth-e2e-artifacts` em **Artifacts**. A retenção configurada é de sete dias. [Composição E2E][compose-e2e] · [Configuração Playwright][playwright] · [Exemplo de resposta simulada][ui]

#### 4. Verificações de segurança

##### Playwright — segurança no navegador

- **Ambiente e dados.** Ubuntu, Node 20 e Chromium no job **Browser security E2E**. A composição `docker-compose-security-e2e.yml` usa dados e contas sintéticas, PostgreSQL e Mailpit descartáveis. O navegador e o contexto HTTP do Playwright passam pelo proxy HTTPS local em `https://localhost:18443` para testar frontend e API.
- **Execução.** O job valida a composição com `config --quiet` e inicia com `up --detach --build --wait` usando `docker compose --project-name lab-solos-ci-browser-security --file docker-compose-security-e2e.yml`. O runner `.github/scripts/run_security_zap_e2e.py` executa a suíte Playwright `security`, filtra a origem local e entrega as mensagens observadas ao analisador passivo isolado. A limpeza usa `down --volumes --remove-orphans` mesmo após falha.
- **Falhas e consulta.** Falhas de configuração, prontidão, assertivas, captura incompleta ou política reprovam o job. Abra o artefato `browser-security-artifacts`: inclui `browser-security-summary.json`, o relatório sanitizado `lab-solos-zap-passive-*.json` e o relatório HTML do Playwright quando gerado, com retenção de sete dias. HAR bruto, traces e credenciais não são publicados. O projeto `security` desativa traces e capturas de tela. [Composição de segurança][compose-security] · [Configuração Playwright][playwright] · [Runner passivo][zap-runner] · [Política ZAP][zap-policy]

##### CodeQL

- **Ambiente e dados.** O workflow **CodeQL quality for develop** analisa o código-fonte da revisão no runner `ubuntu-24.04`, com uma matriz C# e JavaScript/TypeScript e a suíte `security-and-quality`. C# restaura e compila a solução com .NET 8.0.419. JavaScript/TypeScript usa o modo sem build.
- **Falhas e consulta.** Falha de inicialização, compilação ou análise aparece no job da linguagem. Abra o job em **Actions** para conferir a conclusão e **Security → Code scanning** para consultar os alertas publicados por linguagem. O workflow usa a etapa de análise do CodeQL para publicar resultados. [Workflow][codeql] · [Configuração CodeQL][codeql-config]

##### Trivy

- **Ambiente e dados.** Ubuntu com Docker Buildx. O Container CI constrói imagens OCI de frontend e backend para `linux/amd64` e `linux/arm64`. Trivy 0.72.0 verifica pacotes de sistema e bibliotecas de cada imagem.
- **Execução e falhas.** O job **Scan** roda `trivy image --config .trivy.yaml`. A política reprova por achados `HIGH` ou `CRITICAL`, inclusive quando ainda não há correção disponível. Erros de build ou de análise também reprovam o job.
- **Consulta.** Nos logs da combinação componente/arquitetura, consulte a tabela. Em **Artifacts**, abra `trivy-<componente>-<arquitetura>` para a tabela e o SARIF, com retenção de 30 dias. Quando o workflow publica o SARIF, o resultado também está em **Security → Code scanning**. Em PR, o upload ao Code scanning se restringe a contribuições do próprio repositório cujo ator seja diferente de `dependabot[bot]`. [Workflow][ci] · [Política Trivy][trivy]

##### Auditoria de dependências

- **Ambiente e dados.** Ubuntu com Node 20 e .NET SDK 8.0.419 no **Dependency security gate**. Os jobs consultam dependências npm do frontend e diretas e transitivas da solução .NET.
- **npm.** O job **npm dependency gate** roda `npm audit --audit-level=high --json` e exige sucesso do comando. Testes, lint e build do frontend também podem reprovar o job. Consulte o sumário e o artefato `npm-audit-report` quando gerado.
- **NuGet.** O job **NuGet dependency gate** restaura com auditoria de dependências diretas e transitivas em `NuGetAuditLevel=high`, tratando avisos `NU1903` e `NU1904` como erros. Também exige sucesso da exportação com `dotnet list backend/backend.sln package --vulnerable --include-transitive --format json`. Consulte o sumário e o artefato `nuget-audit-report` quando gerado.
- **Consulta.** Os artefatos têm retenção de 30 dias. Use o log da etapa em falhas de auditoria ou de geração do relatório. O Dependabot tem configuração própria de atualizações semanais e seus alertas são consultáveis em **Security → Dependabot**, conforme o acesso à ferramenta. [Workflow][deps] · [Configuração Dependabot][dependabot]

#### 5. Cobertura de código, análise estática e carga

##### Cobertura de linhas e branches

- **Política.** A meta e o gate da CI coincidem: pelo menos 90% de branches no frontend e no backend, avaliados separadamente, sem média. Um módulo abaixo de 90% reprova a CI mesmo que o outro esteja acima. O limiar fica versionado em `branchesMinimumPercent` da [política de cobertura][coverage-policy], lida pelo gate e pelo badge; mudar o gate é uma alteração revisável desse arquivo. Além do gate geral, o gate de componentes críticos exige pelo menos 90% de branches (`criticalBranchesMinimumPercent`, na mesma política) na soma dos arquivos do [inventário de críticos][coverage-inventory], separadamente por módulo. Linhas continuam disponíveis como informação e não afetam a aprovação. O denominador considera fontes de produção elegíveis mesmo sem visitas; exclui testes, código gerado, migrações e artefatos de build.
- **Execução.** Vitest/V8 e Coverlet/Cobertura produzem linhas e branches vinculados ao mesmo SHA, `run_id` e `run_attempt`. `Coverage policy` valida as quatro medições e aplica o limiar da política, 90%, somente ao total de branches de cada módulo. No backend, a decisão usa os valores inteiros `coveredbranches` e `totalbranches` de `Summary.json`, o sumário do ReportGenerator que acompanha o HTML e agrega todos os assemblies exibidos. O JSON de backend usado pelo gate e pelo badge copia essa mesma contagem; a razão é comparada sem arredondamento. Na mesma execução, o passo **Enforce 90 percent critical branch coverage** roda o [validador de críticos][coverage-critical] sobre o inventário, com a mesma identidade de SHA e execução.
- **Badges.** O [README do repositório](https://github.com/ifpebj-ti/lab-solos/blob/develop/README.md) exibe `coverage-lines` e `coverage-branches`, atualizados em push confiável para `develop`. Cada badge mostra o menor resultado dos dois módulos; branches abaixo de 90% ficam em estado de falha, linhas são informativas e medidas inválidas aparecem como indisponíveis. Pull requests não publicam os SVGs. A execução histórica #45719221935, anterior ao alinhamento do coletor, publicou os badges e passou pelo gate antigo; seus números não comprovam a cobertura de backend segundo a fonte `Summary.json` definida neste plano.
- **Números de referência.** Antes da elevação do gate, a Container CI #47318031126 (04/12/2026) mediu 81,45% de branches no backend (3121/3832) e 82,55% no frontend (3070/3719). Depois das tarefas de cobertura da [issue #557][issue-coverage-90], uma medição local de 11/12/2026, fora da CI, registrou 94,96% no backend (3639/3832, pelo `Summary.json`) e 93,04% no frontend (3460/3719). Nos arquivos do inventário de críticos, a mesma medição deu 97,19% no backend (1347/1386) e 92,59% no frontend (600/648). **Run de referência.** A Container CI [#49011529728](https://github.com/ifpebj-ti/lab-solos/actions/runs/49011529728) (execução 358, 12/12/2026), em `develop` no commit `ed8413d` (merge do [PR #564](https://github.com/ifpebj-ti/lab-solos/pull/564)), aprovou o gate de 90% com 94,96% de branches no backend (3639/3832, pelo `Summary.json`) e 93,09% no frontend (3464/3721). Nos arquivos do inventário de críticos, deu 97,19% no backend (1347/1386) e 92,59% no frontend (600/648).
- **Consulta e retenção.** Abra uma execução de [Container CI em `develop`][ci-execucoes], consulte **Coverage policy**, os artefatos normalizados `frontend-coverage` e `backend-coverage`, o resumo `coverage-summary` e o artefato detalhado `coverage-html`. Este último contém HTML para frontend e backend e metadados SHA/execução/tentativa; para backend, confira que `backend-coverage` e o gate têm as mesmas contagens de `Summary.json`. Os artefatos ficam disponíveis por 30 dias; exige-se acesso de leitura ao repositório. A execução histórica #45719221935 antecede o alinhamento da fonte do backend e não serve como validação desse comportamento novo. Ausência, divergência de identidade ou medida inválida reprova o gate. [Coletor frontend][coverage-frontend] · [Coletor backend][coverage-backend] · [Validador do gate][coverage-check]

##### Semgrep

- **Política.** O job `semgrep` usa `semgrep/semgrep:1.185.0` fixado por digest e as regras aprovadas nos arquivos `.github/quality/semgrep/frontend.rules.json`, `backend.rules.json`, `policy.json` e `exceptions.json`. Achados de alta/crítica bloqueiam; exceções são escopadas, justificadas e expiram em até 30 dias.
- **Execução.** O job `semgrep` avalia frontend e backend no mesmo Container CI, com rede desabilitada e checkout montado somente para leitura. Em ambiente Linux com a imagem disponível, pode-se reproduzir pelo comando versionado no passo **Run both pinned Semgrep module policies** de `.github/workflows/container-ci.yml`.
- **Consulta e retenção.** Consulte os logs e o artefato sanitizado `semgrep-summary`, retido por sete dias. O job **Semgrep security policy** aprovou as políticas de frontend e backend em #45719221935; o resumo fica na aba **Artifacts** até 02/12/2026. Resultado incompleto, regra/política inválida ou achado bloqueante reprova o job. Não são publicados trechos de código nem valores sensíveis. [Política Semgrep][semgrep-policy] · [Issue #489][issue-semgrep]

##### OWASP ZAP passivo

- **Política e dados.** O analisador recebe somente mensagens geradas pela suíte `security` existente contra a composição descartável e origem HTTPS local. Não faz spider, replay, descoberta, varredura ativa nem requisições adicionais. A política bloqueia achados passivos de risco alto e confiança alta após triagem; o relatório usa campos sanitizados.
- **Reexecução local.** Rode, nesta ordem, `docker compose --project-name lab-solos-ci-browser-security --file docker-compose-security-e2e.yml config --quiet`, `docker compose --project-name lab-solos-ci-browser-security --file docker-compose-security-e2e.yml up --detach --build --wait`, `python -B .github/scripts/run_security_zap_e2e.py --compose-project lab-solos-ci-browser-security --report-root .tmp/zap-passive` e `docker compose --project-name lab-solos-ci-browser-security --file docker-compose-security-e2e.yml down --volumes --remove-orphans`. Faça a limpeza mesmo se a execução falhar.
- **Consulta e retenção.** O relatório sanitizado fica em `browser-security-artifacts` com o resumo da execução; retenção de sete dias. Capture incompleta, fila não concluída, erro de sanitização ou falha da política reprova o job. O job **Browser security E2E**, incluindo ZAP passivo, passou em #45719221935; o artefato sanitizado `browser-security-artifacts` fica na aba **Artifacts** até 02/12/2026. A execução automatizada não comprova navegação humana pelo perfil de avaliação, que foi dispensada. [Política ZAP][zap-policy] · [Issue #490][issue-zap]

##### Ferramentas ainda planejadas

- **Apache JMeter** está planejado para avaliar tempos de resposta e comportamento com vários usuários simultâneos. A configuração local conferida ainda não tem job nem relatório de JMeter.

[revisao]: https://github.com/ifpebj-ti/lab-solos/commit/4590c7e78465d96230d830137e647552745792fc
[ci-execucoes]: https://github.com/ifpebj-ti/lab-solos/actions/workflows/container-ci.yml
[codeql-execucoes]: https://github.com/ifpebj-ti/lab-solos/actions/workflows/codeql-quality.yml
[deps-execucoes]: https://github.com/ifpebj-ti/lab-solos/actions/workflows/security-dependencies.yml
[ci]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/.github/workflows/container-ci.yml
[codeql]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/.github/workflows/codeql-quality.yml
[deps]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/.github/workflows/security-dependencies.yml
[vitest]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/frontend/vite.config.ts
[vitest-setup]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/frontend/src/test/setup.ts
[solution]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/backend/backend.sln
[xunit]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/backend/Tests/Tests.csproj
[postgres]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/backend/Tests/Infrastructure/PostgreSqlContainerFixture.cs
[compose-e2e]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/docker-compose-e2e.yml
[playwright]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/frontend/playwright.config.ts
[ui]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/frontend/e2e/error-experience.spec.ts
[compose-security]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/docker-compose-security-e2e.yml
[security-smoke]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/frontend/e2e/infra/security-smoke.e2e.ts
[codeql-config]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/.github/codeql/codeql-config.yml
[trivy]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/.trivy.yaml
[dependabot]: https://github.com/ifpebj-ti/lab-solos/blob/4590c7e78465d96230d830137e647552745792fc/.github/dependabot.yml
[issue-coverage]: https://github.com/ifpebj-ti/lab-solos/issues/487
[issue-semgrep]: https://github.com/ifpebj-ti/lab-solos/issues/489
[issue-zap]: https://github.com/ifpebj-ti/lab-solos/issues/490
[ci-current]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/workflows/container-ci.yml
[coverage-frontend]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/scripts/collect_frontend_coverage.py
[coverage-backend]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/scripts/collect_backend_coverage.py
[coverage-check]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/scripts/check_coverage.py
[coverage-critical]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/scripts/check_critical_coverage.py
[coverage-policy]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/quality/coverage-policy.json
[issue-coverage-90]: https://github.com/ifpebj-ti/lab-solos/issues/557
[coverage-inventory]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/qualidade-critica-e-acessibilidade/inventario.json
[semgrep-policy]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/quality/semgrep/policy.json
[zap-runner]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/scripts/run_security_zap_e2e.py
[zap-policy]: https://github.com/ifpebj-ti/lab-solos/blob/develop/.github/quality/zap/passive-policy.json
