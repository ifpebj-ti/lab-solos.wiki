# Product Requirements Document (PRD)

Esta página reúne os documentos de requisitos do produto do LabOn. As seções são publicadas automaticamente a partir dos PRDs versionados no repositório principal.

| PRD | Status | Atualizado em |
| --- | --- | --- |
| [Ciclo de vida de autenticação e credenciais](#prd-ciclo-vida-autenticacao-credenciais) | pronto | 2026-08-04 |
| [Cadastro e contratos de dados de usuário](#prd-contratos-dados-usuario) | pronto | 2026-08-04 |
| [Documentação da primeira entrega](#prd-documentacao-primeira-entrega) | proposto para implementação | 2026-09-21 |
| [Experiência de erros no frontend](#prd-experiencia-erros-frontend) | pronto | 2026-08-04 |
| [Frontend responsivo](#prd-frontend-responsivo) | pronto | 2026-08-04 |
| [Fundação de qualidade e testes críticos](#prd-fundacao-qualidade-testes) | pronto | 2026-08-04 |
| [Manual de uso do LabOn](#prd-manual-usuario) | pronto | 2026-08-04 |
| [Modernização da esteira de contêineres](#prd-modernizacao-esteira-conteineres) | pronto | 2026-08-04 |
| [Navegação e experiência pós-autenticação](#prd-navegacao-pos-autenticacao) | pronto | 2026-08-04 |
| [Proteção de acesso, autenticação e frontend](#prd-protecao-acesso-autenticacao) | pronto para especificação técnica | 2026-10-13 |
| [Reformulação integral do design do LabOn](#prd-reformulacao-design) | pronto para iniciar o plano de descoberta e design; implementação condicionada às aprovações abaixo | 2026-09-22 |
| [Remediação de vulnerabilidades de dependências](#prd-remediacao-vulnerabilidades-dependencias) | pronto | 2026-08-04 |
| [Visibilidade e posicionamento de funcionalidades](#prd-visibilidade-posicionamento-funcionalidades) | pronto | 2026-08-04 |

<!-- Página gerada automaticamente. Edite os PRDs no repositório principal. -->

---

<a id="prd-ciclo-vida-autenticacao-credenciais"></a>

## PRD: Ciclo de vida de autenticação e credenciais

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issues relacionadas: #214, #215, #224, #233

**Contexto e problema**

Produção cria um administrador com credencial fixada no código; não há troca autenticada; o administrador inicial não é obrigado a trocar senha; JWTs continuam válidos após a troca; o encerramento de sessão limpa somente `localStorage` enquanto a sessão usa cookies.

**Objetivo e métricas de sucesso**

Eliminar credenciais fixas e oferecer um ciclo de senha coerente. Sucesso: carga inicial insegura ausente; inicialização inválida falha antes de servir tráfego; primeiro acesso é restrito à troca; todo fluxo aplica a mesma política; troca/redefinição revoga tokens; encerramento de sessão remove todo o estado.

**Usuários e jornadas**

Administrador configura a inicialização e troca a senha no primeiro acesso. Qualquer usuário autenticado altera a própria senha informando a atual. Usuário sem acesso usa recuperação. O encerramento de sessão elimina completamente a sessão.

**Escopo**

**Incluído**

- Configuração do admin por ambiente e falha imediata.
- Troca autenticada e troca obrigatória do admin seedado.
- Política de 15–64+ caracteres e lista de bloqueio local.
- Revogação global de tokens após qualquer troca/redefinição.
- Encerramento de sessão centralizado para `doorKey`, `rankID`, `level` e dados de sessão.

**Fora de escopo**

- MFA, SSO e painel geral de sessões.
- Envio de senha a serviço externo de reputação.

**Requisitos funcionais**

**RF-001 — Inicialização segura**

Produção deve exigir `Seed__AdminEmail` e `Seed__AdminPassword`, sem valores padrão secretos, e falhar claramente quando inválidos.

**RF-002 — Primeiro acesso obrigatório**

O administrador criado pela carga inicial só pode acessar a jornada de troca até definir uma nova senha.

**RF-003 — Alteração autenticada**

Usuário autenticado deve alterar senha mediante senha atual correta, nova senha e confirmação.

**RF-004 — Política única**

Criação, alteração e recuperação devem validar no servidor mínimo 15, máximo suportado de ao menos 64, sem composição artificial, e rejeitar lista de bloqueio local.

**RF-005 — Revogação e encerramento de sessão**

Qualquer mudança de senha invalida todos os tokens e exige nova autenticação; o encerramento de sessão remove todo o estado de autenticação sem apagar preferências não relacionadas.

**Requisitos não funcionais**

**RNF-001 — Segurança e privacidade**

Senha nunca deve aparecer em código, registro, telemetria ou chamada externa; respostas não devem revelar credenciais.

**RNF-002 — Consistência**

O backend é a autoridade da política; o frontend antecipa as mesmas mensagens e todos os pontos usam um único encerramento de sessão.

**Critérios de aceitação**

**CA-001 — Configuração ausente (RF-001, RNF-001)**

- Dado um ambiente de produção sem variáveis válidas
- Quando a aplicação inicia
- Então aborta antes de servir requisições com mensagem clara sem expor senha

**CA-002 — Primeiro acesso (RF-002)**

- Dado um administrador criado pela carga inicial com senha temporária
- Quando autentica
- Então só acessa troca obrigatória até concluí-la

**CA-003 — Troca própria (RF-003, RF-004)**

- Dado um usuário autenticado
- Quando informa senha atual correta e nova senha válida/confirmada
- Então a senha é alterada; entradas inválidas retornam mensagem específica

**CA-004 — Revogação (RF-005)**

- Dados tokens emitidos antes da mudança
- Quando a senha muda por qualquer fluxo
- Então todos são rejeitados e o usuário deve autenticar-se novamente

**CA-005 — Encerramento de sessão (RF-005, RNF-002)**

- Dada uma sessão ativa
- Quando o encerramento de sessão é acionado em qualquer tela
- Então cookies e dados de sessão somem, preferências não relacionadas permanecem e rotas privadas ficam inacessíveis

**Estratégia de validação**

xUnit para inicialização, política, troca e revogação; Vitest para formulário, encerramento de sessão e proteções de rota; Playwright para primeiro acesso, troca e nova autenticação.

**Dependências e riscos**

Requer alteração persistida para senha temporária e versão de sessão, com migração/reversão. A inicialização deve distinguir um banco já inicializado da configuração obrigatória para criação.

**Suposições**

- O admin inicial é o único usuário marcado para troca obrigatória pelo seed.
- Cookies atuais permanecem lado cliente nesta entrega.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Config ausente | Fail-fast claro | Confirmado | Impede ambiente inseguro/inoperável |
| Após troca | Revogar tudo e exigir nova autenticação | Confirmado | Exige controle de versão de sessão |
| Política | 15–64+, sem composição/truncamento | Confirmado | Contrato comum servidor/cliente |
| Senhas comuns | Lista de bloqueio local | Confirmado | Sem vazamento a terceiro |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/ciclo-vida-autenticacao-credenciais/prd.md).
---

<a id="prd-contratos-dados-usuario"></a>

## PRD: Cadastro e contratos de dados de usuário

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issues relacionadas: #216, #217, #218, #226

**Contexto e problema**

O cadastro envia cidade fixa `Indefinido`, rejeita cursos curtos legítimos e os DTOs representam `DataIngresso` como `DateTime` ou `string`. Isso produz dados artificiais, datas inválidas e tratamentos especiais no frontend.

**Objetivo e métricas de sucesso**

Estabelecer contrato previsível de usuário e cadastro. Sucesso: novos acadêmicos informam cidade real; `curso` aceita siglas de 2–100 caracteres; `DataIngresso` é data civil opcional ISO; campos equivalentes têm o mesmo tipo/formato em todos os endpoints afetados.

**Usuários e jornadas**

Novos mentores/mentorados concluem cadastro com dados reais; administradores e usuários consultam perfil/listagens sem datas inválidas ou formatos divergentes.

**Escopo**

**Incluído**

- Campo cidade no cadastro e validação backend/frontend.
- Curso livre normalizado com 2–100 caracteres.
- Padronização de DTOs, mapeamentos e interfaces frontend.
- Exibição `Não informado` para cidade legada `Indefinido` e data ausente.

**Fora de escopo**

- Catálogo/autocomplete de cursos.
- Inferência ou migração automática de cidades legadas.

**Requisitos funcionais**

**RF-001 — Cidade real**

Novo acadêmico deve informar uma cidade válida; o corpo da requisição não pode fabricar `Indefinido`.

**RF-002 — Curso flexível**

Curso deve ser texto livre com trim, mínimo 2 e máximo 100, aceitando siglas.

**RF-003 — Contrato consistente**

Campos compartilhados de usuário devem manter nomes, nulabilidade, enumerações e formatos equivalentes nos DTOs/endpoints.

**RF-004 — Data civil e legado**

`DataIngresso` deve ser opcional, serializada `YYYY-MM-DD` e exibida `pt-BR`; valores ausentes e cidade `Indefinido` aparecem como `Não informado`.

**Requisitos não funcionais**

**RNF-001 — Compatibilidade**

Mudanças de contrato devem ser documentadas e coordenadas com consumidores, sem converter ausência em dado falso.

**RNF-002 — Validação autoritativa**

Backend valida regras; frontend replica feedback imediato e acessível.

**Critérios de aceitação**

**CA-001 — Cadastro (RF-001, RF-002, RNF-002)**

- Dado um formulário acadêmico válido com cidade real e curso `ES`
- Quando o cadastro é enviado
- Então a API persiste os valores normalizados e não grava `Indefinido`

**CA-002 — Entradas inválidas (RF-001, RF-002)**

- Dada uma cidade vazia ou um curso fora de 2–100 após trim
- Quando a requisição chega diretamente à API
- Então é rejeitada com erros de campo compreensíveis

**CA-003 — Contratos e datas (RF-003, RF-004, RNF-001)**

- Dadas respostas de perfil, dependentes e responsáveis
- Quando seus campos equivalentes são comparados
- Então usam o mesmo contrato e data ISO ou `null`, exibida corretamente no cliente

**CA-004 — Legado preservado (RF-004)**

- Dado um registro existente com cidade `Indefinido` ou data ausente
- Quando é exibido
- Então aparece `Não informado` sem alterar automaticamente o banco

**Estratégia de validação**

Testes de contrato/mapeamento e serviço no backend; testes de esquema/formatação no frontend; E2E de cadastro e perfil.

**Dependências e riscos**

Depende da infraestrutura de testes de qualidade. Alterar `DateTime` para semântica de data civil pode exigir conversor e coordenação; respostas devem ser caracterizadas antes da mudança.

**Suposições**

- Cidade continua texto livre.
- `DataIngresso` não representa horário/fuso.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Curso | Texto livre 2–100 | Confirmado | Sem catálogo nesta entrega |
| Cidade legada | Preservar e exibir `Não informado` | Confirmado | Evita inventar dados |
| DataIngresso | Data civil ISO opcional | Confirmado | Contrato uniforme |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/contratos-dados-usuario/prd.md).
---

<a id="prd-documentacao-primeira-entrega"></a>

## PRD: Documentação da primeira entrega

- Status: proposto para implementação
- Responsável: Nathan Maciel
- Atualizado em: 2026-09-21
- Validação de descoberta: confirmada pelo usuário em 2026-09-21
- Prazo de referência: 30/09/2026, conforme as issues da entrega

**Contexto e problema**

Quatro issues abertas concentram lacunas documentais da primeira entrega: [#352 — arquitetura e dados](https://github.com/ifpebj-ti/lab-solos/issues/352), [#353 — execução e operação](https://github.com/ifpebj-ti/lab-solos/issues/353), [#355 — revisão da Wiki](https://github.com/ifpebj-ti/lab-solos/issues/355) e [#356 — gestão de credenciais](https://github.com/ifpebj-ti/lab-solos/issues/356).

Os relatos apontam ausência de uma visão consolidada de arquitetura e dados, instruções Docker desatualizadas, documentos de visão e segurança sem distinção suficiente entre histórico, estado atual e propostas, e necessidade de revisão reservada das credenciais. O resultado deve ser uma entrega integrada, com aceite e evidências separados por issue.

A Wiki será a fonte principal dos documentos. Os procedimentos operacionais existentes no repositório permanecerão nele, referenciados pela Wiki. Não será criada uma segunda coleção canônica em `docs/`.

**Evidências de contexto**

- Consulta das quatro issues abertas realizada em 21/09/2026.
- Repositório local inspecionado no commit `790ee6b`; a execução deverá registrar o commit efetivamente usado na revisão final.
- `docker-compose-dev.yml` e `docker-compose-prod.yml` definem ambientes distintos; produção utiliza proxy Caddy e imagens versionadas.
- `infra/oci/README.md` já descreve atualização por release, diagnóstico e limites do rollback.
- `backend/LabSolos-Server-DotNet8/Data/Migrations/README.md` já contém procedimentos para bancos novos, bancos legados e reversão.
- O índice local da Wiki contém documentos reutilizáveis e identifica Nathan Maciel na equipe colaboradora de 2026.2, preservando equipes anteriores. A publicação remota e a atualidade desse conteúdo deverão ser conferidas na execução.
- As especificações existentes em `.codex/docs/specs/` são material de referência, sem substituir a verificação do comportamento implementado.

**Objetivo e métricas de sucesso**

Permitir que avaliadores, desenvolvedores e operadores encontrem e confiram a documentação atual do LabOn e reproduzam sua execução em ambiente de teste.

O sucesso será medido por: quatro issues com todos os seus critérios atendidos e evidenciados; todos os entregáveis acessíveis pelo índice da Wiki; exemplos dos dois ambientes validados; roteiro de instalação de teste concluído; e confirmações reservadas necessárias registradas sem conteúdo sensível. Esses indicadores derivam dos critérios das issues, não de metas de desempenho novas.

**Usuários e jornadas**

- Avaliador: parte do índice da Wiki, encontra cada entregável e identifica versão, data e evidências da revisão.
- Desenvolvedor: consulta componentes, entidades e relacionamentos e consegue localizar as respectivas fontes no código.
- Operador: escolhe desenvolvimento ou produção, configura acesso com seus próprios segredos e segue execução, diagnóstico, atualização e recuperação.
- Responsável pela validação: Nathan verifica credenciais e Dependabot, mantendo os detalhes sensíveis em canal restrito.

**Escopo**

**Incluído**

- Arquitetura atual, DER e dicionário dos dados principais.
- Revisão do guia Docker e alinhamento com operação OCI e migrações.
- Revisão de visão, concorrência, ameaças, guia seguro e índice da Wiki.
- Exemplos sintéticos, procedimento de provisionamento e validação reservada de credenciais.
- Consolidação dos itens sobrepostos citados no Project 41, preservando referências e reaproveitando artefatos anteriores.
- Validação em instalação de teste e evidências individuais por issue.

**Fora de escopo**

- Novas funcionalidades, alterações de arquitetura, esquema de dados ou comportamento da aplicação.
- Reabertura de remediações de dependências já concluídas.
- Reformulação geral da Wiki ou migração de todo o acervo para o repositório.
- Divulgação de credenciais, identidades associadas a achados ou detalhes exploráveis.
- Execução automática de operações em produção, reescrita do histórico Git ou rotação de segredos como efeito da redação documental. Eventuais medidas operacionais cabem ao responsável e continuam sendo dependências do aceite da #356.

**Requisitos funcionais**

**RF-001 — Arquitetura atual (#352)**

A Wiki deve apresentar componentes, responsabilidades, integrações e comunicação entre cliente web, API, PostgreSQL, proxy e e-mail, com diagrama e principais decisões existentes. Deve identificar a versão ou commit analisado e distinguir propostas do que está implementado.

**RF-002 — Modelo de dados rastreável (#352)**

A documentação deve apresentar entidades, chaves, relacionamentos, cardinalidades e dicionário dos dados principais, coerentes com o `AppDbContext`, as configurações EF e o snapshot das migrações, com links para suas fontes. Artefatos anteriores devem ser procurados e reaproveitados quando válidos.

**RF-003 — Execução e configuração reproduzíveis (#353)**

O guia deve separar desenvolvimento e produção, selecionar explicitamente o Compose correspondente e explicar pré-requisitos, variáveis obrigatórias, URLs, portas, proxy, persistência, verificações de saúde e obtenção das imagens. Deve incluir `APP_DOMAIN`, `LABON_IMAGE_VERSION`, `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD` e requisitos de JWT e SMTP, usando exemplos fictícios.

**RF-004 — Operação e recuperação (#353)**

O operador deve encontrar procedimentos coerentes de atualização por release, diagnóstico, backup, restauração e encerramento, alinhados à documentação OCI e às migrações. O guia deve explicitar que rollback de imagens não reverte o banco e restringir comandos de limpeza ao projeto, informando antes da execução quando removem dados.

**RF-005 — Visão e concorrência atualizadas (#355)**

O documento de visão deve identificar equipe atual e data da revisão, preservando o histórico relevante. A análise de concorrência deve registrar fontes verificáveis e datas de consulta, diferenciar funcionalidades atuais de propostas e corrigir ou retirar afirmações sem sustentação.

**RF-006 — Segurança coerente com o estado atual (#355)**

A modelagem de ameaças deve refletir ativos, atores, fluxos e fronteiras de confiança atuais. O guia seguro deve refletir o processo vigente. Controles devem ser classificados como implementados, planejados ou não aplicáveis, com justificativa, responsáveis e evidências pertinentes. A conclusão sobre Dependabot depende da verificação de Nathan; não deve ser presumida a partir de relatos anteriores.

**RF-007 — Credenciais e provisionamento seguros (#356)**

Os materiais atuais de documentação e operação devem conter somente exemplos sintéticos de credenciais e instruções que permitam provisionar acesso sem compartilhar segredos. Nathan deve confirmar reservadamente a revisão e, quando necessária, a invalidação ou substituição de credenciais e sessões associadas. A evidência pública deve registrar somente a conclusão.

**RF-008 — Navegação e fechamento integrado (todas)**

O índice da Wiki deve disponibilizar todos os entregáveis, incluindo referências aos procedimentos mantidos no repositório. Cada issue deve ter correspondência entre critérios e evidências. Os rascunhos de arquitetura, classes, modelagem de dados e infraestrutura citados nas issues devem ser reconciliados com a entrega, preservando referências e evitando trabalho duplicado. Uma confirmação pendente não pode ser apresentada como aceite concluído.

**Requisitos não funcionais**

**RNF-001 — Confidencialidade**

Documentos, exemplos e evidências públicas não devem expor segredos reais, dados pessoais oriundos de testes ou detalhes sensíveis dos achados. A validação deve usar dados sintéticos e resultados sanitizados.

**RNF-002 — Consistência e rastreabilidade**

Documentos revisados devem informar a data de revisão e a referência de versão quando descrevem implementação. Divergências entre código, Wiki e operação devem ser resolvidas ou explicitamente registradas como pendência, sem afirmar capacidades não verificadas.

**RNF-003 — Clareza e acessibilidade documental**

A documentação deve ser escrita em português do Brasil, com títulos e links descritivos. Diagramas devem ter explicação textual suficiente para compreender componentes ou relacionamentos sem depender exclusivamente da imagem ou de cores.

**Critérios de aceitação**

**CA-001 — Arquitetura verificável (RF-001, RNF-002, RNF-003)**

- Dado o commit de referência e a implantação documentada,
- Quando o revisor consultar a arquitetura,
- Então encontrará os componentes, integrações, responsabilidades, decisões e fluxos atuais representados e explicados em texto, com referência de versão e propostas identificadas separadamente.

**CA-002 — Dados coerentes com as fontes (RF-002, RNF-002, RNF-003)**

- Dado o modelo EF e o snapshot do commit de referência,
- Quando o revisor conferir o DER e o dicionário,
- Então entidades, chaves, cardinalidades e relacionamentos corresponderão às fontes, com links rastreáveis e explicações textuais dos dados principais.

**CA-003 — Configuração dos dois ambientes (RF-003, RNF-001)**

- Dados os exemplos sintéticos completos de desenvolvimento e produção,
- Quando forem validados com `docker compose -f <arquivo> config`,
- Então ambos serão aceitos sem variáveis obrigatórias ausentes, selecionando `docker-compose-dev.yml` ou `docker-compose-prod.yml`, e o guia explicará todas as configurações exigidas, inclusive domínio, versão das imagens, administrador inicial, JWT e SMTP.

**CA-004 — Instalação de teste e diagnóstico (RF-003, RF-004)**

- Dado um ambiente de teste com os pré-requisitos informados e dados sintéticos,
- Quando uma pessoa seguir o roteiro do guia,
- Então conseguirá iniciar os serviços, acessar a aplicação, executar as verificações de diagnóstico e encerrar o ambiente, com evidências sanitizadas do percurso.

**CA-005 — Pré-requisitos ausentes e primeiro acesso (RF-003, RF-007)**

- Dada uma instalação nova sem usuários ou uma configuração com variável obrigatória ausente,
- Quando o operador consultar o guia antes de prosseguir,
- Então encontrará como provisionar o administrador inicial, configurar os valores faltantes e diagnosticar a falha, sem receber uma credencial compartilhada nem instruções para contornar autenticação; para bancos com usuários, encontrará o limite do provisionamento inicial.

**CA-006 — Recuperação e limites destrutivos (RF-004)**

- Dado um cenário de atualização, recuperação ou limpeza do ambiente de teste,
- Quando o operador seguir a documentação,
- Então encontrará procedimentos de backup e restauração, suas verificações, limites de reversão das migrações e imagens e comandos restritos ao projeto com aviso prévio de perda de dados, coerentes com OCI e migrações.

**CA-007 — Visão e comparação sustentadas (RF-005, RNF-002)**

- Dados os documentos de visão e concorrência revisados,
- Quando o avaliador conferir equipe, escopo e afirmações comparativas,
- Então encontrará equipe atual, histórico relevante, data de revisão, fontes e datas de consulta, sem funcionalidades futuras apresentadas como atuais nem afirmações sem sustentação.

**CA-008 — Ameaças e controles classificados (RF-006, RNF-002)**

- Dados os fluxos atuais e os documentos de segurança,
- Quando o revisor analisar ameaças e práticas seguras,
- Então encontrará ativos, atores, fronteiras de confiança e controles classificados com justificativas, responsáveis e evidências apropriadas, distinguindo implementação de planejamento.

**CA-009 — Confirmação do Dependabot (RF-006, RF-008)**

- Dada a revisão do Dependabot por Nathan,
- Quando sua conclusão for incorporada à entrega,
- Então a documentação registrará data e conclusão confirmada de ausência de vulnerabilidades; se houver divergência ou falta de confirmação, o aceite correspondente permanecerá pendente, sem reabrir automaticamente remediações já concluídas.

**CA-010 — Revisão reservada das credenciais (RF-007, RNF-001)**

- Dados os materiais atuais e a revisão reservada pelo responsável,
- Quando forem concluídas a substituição de exemplos reais e as medidas de invalidação consideradas necessárias,
- Então os materiais conterão apenas exemplos fictícios e instruções de provisionamento seguro, e a evidência pública registrará somente a conclusão, sem valores, identidades ou detalhes exploráveis.

**CA-011 — Ausência de confirmação não equivale a conclusão (RF-007, RF-008)**

- Dada a ausência de confirmação reservada ou de evidência da instalação de teste,
- Quando o progresso da entrega for registrado,
- Então os critérios afetados permanecerão pendentes e nenhuma issue será declarada concluída apenas pela atualização dos textos.

**CA-012 — Entrega navegável e sem duplicação (RF-008, RNF-002, RNF-003)**

- Dados os entregáveis revisados e os itens anteriores citados nas issues,
- Quando o avaliador percorrer o índice da Wiki e as evidências da entrega,
- Então todos os documentos serão alcançáveis por links funcionais e descritivos, os procedimentos do repositório estarão referenciados e cada critério das quatro issues terá evidência identificável, com registro do reaproveitamento ou da reconciliação dos itens sobrepostos.

**Plano integrado de entrega**

| Etapa | Resultado esperado | Dependências e condição de conclusão |
|---|---|---|
| 1. Inventário e revisão de credenciais | Identificar fontes, versões, artefatos reaproveitáveis e materiais que precisam de exemplos fictícios; iniciar revisão reservada com Nathan. | Registrar itens anteriores, inclusive referências à #30 e rascunhos do Project 41. Não transportar segredos para evidências. |
| 2. Arquitetura e dados | Consolidar documentação do estado atual e sua rastreabilidade. | Inventário; conferência de componentes e modelo implementado. |
| 3. Execução e operação | Atualizar guia e alinhar referências OCI e migrações; validar exemplos e roteiro de teste. | Inventário e configuração atual; ambiente de teste disponível. |
| 4. Visão, concorrência e segurança | Revisar documentos existentes, fontes e classificação dos controles. | Arquitetura e fluxos conferidos; verificação do Dependabot por Nathan. |
| 5. Integração e aceite | Atualizar índice, conferir links e consistência, reunir evidências por issue. | Etapas anteriores e confirmações reservadas concluídas; pendências impedem o aceite dos critérios afetados. |

As etapas compõem uma entrega única, sem eliminar a rastreabilidade das quatro issues. A revisão reservada pode prosseguir enquanto os documentos são preparados. Este plano não fixa estimativas individuais nem distribui tarefas técnicas antes da especificação.

**Estratégia de validação**

- Automatizar, quando viável, a conferência de links e referências, a validação dos exemplos Compose e a procura de padrões de credenciais nos materiais alterados. A procura automática é complementar e não substitui a revisão reservada.
- Conferir arquitetura e DER contra o código e a configuração do commit documentado, sem tomar funcionalidades descritas em PRDs anteriores como prova de implementação.
- Executar o roteiro em instalação isolada de teste, registrando versão, data, ambiente, inicialização, acesso, diagnóstico e encerramento. Exercitar backup e restauração com dados sintéticos para verificar o procedimento de recuperação.
- Revisar manualmente fontes da concorrência, equipe, classificação de controles e explicações textuais dos diagramas.
- Manter matriz de evidências por issue e critério, com resultados sanitizados. Nunca anexar a saída completa de configurações que possam conter segredos reais.
- Não exigir testes unitários novos para alterações apenas documentais; a validação se concentra na exatidão dos documentos e na reprodução dos procedimentos descritos.
- Não declarar estas validações executadas durante a elaboração deste PRD. Elas são condições da entrega posterior.

**Dependências e riscos**

- Nathan é o responsável confirmado pela revisão reservada de credenciais e pela confirmação do Dependabot; a atribuição não significa que essas verificações já aconteceram.
- São necessários acesso ao ambiente de teste, imagens e ferramentas compatíveis e meios de testar a configuração de e-mail sem usar segredos em evidências públicas.
- A Wiki é um repositório separado; alterações no repositório da aplicação não garantem publicação dos documentos na Wiki.
- Código ou implantação podem mudar durante a revisão. A referência final deve ser registrada e divergências posteriores reavaliadas.
- Backup/restauração e migrações têm consequências próprias; validar em ambiente isolado e explicitar limites documentados de reversão.
- Fontes externas indisponíveis ou contraditórias podem exigir revisão de afirmações na análise de concorrência.
- O prazo depende da disponibilidade das validações humanas e operacionais. A redação concluída não elimina essas dependências.

**Suposições**

- Suposição: os materiais locais da Wiki são uma base reutilizável; sua correspondência com a versão publicada será verificada durante a execução.
- Suposição: haverá ambiente de teste disponível para demonstrar os procedimentos antes do aceite.
- A equipe de 2026.2 consta no índice local da Wiki; sua consistência com o documento de visão deve ser conferida na revisão, sem deduzir novos integrantes do histórico de commits.

**Perguntas abertas**

Não há decisão de escopo bloqueante para este PRD após a confirmação do usuário. Permanecem pendências de execução: identificar o ambiente de teste e a versão final de referência; localizar artefatos anteriores; obter as conclusões reservadas de Nathan. Essas pendências deverão ser evidenciadas antes do aceite correspondente.

**Decisões da validação de descoberta**

Validação realizada na conversa com o usuário após a instalação de `grill-me` e sua dependência `grilling`, seguindo a orientação de uma decisão por vez da skill `create-prd`. O usuário confirmou expressamente o entendimento compartilhado antes da redação.

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Fonte principal | Manter documentos na Wiki e procedimentos operacionais existentes no repositório. | Usuário escolheu a opção 1. | Evita duplicar o acervo; a Wiki referencia os procedimentos. |
| Alternativa de organização | Tornar `docs/` a fonte principal com sincronização para a Wiki. | Não selecionada pelo usuário. | Não criar fluxo novo de sincronização para esta entrega. |
| Responsável pelas verificações reservadas | Nathan, conforme recomendação apresentada na conversa. | Usuário respondeu “siga o recomendado”. | Credenciais e Dependabot dependem de confirmação efetiva de Nathan. |
| Escopo conjunto e limites | Consolidar as quatro issues, testar o guia e manter evidências individuais, sem mudanças funcionais nem reabertura de remediações concluídas. | Usuário respondeu “confirmo”. | Autoriza a redação deste PRD com validação de descoberta confirmada. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/documentacao-primeira-entrega/prd.md).
---

<a id="prd-experiencia-erros-frontend"></a>

## PRD: Experiência de erros no frontend

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issue relacionada: #225

**Contexto e problema**

Telas e integrações exibem `Erro durante requisição` sem diferenciar validação, permissão, sessão, ausência, conflito, rede ou falha interna. O interceptor atual trata somente 401 e força navegação sem preservar contexto.

**Objetivo e métricas de sucesso**

Padronizar mensagens acionáveis e comportamento por classe de erro. Sucesso: fluxos migrados não exibem mensagem genérica isolada; 401 e 403 têm efeitos distintos; detalhes técnicos ficam fora da UI de produção e podem ser correlacionados em diagnóstico.

**Usuários e jornadas**

Usuário entende o problema e próximo passo; suporte distingue falha funcional de indisponibilidade sem expor dados sensíveis.

**Escopo**

**Incluído**

- Modelo comum para 400/401/403/404/409/5xx, tempo limite/rede e erro desconhecido.
- Mensagens contextualizadas por operação.
- Preservação segura da rota pretendida após 401.
- Migração das integrações/páginas com mensagens genéricas.

**Fora de escopo**

- Plataforma externa de observabilidade.
- Exibir rastreamento de pilha ou conteúdo técnico ao usuário.

**Requisitos funcionais**

**RF-001 — Normalização**

Respostas e falhas de rede devem virar um erro de aplicação tipado com categoria, mensagem segura e identificador quando disponível.

**RF-002 — Mensagem contextual**

Cada operação deve combinar categoria comum com contexto e ação sugerida, incluindo validações de campo.

**RF-003 — Sessão versus permissão**

401 deve limpar a sessão e ir à autenticação preservando uma rota segura; 403 mantém a sessão e informa falta de permissão.

**Requisitos não funcionais**

**RNF-001 — Privacidade**

A interface e os registros de produção não devem expor token, senha, rastreamento de pilha ou resposta sensível.

**RNF-002 — Consistência e acessibilidade**

Mensagens devem usar componente acessível comum e vocabulário estável.

**Critérios de aceitação**

**CA-001 — Categorias (RF-001, RF-002)**

- Dadas respostas 400, 403, 404, 409, 500 e uma falha de rede
- Quando uma operação migrada falha
- Então a mensagem identifica contexto e próximo passo sem detalhes sensíveis

**CA-002 — 401 (RF-003, RNF-001)**

- Dada uma sessão expirada em rota privada
- Quando a API retorna 401
- Então a sessão é limpa, a tela de autenticação é aberta e a rota segura pode ser retomada após autenticação

**CA-003 — 403 (RF-003)**

- Dada uma sessão válida sem permissão
- Quando a API retorna 403
- Então a sessão permanece e o usuário recebe aviso de autorização

**CA-004 — Acessibilidade (RNF-002)**

- Dada uma mensagem exibida
- Quando tecnologia assistiva observa a página
- Então o feedback é anunciado e pode ser associado à ação/campo

**Estratégia de validação**

Vitest para normalizador/interceptor e estados de página; MSW para respostas; Playwright para 401/403 e retorno pós-autenticação.

**Dependências e riscos**

Depende de encerramento de sessão centralizado e infraestrutura de testes do frontend. As APIs hoje retornam textos heterogêneos; compatibilizar sem exigir migração simultânea de todos os endpoints.

**Suposições**

- A rota pretendida só é guardada se interna e autorizável.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| 401/403 | 401 encerra; 403 preserva sessão | Confirmado | Evita logoff por autorização |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/experiencia-erros-frontend/prd.md).
---

<a id="prd-frontend-responsivo"></a>

## PRD: Frontend responsivo

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issues relacionadas: #229, #230, #231

**Contexto e problema**

O cadastro usa `w-[750px]` e grade fixo; tabelas globais usam flex horizontal e larguras inline. Em mobile, listagens como produtos ultrapassam o viewport e exigem rolagem lateral.

**Objetivo e métricas de sucesso**

Eliminar overflow horizontal normal entre 320 px e desktop e criar padrão reutilizável: cards abaixo de `md`, tabela/lista a partir de `md`. Cadastro e ações devem permanecer legíveis, operáveis por teclado e sem regressão desktop.

**Usuários e jornadas**

Usuários em celular cadastram conta, consultam produtos e acionam linhas; usuários desktop mantêm densidade e navegação atuais.

**Escopo**

**Incluído**

- Primitivas globais Header/Item/ItemClickable/ItemOnly/TableItemWithActions e variantes usadas.
- Busca/listagem de produtos e cadastro de conta.
- Estados vazio, carregamento, conteúdo longo e ações em 320/375/768/desktop.

**Fora de escopo**

- Redesign visual de módulos não consumidores das primitivas.
- Aplicativo nativo.

**Requisitos funcionais**

**RF-001 — Padrão adaptativo**

Listagens devem renderizar cards rotulados abaixo de `md` e modo tabular a partir de `md`, preservando dados prioritários e ações.

**RF-002 — Cadastro adaptativo**

O formulário deve usar largura fluida, uma coluna em telas pequenas e duas quando houver espaço.

**RF-003 — Migração de consumidores**

Busca de produtos e consumidores globais afetados devem adotar a primitiva sem correções pontuais incompatíveis.

**Requisitos não funcionais**

**RNF-001 — Viewport e acessibilidade**

Não deve haver scroll horizontal da página em 320 px; foco, ordem de leitura, nomes de ações e contraste permanecem acessíveis.

**RNF-002 — Compatibilidade desktop**

Desktop/tablet preservam conteúdo, ações e densidade funcional.

**Critérios de aceitação**

**CA-001 — Cards mobile (RF-001, RNF-001)**

- Dado um viewport abaixo de `md` e conteúdo longo
- Quando uma listagem é exibida
- Então cada registro aparece como card rotulado, ações são alcançáveis e a página não transborda horizontalmente

**CA-002 — Cadastro mobile (RF-002, RNF-001)**

- Dado um viewport de 320 px
- Quando a conta é preenchida
- Então campos e botões cabem em uma coluna sem corte ou scroll lateral

**CA-003 — Desktop (RF-001, RF-003, RNF-002)**

- Dado um viewport a partir de `md`
- Quando listagens e cadastro são usados
- Então o modo tabular/grade mantém todos os dados e ações

**Estratégia de validação**

Vitest/RTL para variantes e acessibilidade; Playwright em viewports 320, 375, 768 e desktop, incluindo overflow e interações.

**Dependências e riscos**

Depende da infraestrutura de testes do frontend. Variantes de tabela têm funções de retorno distintas; migrar por consumidor e caracterizar ações antes de consolidar.

**Suposições**

- Breakpoint `md` do Tailwind permanece o divisor.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Estratégia mobile | Cards abaixo de `md` | Confirmado | Remove overflow com rótulos explícitos |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/frontend-responsivo/prd.md).
---

<a id="prd-fundacao-qualidade-testes"></a>

## PRD: Fundação de qualidade e testes críticos

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issues relacionadas: #227, #237

**Contexto e problema**

Os fluxos críticos têm cobertura insuficiente e os sinais de manutenibilidade/confiabilidade não possuem linha de base reproduzível. Hoje há quatro testes xUnit, um deles falha, `backend/backend.sln` não inclui `Tests.csproj`, o frontend não possui executor de testes e o lint de `src` reporta 21.845 avisos.

**Objetivo e métricas de sucesso**

Criar validações pré-merge reproduzíveis e uma pirâmide mínima de testes. Sucesso: 100% das validações definidas executam em PR para `develop`; fluxos críticos selecionados têm casos positivos e negativos; achados altos da linha de base são corrigidos ou bloqueiam merge; médios/baixos viram uma lista de pendências rastreável.

**Usuários e jornadas**

Mantenedores executam validações localmente e em CI; usuários finais ganham proteção contra regressões em autenticação, cadastro/aprovação, senha e empréstimos.

**Escopo**

**Incluído**

- Corrigir/estabilizar a infraestrutura de testes xUnit e incluí-la na solução.
- Adicionar Vitest/Testing Library e Playwright.
- Criar linha de base por módulo para maintainability/reliability e corrigir achados altos.
- Adicionar CI pré-merge para `develop`.

**Fora de escopo**

- Zerar todos os avisos históricos em um único ciclo.
- Cobertura integral do produto ou refatorações sem achado mensurável.

**Requisitos funcionais**

**RF-001 — Suíte crítica reproduzível**

O time deve executar testes automatizados de sucesso e erro para autenticação, cadastro/aprovação, recuperação/troca de senha e empréstimos.

**RF-002 — Linha de base acionável**

O repositório deve produzir um inventário por módulo/severidade, corrigir achados altos e registrar uma lista de pendências para os demais.

**RF-003 — Validação pré-merge**

PRs para `develop` devem executar lint, compilação e testes afetados antes do merge.

**Requisitos não funcionais**

**RNF-001 — Reprodutibilidade**

Os comandos locais e de CI devem usar versões fixadas em manifestos/arquivos de bloqueio e produzir o mesmo resultado.

**RNF-002 — Tempo e diagnóstico**

Falhas devem identificar suíte e cenário; jobs independentes devem executar em paralelo quando não compartilham estado.

**Critérios de aceitação**

**CA-001 — Fluxos críticos (RF-001)**

- Dado um checkout limpo
- Quando as suítes xUnit, Vitest e Playwright são executadas
- Então os cenários críticos definidos apresentam resultados determinísticos e falhas acionáveis

**CA-002 — Qualidade priorizada (RF-002, RNF-002)**

- Dada a linha de base coletada
- Quando os achados são classificados
- Então todos os altos são corrigidos ou explicitamente bloqueiam a conclusão, e os médios/baixos possuem uma lista de pendências

**CA-003 — Proteção de develop (RF-003, RNF-001)**

- Dado um PR destinado a `develop`
- Quando código afetado é enviado
- Então as validações relevantes executam antes da possibilidade de merge

**Estratégia de validação**

Caracterizar primeiro os quatro testes existentes e a linha de base do lint; observar RED nos novos cenários, GREEN pela menor mudança e REFACTOR com as mesmas suítes. Validar o fluxo de trabalho por lint/sintaxe e PR de teste.

**Dependências e riscos**

Depende de ambiente E2E isolado e dados determinísticos. O volume de avisos pode esconder sinais reais; a validação deve impedir novas violações enquanto a lista de pendências histórica é reduzida.

**Suposições**

- Playwright cobrirá somente essenciais crítico neste ciclo.
- Achados altos serão definidos pela ferramenta escolhida e evidência reproduzível.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Alcance de #237 | Linha de base + altos; lista de pendências para os demais | Confirmado | Evita refatoração global não verificável |
| Pirâmide | xUnit + Vitest/RTL + Playwright essenciais | Confirmado | Exige infraestrutura de testes frontend/E2E |
| CI | Validar PR para `develop`; entrega em `main` | Confirmado | Separa CI de lançamento |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/fundacao-qualidade-testes/prd.md).
---

<a id="prd-manual-usuario"></a>

## PRD: Manual de uso do LabOn

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issue relacionada: #220

**Contexto e problema**

Não há manual funcional suficiente para novos administradores, mentores e mentorados; integração inicial, homologação e suporte dependem de orientação informal.

**Objetivo e métricas de sucesso**

Permitir que uma pessoa nova execute os principais fluxos apenas com a documentação. A fonte deve ser revisada em `docs/manual/` e publicada na Wiki, cobrindo três perfis, acesso, cadastro/aprovação, senha, solicitações/empréstimos e configuração inicial.

**Usuários e jornadas**

Administrador configura e opera; mentor gerencia vínculos e empréstimos; mentorado consulta e acompanha; suporte aponta seções estáveis.

**Escopo**

**Incluído**

- Visão geral, perfis/permissões, primeiro acesso, autenticação, cadastro/aprovação, senhas e operações por perfil.
- Capturas sem dados pessoais/segredos e texto alternativo.
- Fonte no repositório e publicação/sincronização na Wiki.

**Fora de escopo**

- Documentação interna de arquitetura/API.
- Descrever recursos ocultos ou ainda não entregues.

**Requisitos funcionais**

**RF-001 — Manual por jornada**

O manual deve cobrir pré-requisitos, passos, resultado esperado, erros comuns e saída segura para cada jornada principal.

**RF-002 — Perfis e permissões**

Cada seção deve indicar quem pode executar a ação e quais opções aparecem.

**RF-003 — Publicação rastreável**

A fonte versionada deve ser publicável na Wiki sem divergência silenciosa.

**Requisitos não funcionais**

**RNF-001 — Acessibilidade e privacidade**

Imagens têm texto alternativo e não exibem credenciais/dados pessoais; linguagem é clara e navegável.

**RNF-002 — Manutenibilidade**

Links e instruções devem ser verificáveis; versão/data e responsável de revisão ficam visíveis.

**Critérios de aceitação**

**CA-001 — Autonomia (RF-001, RF-002)**

- Dado um usuário novo de qualquer perfil
- Quando segue o manual
- Então conclui as operações principais sem orientação informal

**CA-002 — Conteúdo seguro (RNF-001)**

- Dada uma revisão das páginas e imagens
- Quando privacidade/acessibilidade são auditadas
- Então não há segredo/PII e toda imagem informativa possui alternativa textual

**CA-003 — Fonte e Wiki (RF-003, RNF-002)**

- Dada uma mudança aprovada em `docs/manual/`
- Quando o processo de publicação executa
- Então a Wiki reflete a mesma versão e links passam na verificação

**Estratégia de validação**

Checklist por jornada/perfil, link checker e teste de tarefa com pessoa sem contexto; comparação entre fonte e Wiki após publicação.

**Dependências e riscos**

Deve ser finalizado depois dos slugs que alteram UX/autenticação/contratos. Publicar Wiki exige permissão externa e não ocorre automaticamente neste plano.

**Suposições**

- A Wiki continuará habilitada.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Fonte | `docs/manual/` + publicação na Wiki | Confirmado | Revisão junto ao produto |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/manual-usuario/prd.md).
---

<a id="prd-modernizacao-esteira-conteineres"></a>

## PRD: Modernização da esteira de contêineres

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issues relacionadas: #234, #235, #238

**Contexto e problema**

Os fluxos de trabalho de frontend/backend rodam após um PR fechado em `main`, usam Docker Scout com autenticação no Docker Hub, fazem uma implantação indesejada na Azure e publicam somente uma arquitetura.

**Objetivo e métricas de sucesso**

Separar validação de entrega, remover Azure/Scout/Docker Hub e publicar no GHCR manifestos `linux/amd64` + `linux/arm64`. Sucesso: ambas as plataformas constam nas tags versionada e `latest`; Trivy bloqueia risco corrigível definido; não restam etapas ou referências operacionais obsoletas.

**Usuários e jornadas**

Mantenedores recebem retorno pré-merge; operadores consomem a mesma tag em AMD64 ou ARM64; a equipe de segurança consulta registros e SARIF.

**Escopo**

**Incluído**

- CI em PR para `develop` e entrega em merge para `main`/dispatch autorizado.
- Buildx/QEMU, manifestos multi-arch e push GHCR.
- Trivy com registro e SARIF.
- Remoção de Azure Container Apps, Docker Scout e autenticação no Docker Hub exclusiva da varredura.

**Fora de escopo**

- Novo provedor de implantação.
- Plataformas além de `linux/amd64` e `linux/arm64`.

**Requisitos funcionais**

**RF-001 — Entrega multi-arch**

Frontend e backend devem publicar manifestos únicos para AMD64/ARM64 nas tags versionada e `latest`.

**RF-002 — Varredura com Trivy**

A esteira deve exibir relatório, publicar SARIF e falhar para `CRITICAL` ou `HIGH` com correção disponível.

**RF-003 — Remover integrações obsoletas**

Os fluxos de trabalho não devem autenticar/implantar na Azure nem depender do Docker Hub/Scout para varredura.

**RF-004 — Separar CI e lançamento**

PRs para `develop` validam; publicação/lançamento ocorre em promoção para `main` ou dispatch autorizado.

**Requisitos não funcionais**

**RNF-001 — Compatibilidade de tags**

Consumidores atuais de tags GHCR devem continuar funcionando sem escolher sufixo de arquitetura.

**RNF-002 — Menor privilégio**

Cada trabalho deve declarar somente as permissões necessárias e não expor segredos em registros.

**Critérios de aceitação**

**CA-001 — Manifesto (RF-001, RNF-001)**

- Dada uma entrega concluída
- Quando o manifesto GHCR é inspecionado
- Então contém exatamente `linux/amd64` e `linux/arm64` nas duas imagens e tags esperadas

**CA-002 — Política Trivy (RF-002)**

- Dada uma imagem com vulnerabilidade bloqueante corrigível
- Quando o varredura executa
- Então o job falha, mostra relatório e publica SARIF

**CA-003 — Limpeza (RF-003, RNF-002)**

- Dados os fluxos de trabalho atualizados
- Quando são auditados
- Então não há ações/segredos referenciados de Azure, Docker Scout ou autenticação no Docker Hub da varredura

**CA-004 — Eventos (RF-004)**

- Dado um PR para `develop` e uma promoção para `main`
- Quando cada evento ocorre
- Então o primeiro apenas valida e o segundo pode publicar/lançamento

**Estratégia de validação**

Lint de YAML/actions, compilação local por plataforma quando disponível, inspeção com `docker buildx imagetools inspect` e cenário controlado para política Trivy.

**Dependências e riscos**

Depende das validações do slug de qualidade. ARM pode falhar por artefato nativo; `latest` só deve avançar após todas as plataformas e varreduras passarem.

**Suposições**

- GHCR permanece registry oficial.
- Secrets obsoletos nas configurações do GitHub serão removidos manualmente após confirmar ausência de consumidores.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Tags ARM | Manifesto único AMD64/ARM64 | Confirmado | Mantém compatibilidade |
| Varredura | Registro + SARIF; bloquear alto/crítico corrigível | Confirmado | Diagnóstico e validação |
| Eventos | CI em `develop`, lançamento em `main` | Confirmado | Proteção pré-merge |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/modernizacao-esteira-conteineres/prd.md).
---

<a id="prd-navegacao-pos-autenticacao"></a>

## PRD: Navegação e experiência pós-autenticação

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issues relacionadas: #219, #221, #222, #223

**Contexto e problema**

A tela comum pós-autenticação usa conteúdo visual sem propósito claro; jornadas por perfil não priorizam ações; a tela de histórico de solicitação falha; ações “Voltar” podem encerrar a sessão ou levar a um destino incorreto.

**Objetivo e métricas de sucesso**

Dar a cada perfil uma entrada operacional e navegação determinística. Sucesso: nenhuma ação de retorno limpa sessão; histórico administrativo carrega ou mostra erro contextual; home não contém carrossel; atalhos exibidos respeitam permissões.

**Usuários e jornadas**

Administrador acessa gestão/aprovações/históricos; mentor acessa turma, solicitações e empréstimos; mentorado acessa busca, histórico e perfil.

**Escopo**

**Incluído**

- Homes por perfil com atalhos funcionais.
- Remoção do carrossel.
- Correção do histórico de solicitação administrativo.
- Rotas-pai explícitas para voltar, inclusive acesso direto/refresh.

**Fora de escopo**

- Novos módulos de negócio ou dashboard analítico.

**Requisitos funcionais**

**RF-001 — Home por perfil**

Após a autenticação, cada perfil deve ver somente atalhos autorizados e funcionais, sem carrossel decorativo.

**RF-002 — Histórico administrativo**

A jornada de histórico deve chamar contrato válido, tratar vazio/erro e manter autenticação.

**RF-003 — Retorno determinístico**

Cada ação “Voltar” deve apontar para a rota-pai explícita do módulo/perfil e nunca encerrar a sessão.

**Requisitos não funcionais**

**RNF-001 — Autorização**

Atalhos e rotas devem respeitar as mesmas permissões no frontend e API; ocultação não substitui autorização.

**RNF-002 — Previsibilidade**

Acesso direto, refresh e retorno devem produzir o mesmo destino seguro.

**Critérios de aceitação**

**CA-001 — Entrada por perfil (RF-001, RNF-001)**

- Dado um usuário autenticado em um dos três perfis
- Quando entra na home
- Então vê apenas ações operacionais autorizadas e nenhum carrossel

**CA-002 — Histórico (RF-002)**

- Dado um administrador autorizado
- Quando abre histórico de solicitação
- Então dados ou estado vazio carregam sem erro genérico e a sessão permanece ativa

**CA-003 — Voltar (RF-003, RNF-002)**

- Dada uma tela autenticada aberta por link direto ou navegação interna
- Quando “Voltar” é acionado
- Então navega para a rota-pai definida sem remover credenciais

**Estratégia de validação**

Caracterização de rotas e integrações; Vitest para mapas por perfil e botões; Playwright para autenticação, acesso direto, histórico e retorno.

**Dependências e riscos**

Depende do encerramento de sessão centralizado e do tratamento de erros. A rota `mentor/history/mentee` atualmente aponta para `LoanCreation`, indicando possível configuração incorreta a caracterizar.

**Suposições**

- Os atalhos usam apenas rotas já funcionais.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Home | Remover carrossel e priorizar ações por perfil | Confirmado | UX funcional |
| Voltar | Rota-pai explícita | Confirmado | Não depende do histórico do navegador |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/navegacao-pos-autenticacao/prd.md).
---

<a id="prd-protecao-acesso-autenticacao"></a>

## PRD: Proteção de acesso, autenticação e frontend

- Status: pronto para especificação técnica
- Responsável: não definido
- Atualizado em: 2026-10-13
- Validação de descoberta: confirmada pelo usuário em 2026-10-13
- Repositório: `ifpebj-ti/lab-solos`
- Issues relacionadas: #436, #437, #438, #439 e #440
- Recorte: todas as cinco issues abertas retornadas pelo GitHub na consulta de 2026-10-13; comentários consultados, sem decisões adicionais.

**Contexto e problema**

O LabOn gerencia insumos de laboratório com jornadas de Administrador, Mentor e Mentorado. Autenticar uma sessão não garante que seu titular possa consultar ou modificar qualquer usuário. Além dessa lacuna de autorização, login e recuperação de senha carecem de controles de abuso, e as respostas do frontend e da API precisam restringir recursos e origens conforme o ambiente.

Este PRD consolida o resultado esperado das cinco issues abertas. Sua criação não corrige o código nem comprova remediação em produção. O encerramento das issues depende da implementação e das evidências previstas neste documento.

**Fontes e rastreabilidade**

| Issue | Problema registrado | Prioridade registrada | Requisitos | Critérios |
|---|---|---|---|---|
| [#436 — Autorização por recurso](https://github.com/ifpebj-ti/lab-solos/issues/436) | Leitura e alteração de perfis alheios; listagens e consultas de dependentes sem verificação suficiente do vínculo | Alta | RF-001 a RF-004, RNF-001, RNF-004 | CA-001 a CA-008, CA-026, CA-027 |
| [#437 — Limitação no login](https://github.com/ifpebj-ti/lab-solos/issues/437) | Automatização de tentativas de senha sem limitação implementada | Alta | RF-005, RF-006, RNF-001 a RNF-004 | CA-009 a CA-013, CA-025 a CA-027 |
| [#438 — Proteção da recuperação](https://github.com/ifpebj-ti/lab-solos/issues/438) | Emissão repetida de e-mails e substituição de códigos; tentativas automatizadas de validação | Média | RF-007 a RF-009, RNF-001 a RNF-004 | CA-014 a CA-019, CA-025 a CA-027 |
| [#439 — CSP](https://github.com/ifpebj-ti/lab-solos/issues/439) | Ausência da política no HTML de produção | Média | RF-010, RNF-004, RNF-005 | CA-020, CA-021, CA-026 a CA-028 |
| [#440 — CORS](https://github.com/ifpebj-ti/lab-solos/issues/440) | Política permissiva para qualquer origem, método e cabeçalho | Baixa; defesa em profundidade | RF-011, RNF-004, RNF-005 | CA-022 a CA-024, CA-026, CA-027 |

As issues referenciam o commit `8497a95716cf0c00cbf9b3ef9371c2a845c26856` e verificações de 07/10/2026. A revisão local confirma os pontos relevantes, mas não foi executada reprodução autenticada nem teste de carga em produção nesta descoberta. Não há comprovação de comprometimento completo de conta, XSS, extração de JWT via CORS ou diferença explorável de tempo na recuperação. A ausência de CSP e o CORS permissivo são lacunas de defesa em profundidade.

**Evidências locais de contexto**

- `README.md`, `CONTRIBUTING.md` e `docs/manual/`: jornadas, perfis e critérios de entrega existentes.
- `backend/LabSolos-Server-DotNet8/Controllers/UsuariosController.cs`: consultas por ID/tipo e alteração de perfil com autorização genérica; consultas de dependentes e empréstimos recebem IDs do cliente. A aprovação/rejeição de dependentes já verifica identidade e vínculo e deve ser preservada.
- `backend/LabSolos-Server-DotNet8/DTOs/Usuarios/UsuarioDTOPatchRequest.cs`: campos nome, e-mail, telefone e status.
- `backend/LabSolos-Server-DotNet8/Controllers/AuthController.cs` e `Program.cs`: ausência do controle de tentativas no login e CORS permissivo.
- `backend/LabSolos-Server-DotNet8/Controllers/EmailController.cs` e `Services/Security/CredentialService.cs`: aliases de recuperação convergem para os mesmos fluxos; solicitação retorna 202 neutro; códigos duram 15 minutos, são consumidos após uso e a redefinição revoga sessões anteriores.
- `Caddyfile`, `docker-compose-prod.yml`, `.env.prod.example`: frontend e API publicados no mesmo domínio, com `/api/` reservado à API; ausência de CSP no proxy versionado.
- `frontend/index.html`, `frontend/src/index.css` e `frontend/src/services/BaseApi.tsx`: configuração pública em `env.js`, recursos locais e endereço de API configurável. Este levantamento inicial não substitui o inventário completo dos recursos efetivamente usados.
- Históricos de mentorados consultados por Mentor e Administrador dependem de leitura legítima de perfis alheios. Bloquear todos os acessos entre usuários quebraria essas jornadas.
- PRDs existentes em `../ciclo-vida-autenticacao-credenciais/prd.md` e `../contratos-dados-usuario/prd.md`: preservar política de senha, troca obrigatória, revogação e semântica dos dados de usuário.

**Objetivo e métricas de sucesso**

Concluir o escopo das cinco issues com acesso a dados pessoais limitado à finalidade autorizada, tentativas automatizadas sujeitas aos limites aprovados e políticas de navegador compatíveis com as jornadas legítimas.

As medidas abaixo são critérios de conclusão do produto, não resultados já obtidos:

| Medida | Condição de sucesso | Evidência |
|---|---|---|
| Cobertura do recorte | 5 de 5 issues ligadas a requisitos e cenários aprovados | Matriz de rastreabilidade e evidências por issue |
| Autorização | Todos os acessos proibidos da matriz negados; nenhuma mutação por requisição negada; todos os acessos autorizados preservados | Testes com dois mentorados, dois mentores e administrador; comparação do estado antes/depois |
| Limites | Nenhuma tentativa além da cota admitida durante sua janela; nenhuma emissão durante o intervalo mínimo; aliases sem cota adicional | Testes com tempo controlado, concorrência e transporte de e-mail simulado |
| Recuperação legítima | Código vigente preservado após solicitação limitada; uso único, expiração e revogação mantidos | Testes de recuperação e nova autenticação |
| CSP | HTML da raiz e das rotas SPA com política em aplicação; cenários legítimos sem bloqueio inesperado; recurso não permitido bloqueado | Cabeçalhos efetivos e validação no navegador após publicação |
| CORS | Nenhuma autorização CORS para origem externa em produção; desenvolvimento aceita apenas as origens configuradas | Preflight, respostas efetivas e chamadas legítimas por ambiente |
| Regressão | Todos os cenários de produto descritos neste PRD aprovados | Resultados automatizados e demonstração das jornadas |

Não foram definidos objetivos numéricos de latência, retenção de registros ou disponibilidade novos. Diferenças de tempo e impacto operacional devem ser medidos durante a especificação e a validação; um risco demonstrado exige tratamento, não uma declaração de segurança sem evidência.

**Usuários e jornadas**

- **Administrador:** consulta usuários, acompanha turmas e empréstimos, gerencia contatos e status dentro das permissões administrativas existentes.
- **Mentor:** consulta o próprio perfil e acompanha somente mentorados vinculados, incluindo seus históricos de empréstimos; não altera contatos desses mentorados.
- **Mentorado:** consulta e edita o próprio perfil e acompanha os próprios empréstimos. O resumo do responsável já permitido na jornada permanece disponível, sem conceder acesso ao perfil completo do responsável.
- **Usuário sem sessão:** autentica ou solicita recuperação, recebe resposta neutra e pode concluir a redefinição com código válido, respeitando limites temporários.
- **Operador:** configura limites e origens por ambiente, verifica controles e registra evidências sem publicar credenciais ou dados pessoais.

**Escopo**

**Incluído**

- Autorização por titularidade, papel e vínculo nas consultas e alterações de usuários e nas consultas relacionadas apontadas pela #436.
- Minimização dos dados retornados para acompanhamento e proteção da troca do próprio e-mail.
- Limites combinados por IP e identificador normalizado no login, emissão de recuperação e validação de códigos, incluindo aliases legados.
- Respostas neutras, espera temporária compreensível, expiração, uso único e preservação dos contratos seguros existentes.
- CSP efetiva no frontend de produção e CORS específico por ambiente.
- Documentação de operação, testes e evidências de implantação para as cinco issues.

**Fora de escopo**

- MFA, SSO, CAPTCHA obrigatório, novo sistema de papéis ou painel geral de sessões.
- Substituição de IDs sequenciais como solução de autorização.
- Migração do mecanismo de armazenamento de sessão ou remoção de `env.js` contendo configuração pública.
- Confirmação de titularidade do novo e-mail por um novo fluxo de mensagens; a proteção aprovada nesta entrega é a confirmação da senha atual para alteração própria.
- Reformulação visual geral, novas funcionalidades de estoque ou mudança da política de senha já aprovada.
- Auditoria completa de endpoints e infraestrutura além do necessário às cinco issues; novos achados devem ser registrados separadamente.
- Implementação, commits, publicação ou encerramento de issues como parte da criação deste PRD.

**Requisitos funcionais**

**RF-001 — Autorizar consultas individuais por recurso**

Antes de retornar dados de um perfil, verificar a identidade autenticada, o papel e o vínculo que autorizam a finalidade da consulta. IDs enviados pelo cliente não comprovam titularidade ou vínculo.

| Solicitante | Próprio perfil | Perfil de outro usuário | Dados de acompanhamento |
|---|---|---|---|
| Administrador | Permitido | Permitido para gestão | Permitidos na gestão existente |
| Mentor | Permitido | Somente projeção necessária de mentorado vinculado | Somente dos seus mentorados vinculados |
| Mentorado | Permitido | Perfil completo negado | Somente próprios; resumo já autorizado do responsável preservado |
| Sem autenticação | Negado | Negado | Negado |

Outros papéis não recebem novas permissões implicitamente. Troca obrigatória de senha e demais restrições de sessão existentes continuam exigidas.

**RF-002 — Restringir listagens e consultas relacionadas**

Listagens de usuários por tipo destinadas à gestão são exclusivas de Administrador. Consultas de dependentes, aprovações pendentes e empréstimos por responsável devem limitar-se ao próprio responsável autenticado e aos seus vínculos; Administrador mantém a gestão autorizada. A consulta de acompanhamento deve retornar apenas dados necessários à jornada, e lista autorizada sem registros deve retornar um resultado vazio válido.

**RF-003 — Autorizar mutações e proteger o e-mail**

Nome e telefone podem ser alterados pelo titular ou por Administrador autorizado. A alteração do próprio e-mail exige confirmação da senha atual correta antes de persistir a mudança. Administrador mantém a alteração de terceiros para gestão conforme permissões existentes. Mentor não pode alterar nome, e-mail ou telefone de mentorado vinculado. Alteração de status permanece exclusiva de Administrador. Requisição com algum campo sem autorização deve ser negada integralmente, sem alteração parcial.

Senha atual não deve integrar respostas, registros ou dados persistidos de perfil. Validações existentes, como unicidade do e-mail, continuam aplicáveis; falha não pode deixar dados parcialmente alterados. A recuperação passa a utilizar o e-mail atualizado somente após a alteração autorizada.

**RF-004 — Respostas de acesso consistentes**

Ausência ou invalidade de sessão retorna 401. Para sessão válida, um recurso individual inacessível retorna 404 com o mesmo conteúdo público de um recurso inexistente. Operações ou listagens restritas por papel retornam 403, sem dados de terceiros. A interface oferece retorno à área autorizada e não representa falha de permissão como lista vazia bem-sucedida.

**RF-005 — Limitar tentativas de login**

Aplicar cotas combinadas, configuráveis por ambiente, a identificadores normalizados existentes e inexistentes e a IPs. Valores iniciais aprovados:

| Dimensão | Cota de falhas | Janela |
|---|---|---|
| Identificador normalizado | 5 | 15 minutos |
| IP | 30 | 15 minutos |

Ao atingir uma cota, tentativas seguintes que dependem dessa cota são recusadas até sua renovação; o sistema não deve executar uma verificação adicional de senha para permitir contorno. Trocar IP não renova a cota do identificador; trocar identificador não renova a cota do IP. Valores inválidos não podem desativar silenciosamente a proteção. O limite gera espera temporária e não desativa a conta nem exige desbloqueio administrativo. Sucesso não pode apagar a cota compartilhada de um IP e liberar abuso contra outros identificadores.

**RF-006 — Comunicar limitação sem revelar contas**

Login limitado retorna 429 e `Retry-After` coerente com a próxima tentativa admitida. Credenciais inválidas continuam com resposta genérica, sem distinguir conta inexistente de senha incorreta. A interface informa a espera de forma acessível e permite tentar novamente quando elegível, sem repetição automática de solicitações limitadas.

**RF-007 — Limitar emissões de recuperação**

Aplicar conjuntamente as seguintes políticas iniciais configuráveis, independentemente de a conta existir ou estar habilitada:

| Dimensão | Limite | Período |
|---|---|---|
| Destinatário normalizado | Intervalo mínimo entre emissões admitidas | 60 segundos |
| Destinatário normalizado | Até 3 solicitações admitidas | 1 hora |
| IP | Até 20 solicitações admitidas | 1 hora |

`request-password-reset` e `solicitar-redefinicao` compartilham cotas e intervalo mínimo. Solicitação limitada não gera e-mail, não substitui o código vigente e não prolonga a espera a cada repetição. Conta inexistente ou inativa nunca recebe e-mail. Solicitação continua retornando 202 com mensagem neutra, inclusive quando limitada; o estado público da resposta não indica existência, elegibilidade ou envio. Cotas públicas devem ser consumidas por solicitações admitidas também para destinatários inexistentes ou inativos.

**RF-008 — Limitar validação dos códigos de recuperação**

`reset-password` e `redefinir-senha` compartilham limite de 5 tentativas inválidas por destinatário normalizado e 30 por IP em 15 minutos. Ao atingir uma cota, tentativas seguintes são recusadas temporariamente com 429 e `Retry-After`; a resposta não revela existência da conta. Alternar alias ou representações equivalentes do destinatário não cria nova cota.

O alias legado aceita código sem e-mail. Sua compatibilidade deve ser preservada sem liberar tentativas ilimitadas: o limite por IP aplica-se antes de resolver qualquer conta; quando um destinatário for identificado, suas tentativas também compartilham a mesma cota. Código inválido sem destinatário resolvível continua sujeito ao limite por IP e à capacidade limitada do controle. A proteção não deve bloquear o login nem desativar a conta da vítima.

**RF-009 — Preservar o ciclo de recuperação legítima**

Somente conta habilitada pode receber e concluir recuperação. Código expira em 15 minutos, pode ser usado uma única vez e não permanece válido após redefinição bem-sucedida. A nova senha respeita a política existente; redefinição revoga sessões anteriores e exige nova autenticação. Limitação de envio ou de tentativas não altera senha, status da conta ou validade original de um código já emitido.

Avaliar o envio assíncrono e medir diferenças de tempo entre contas elegíveis e inelegíveis. A solução técnica deve justificar como reduz o risco de inferência sem comprometer a entrega; este PRD não impõe fila ou arquitetura específica nem afirma que exploração por tempo já foi demonstrada.

**RF-010 — Aplicar CSP compatível com o produto**

O HTML de produção, na raiz e nas rotas SPA, deve apresentar `Content-Security-Policy` em modo de aplicação. A política deve permitir apenas origens e tipos de recurso necessários, inventariados para scripts, estilos, fontes, imagens, conexões e demais recursos utilizados. Deve bloquear objetos incorporados e restringir base de URL, destinos de formulários e incorporação em páginas a contextos autorizados pelo produto; manter a compatibilidade de mesma origem existente para incorporação.

Scripts não podem receber autorização ampla de execução inline ou de avaliação dinâmica sem necessidade demonstrada. Uso de estilos dinâmicos e demais exceções exige justificativa específica e validação. Uma etapa em modo de relatório pode apoiar a validação, mas não conclui a issue. Login, navegação dos três perfis, recuperação, imagens, fontes, exportações existentes e chamadas à API devem funcionar sob a política aplicada. Configuração pública em `env.js` pode permanecer.

**RF-011 — Restringir CORS por ambiente**

Em produção, frontend e API operam no mesmo domínio configurado: chamadas de mesma origem permanecem funcionais, sem autorização CORS para origens externas. Em desenvolvimento, apenas origens explicitamente configuradas podem receber autorização CORS, com métodos e cabeçalhos necessários às jornadas, incluindo o uso atual de `Authorization` e `Content-Type` quando necessário.

Origem arbitrária e origem `null` não recebem autorização CORS. Ausência de `Origin` não elimina autenticação ou autorização. Não habilitar credenciais entre origens sem requisito aprovado. Quando houver autorização dinâmica por origem em desenvolvimento, as respostas devem permitir cache correto e incluir `Vary: Origin`. CORS é uma restrição do navegador e não substitui a política de acesso do servidor.

**Requisitos não funcionais**

**RNF-001 — Segurança e privacidade**

Negar acesso antes de expor dados ou efetuar mutações. Nunca registrar senhas, códigos de recuperação, JWTs, conteúdo sensível de requisições ou dados pessoais nas evidências entregues. Respostas de autenticação e recuperação não devem fornecer um indicador explícito de existência de conta. Projeções de acompanhamento não contêm credenciais ou códigos de recuperação.

**RNF-002 — Resistência a contorno e uso de recursos**

Os limites devem continuar válidos sob concorrência, alternância de aliases, variação equivalente de identificadores e distribuição de requisições entre instâncias que atendem o mesmo ambiente. Identificadores arbitrários não podem criar crescimento ilimitado do estado do controle; limite de capacidade atingido não pode liberar requisições sem proteção. IP encaminhado por cliente não confiável não pode alterar a atribuição da cota. Usuários em NAT compartilham a cota por IP e devem recuperar acesso após a espera, sem bloqueio permanente.

**RNF-003 — Configuração e observabilidade**

Documentar valores, normalização, janelas, intervalo mínimo, renovação, interpretação de IP confiável e comportamento na capacidade máxima. Disponibilizar contagens agregadas de recusas de acesso e limitação e de falhas de entrega, suficientes para validar o controle sem revelar identificadores pessoais. Configuração inválida deve ser detectada antes de o ambiente operar desprotegido. A escolha de mecanismo, armazenamento, capacidade e topologia pertence à especificação técnica.

**RNF-004 — Compatibilidade e acessibilidade**

Preservar login válido, primeiro acesso obrigatório, gestão administrativa, acompanhamento de vinculados e recuperação. Mensagens de acesso negado e espera devem ser perceptíveis por leitores de tela, operáveis por teclado e compreensíveis sem depender apenas de cor. O contrato de confirmação da senha atual para trocar e-mail deve ser documentado e adotado pelo consumidor; não aceitar a versão anterior sem confirmação como contorno.

**RNF-005 — Efetividade por ambiente**

Políticas de CSP/CORS precisam ser verificadas nas respostas efetivamente entregues, incluindo navegação direta para rotas SPA. Desenvolvimento não pode ampliar permissões de produção. A composição de cabeçalhos entre camadas não pode produzir políticas contraditórias ou enfraquecer as restrições aprovadas.

**Critérios de aceitação**

**CA-001 — Consulta própria e administrativa (RF-001)**

- Dado um Administrador, dois Mentores e dois Mentorados com sessões válidas e troca obrigatória concluída
- Quando cada usuário consulta o próprio perfil e o Administrador consulta os demais
- Então as consultas autorizadas retornam os dados correspondentes, preservando as restrições de sessão existentes.

**CA-002 — Consulta cruzada proibida (RF-001, RF-004, RNF-001)**

- Dado um Mentorado ou Mentor sem vínculo de acompanhamento com o alvo
- Quando consulta o perfil de outro usuário por ID, inclusive um ID inexistente
- Então recebe 404 com conteúdo público equivalente para recurso inacessível e inexistente, sem dados do alvo.

**CA-003 — Acompanhamento vinculado e dados mínimos (RF-001, RF-002, RNF-001, RNF-004)**

- Dado um Mentor com um Mentorado vinculado e outro não vinculado
- Quando consulta os perfis e históricos de ambos e o Mentorado consulta o resumo de seu responsável
- Então o Mentor recebe apenas os dados necessários do vinculado; o não vinculado é inacessível; o resumo permitido do responsável funciona sem expor seu perfil completo.

**CA-004 — Listagens, IDs de responsável e estado vazio (RF-002, RF-004)**

- Dado um Administrador, dois Mentores e um Mentorado
- Quando consultam listagens por tipo e consultas de dependentes, pendências e empréstimos usando IDs próprios e alheios
- Então a listagem por tipo fica restrita ao Administrador, cada Mentor acessa somente seus vínculos, recursos individuais alheios são inacessíveis e uma consulta autorizada sem registros retorna lista vazia válida.

**CA-005 — Mutação autorizada e status (RF-003, RNF-004)**

- Dado um titular e um Administrador autorizado
- Quando o titular altera nome/telefone ou o Administrador gerencia os campos permitidos de outro perfil e seu status
- Então as alterações válidas são persistidas; titular sem papel administrativo não pode alterar status.

**CA-006 — Mutação cruzada e requisição mista (RF-003, RF-004, RNF-001)**

- Dado um Mentor, um Mentorado vinculado e outro usuário sem vínculo
- Quando o Mentor tenta alterar contatos de qualquer um deles ou um titular combina nome permitido com status proibido
- Então a operação é integralmente negada conforme a política de resposta, sem modificar qualquer campo do banco.

**CA-007 — Alteração do próprio e-mail (RF-003, RNF-001, RNF-004)**

- Dado um titular com sessão válida e um novo e-mail válido e disponível
- Quando solicita a troca com senha atual correta, incorreta ou ausente, ou fornece e-mail já utilizado
- Então somente a troca com senha correta e e-mail válido é persistida; os demais casos preservam todos os dados anteriores; senha não aparece em respostas ou registros e recuperação subsequente usa o e-mail atualizado.

**CA-008 — Sessão ausente ou restrita (RF-001 a RF-004, RNF-004)**

- Dado ausência de token, token inválido ou sessão ainda sujeita à troca obrigatória
- Quando tenta consultar ou alterar usuários e consultar relações protegidas
- Então nenhuma operação libera dados ou mutação; ausência/invalidade retorna 401 e a sessão restrita segue a política de troca obrigatória existente.

**CA-009 — Limiar do login (RF-005, RF-006)**

- Dado cotas iniciais vazias e tempo controlado
- Quando o mesmo identificador acumula 5 falhas em 15 minutos ou um IP acumula 30 falhas nessa janela
- Então tentativas seguintes sujeitas à cota atingida retornam 429 e `Retry-After`, sem verificação adicional da senha e sem desativar a conta.

**CA-010 — Renovação e sucesso (RF-005, RF-006, RNF-004)**

- Dado login limitado e credenciais válidas conhecidas
- Quando a janela vence e o usuário tenta novamente
- Então pode autenticar-se; antes do vencimento permanece a espera; sucesso de outra conta não apaga a cota compartilhada do IP.

**CA-011 — Inexistência, normalização e contorno do login (RF-005, RF-006, RNF-001, RNF-002)**

- Dado identificadores existentes e inexistentes com cotas equivalentes
- Quando alterna representações equivalentes de identificador, IPs para o mesmo identificador ou identificadores para o mesmo IP
- Então mantém as cotas correspondentes e as respostas genéricas, sem criar autorização adicional ou revelar a existência da conta.

**CA-012 — IPs, contas independentes e NAT (RF-005, RNF-002)**

- Dado contas e IPs distintos e usuários que compartilham um IP
- Quando exercem as cotas configuradas
- Então pares sem cotas compartilhadas permanecem independentes, a cota compartilhada não exige desbloqueio administrativo e todos os usuários afetados pelo IP podem tentar novamente após sua renovação.

**CA-013 — Feedback de limitação e acesso negado (RF-004, RF-006, RF-008, RNF-004)**

- Dado uma resposta de acesso negado ou 429 com espera definida
- Quando a interface a apresenta e é utilizada por teclado e leitor de tela
- Então comunica motivo público e próximo passo, oferece retorno autorizado ou nova tentativa no prazo indicado e não envia repetição automática durante a espera.

**CA-014 — Emissão legítima e intervalo mínimo (RF-007, RF-009)**

- Dado uma conta habilitada com cotas livres e transporte de e-mail simulado
- Quando solicita recuperação e repete em menos de 60 segundos, alternando os dois aliases
- Então o primeiro pedido emite um código e um e-mail; repetições mantêm 202 neutro sem novo envio, sem substituir o código ou estender o intervalo mínimo.

**CA-015 — Cotas de recuperação e renovação (RF-007, RNF-002)**

- Dado três solicitações admitidas para um destinatário ou vinte para um IP em uma hora
- Quando envia pedidos adicionais e, depois, repete após a renovação da janela e do intervalo mínimo
- Então pedidos excedentes não emitem e-mails nem alteram o código vigente; somente após elegibilidade conjunta uma nova emissão pode ocorrer.

**CA-016 — Recuperação neutra e conta inelegível (RF-007, RF-009, RNF-001)**

- Dado contas habilitadas, inativas e inexistentes com o mesmo histórico público de solicitações
- Quando solicita recuperação dentro e fora dos limites
- Então todas recebem 202 e a mesma mensagem neutra; todas consomem as cotas públicas quando admitidas; somente habilitadas e não limitadas recebem e-mail, sem indicar envio na resposta.

**CA-017 — Tentativas de código, aliases e forma legada (RF-008, RNF-002)**

- Dado cotas livres de validação com tempo controlado
- Quando acumula 5 códigos inválidos para um destinatário ou 30 por IP em 15 minutos, alternando aliases e incluindo pedidos legados sem e-mail
- Então tentativas seguintes sujeitas à cota retornam 429 e espera coerente; aliases não duplicam cotas; pedidos sem destinatário conhecido continuam limitados por IP; após a janela uma tentativa válida volta a ser admitida.

**CA-018 — Uso único, expiração e revogação (RF-009)**

- Dado um código emitido e sessões anteriores à redefinição
- Quando redefine com código válido e senha aprovada, reutiliza o mesmo código ou tenta outro código após 15 minutos
- Então apenas a primeira redefinição válida conclui; reutilização e expiração são rejeitadas; sessões anteriores deixam de acessar recursos privados e nova autenticação é exigida.

**CA-019 — Recuperação limitada não bloqueia login (RF-007 a RF-009, RNF-004)**

- Dado solicitações excessivas ou tentativas inválidas de recuperação contra uma conta habilitada
- Quando o titular usa o código vigente durante sua validade após a espera aplicável ou autentica com a senha atual dentro das cotas de login
- Então os excessos não mudaram senha/status nem revogaram o código por si só; recuperação e login seguem suas próprias cotas e o login permanece disponível quando elegível.

**CA-020 — CSP efetiva e recurso proibido (RF-010, RNF-005)**

- Dado o frontend de produção e uma origem de recurso não autorizada pelo inventário
- Quando abre a raiz e rotas SPA diretamente e tenta carregar esse recurso em ambiente de teste controlado
- Então ambas as respostas HTML contêm CSP em aplicação e o navegador bloqueia o recurso proibido; política apenas em modo de relatório não satisfaz o critério.

**CA-021 — Jornadas sob CSP (RF-010, RNF-004, RNF-005)**

- Dado a política aplicada e as origens necessárias inventariadas
- Quando realiza login, navegação por Administrador/Mentor/Mentorado, recuperação, carregamento de fontes/imagens, exportações e chamadas à API
- Então as jornadas concluem sem bloqueios inesperados; `env.js` continua disponível se necessário e toda exceção da política possui justificativa documentada.

**CA-022 — CORS de produção e autenticação (RF-011, RNF-005)**

- Dado produção configurada para mesma origem
- Quando envia preflight e requisição efetiva com origens externas arbitrárias e `null`, e acessa legitimamente pela mesma origem
- Então nenhuma origem externa recebe autorização CORS; acesso legítimo funciona e operações protegidas seguem exigindo sessão e permissão, inclusive sem `Origin`.

**CA-023 — CORS de desenvolvimento e cache (RF-011, RNF-005)**

- Dado desenvolvimento com origens, métodos e cabeçalhos necessários explicitamente configurados
- Quando testa preflight e resposta efetiva com origem permitida, não permitida e `null`, incluindo métodos/cabeçalhos não autorizados
- Então somente combinações permitidas recebem autorização; resposta dinâmica por origem inclui `Vary: Origin`; credenciais entre origens não são habilitadas.

**CA-024 — CORS não concede acesso a recurso (RF-001, RF-004, RF-011)**

- Dado uma origem permitida em desenvolvimento
- Quando requisita recurso protegido sem token ou com sessão sem autorização ao objeto
- Então recebe a mesma recusa de autenticação ou autorização exigida pelo servidor, sem expor o recurso.

**CA-025 — Concorrência, capacidade e IP confiável (RF-005, RF-007, RF-008, RNF-002, RNF-003)**

- Dado a configuração de capacidade e a topologia documentadas
- Quando distribui pedidos simultâneos entre instâncias, cria muitos identificadores arbitrários ou forja cabeçalhos de IP fora do proxy confiável
- Então não ultrapassa a cota por corrida ou distribuição, não ocorre crescimento ilimitado do controle e o cabeçalho forjado não altera a identidade de IP usada para limitar; capacidade máxima não libera tráfego desprotegido.

**CA-026 — Evidências e registros sanitizados (RNF-001, RNF-003)**

- Dado consultas negadas, login limitado, recuperação e falha simulada de entrega
- Quando inspeciona respostas, registros, contagens agregadas e evidências de validação
- Então é possível demonstrar os controles sem senhas, JWTs, códigos de recuperação ou dados pessoais em registros e evidências.

**CA-027 — Configuração, documentação e validação pós-publicação (RF-001 a RF-011, RNF-003 a RNF-005)**

- Dado uma implementação candidata e configuração por ambiente
- Quando verifica parâmetros inválidos, publica pelos procedimentos autorizados e valida com contas de teste e volume controlado
- Então configuração inválida não deixa o serviço operar sem proteção; documentação descreve matriz de acesso, limites, renovação, origens e procedimento; evidências reais de autorização, limites, CSP e CORS são associadas às cinco issues antes do encerramento.

**CA-028 — Restrições complementares de CSP (RF-010, RNF-005)**

- Dado a política aplicada e testes controlados de conteúdo incorporado, base de URL, envio de formulário e incorporação do frontend
- Quando tenta usar objetos incorporados, base/destino não autorizado ou página externa para incorporar o frontend
- Então a política bloqueia essas tentativas e preserva os contextos de mesma origem autorizados pelo produto.

**Estratégia de validação**

- **Autorização automatizada:** matriz com dois Mentorados, dois Mentores e Administrador; sessões sem token, inválidas e restritas; vínculos presentes/ausentes; IDs existentes/inexistentes; consultas de gestão e acompanhamento; PATCH próprio/cruzado/misto, confirmação de senha e comparação do estado persistido.
- **Abuso automatizado:** tempo controlado para limiares, limites exatos e renovação; IP/identificador independentes e compartilhados; contas inexistentes/inativas; normalização; aliases; forma legada sem e-mail; concorrência, capacidade e topologia. Usar transporte de e-mail simulado, sem inundar contas reais.
- **Regressão de credenciais:** política de senha, código válido/inválido/expirado/reutilizado, revogação de sessões e troca obrigatória. Medir tempos de recuperação e registrar avaliação da entrega assíncrona.
- **Interface:** testes de apresentação de 401/403/404/429, espera e retorno à área; verificação de teclado e leitor de tela nas mensagens afetadas; jornada real de troca do e-mail.
- **Navegador e respostas:** inspeção do HTML final da raiz e rotas SPA, CSP aplicada e violações controladas, jornadas dos três perfis e recursos utilizados; preflight e respostas efetivas por ambiente, incluindo ausência de `Origin` e cache por origem.
- **Conclusão por issue:** associar resultados automatizados, demonstração pertinente e verificação pós-publicação com contas de teste. Nenhum teste ofensivo de alto volume em produção é necessário para demonstrar limiares verificáveis em ambiente controlado.

A especificação técnica define ferramentas, contratos e comandos de validação. O PRD exige os resultados observáveis acima sem antecipar arquitetura.

**Dependências e riscos**

| Dependência ou risco | Tratamento exigido |
|---|---|
| Vínculos e papéis existentes | Caracterizar o acompanhamento atual e preservar aprovação/rejeição já protegidas; não usar ID do cliente como prova de vínculo |
| Mudança do contrato de troca de e-mail | Coordenar API e interface e impedir acesso legado sem confirmação da senha atual |
| Bloqueio temporário induzido contra vítima | Não desativar conta, não renovar espera por pedidos recusados e manter recuperação/login com cotas próprias; limites podem causar espera temporária sob ataque |
| Laboratório com NAT | Validar cota compartilhada e renovação; valores aprovados são configuráveis conforme evidências de uso |
| Proxies e múltiplas instâncias | Documentar topologia e origem confiável de IP; assegurar efeito consistente das cotas |
| Muitos identificadores inexistentes | Capacidade limitada e comportamento seguro ao atingir o limite, definidos na especificação |
| Transporte de e-mail e diferenças de tempo | Simular entrega, medir comportamento e justificar abordagem; não presumir vulnerabilidade comprovada |
| Código legado sem e-mail | Preservar compatibilidade sem contorno da cota por IP e compartilhar cota por destinatário quando resolvível |
| Recursos dinâmicos e exportações sob CSP | Inventariar recursos reais e justificar exceções específicas antes do modo de aplicação |
| Novos clientes de outra origem | Produção foi confirmada como mesma origem; novo cliente exige revisão explícita do requisito, sem permissões amplas preventivas |
| Divergência entre revisão e deployment | Evidências locais não substituem a verificação após publicação; não declarar issue resolvida apenas pelo PRD |

**Suposições**

- O recorte de issues é uma fotografia de 2026-10-13; novas issues abertas depois da consulta não entram automaticamente neste documento.
- Os vínculos já persistidos são a referência do acompanhamento autorizado. Inconsistências descobertas exigem tratamento antes da validação, sem presumir vínculo pelo papel.
- Não há requisito adicional de integração entre origens ou de incorporação externa aprovado nesta descoberta. Recursos reais ainda devem ser inventariados.
- Os limites aprovados são valores iniciais, não uma medição de tráfego atual; ajustes devem ser fundamentados e documentados, mantendo a proteção configurável.

As regras de acesso, os limites e a política de mesma origem são decisões confirmadas, não suposições.

**Perguntas abertas**

Nenhuma decisão de produto bloqueante após a confirmação final do usuário. A especificação técnica deve resolver e documentar:

- Quais campos compõem cada projeção mínima de acompanhamento, a partir das jornadas existentes?
- Qual normalização consistente dos identificadores será aplicada sem conflitar com contas existentes?
- Qual topologia, capacidade e comportamento seguro dos controles atendem aos limites sob concorrência e múltiplas instâncias?
- Quais recursos e exceções específicos são necessários à CSP efetiva?
- Como reduzir diferenças de tempo na recuperação e qual resultado da avaliação de envio assíncrono?

Esses levantamentos não autorizam ampliar permissões, remover aliases ou substituir decisões confirmadas sem revisão do produto.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Autorização de perfis | Próprio perfil; gestão administrativa; Mentor lê dados necessários somente de vinculados, sem editar contatos | “Sim, adotar essa regra (recomendado)” | Matriz explícita de acesso e preservação do acompanhamento |
| Limites de login | 5 falhas/identificador e 30/IP em 15 minutos, temporários e configuráveis | “Confirmar os valores propostos” | 429, espera informada e prevenção de contorno entre dimensões |
| Emissão de recuperação | 60 segundos; 3/destinatário e 20/IP por hora; aliases compartilham cotas | “Confirmar os valores propostos” | Redução de envio abusivo e preservação do código em pedidos limitados |
| Validação de recuperação | 5 falhas/destinatário e 30/IP em 15 minutos | “Confirmar os valores propostos” | Tentativas limitadas sem desativar conta ou bloquear login |
| E-mail próprio | Exigir confirmação da senha atual; Administrador mantém gestão autorizada | “Confirmo o entendimento final” | Novo requisito de reautenticação para alteração sensível |
| Recurso inacessível | Responder como inexistente sem expor dados | “Confirmo o entendimento final” | Resposta 404 equivalente em consultas individuais |
| Origens por ambiente | Produção na mesma origem; desenvolvimento somente com origens configuradas | “Confirmo o entendimento final” | Sem autorização CORS externa em produção |
| CSP | Somente recursos necessários, preservando fluxos atuais | “Confirmo o entendimento final” | Inventário e política aplicada sem regressão |
| Escopo e conclusão | Um PRD para todas as cinco issues; contratos seguros preservados e evidências antes do encerramento | “Confirmo o entendimento final” | Descoberta encerrada e documento apto à especificação técnica |

Não houve recomendação rejeitada nas três rodadas. A validação exigida pela skill `create-prd`, conduzida com a skill `grilling`, foi concluída com confirmação explícita do entendimento compartilhado.

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/protecao-acesso-autenticacao/prd.md).
---

<a id="prd-reformulacao-design"></a>

## PRD: Reformulação integral do design do LabOn

- Status: pronto para iniciar o plano de descoberta e design; implementação condicionada às aprovações abaixo
- Responsável pelas escolhas e validação do produto: Nathan
- Atualizado em: 2026-09-22
- Validação de descoberta: confirmada pelo usuário
- Slug: `reformulacao-design`
- Fluxos: `create-prd`, descoberta `grilling` e Impeccable

**Contexto e problema**

Nathan solicitou reformular o design inteiro do LabOn, com uma identidade moderna e própria, evitando aparência genérica de interfaces produzidas por IA. Confirmou a possibilidade de mudar navegação, organização da informação e passos das tarefas, preservando funcionalidades, dados, permissões e regras de negócio. As escolhas de design devem ocorrer com sua participação, por meio do fluxo do Impeccable e de imagens de alta fidelidade aprovadas antes do código.

O produto existente é um aplicativo operacional de gestão de materiais de laboratório, com perfis Administrador, Mentor e Mentorado. A rota `/` é o login; não há uma página comercial pública a redesenhar. O código usa React, TypeScript, Vite e Tailwind, e já contém testes de autenticação, autorização, navegação, contratos de dados, erros e responsividade.

A identidade atual observável no código e nas capturas do manual combina verde, fundos claros, fontes Inter/Rajdhani, navegação lateral, tabelas e formulários. As capturas consultadas mostram, por exemplo, uma abertura administrativa dominada pela mensagem de boas-vindas e uma criação de empréstimo organizada em grandes blocos. São evidências do estado documentado, não uma auditoria atual da aplicação executada. A etapa inicial deverá conferir sua correspondência com a versão corrente.

O pedido exige uma substituição coerente da linguagem visual em todas as superfícies, com revisão de experiência. Trocar cores e arredondamentos isoladamente não satisfaz o objetivo. O diagnóstico também não deve classificar uma solução como genérica apenas por usar uma fonte, cor ou biblioteca popular: a avaliação deve considerar composição, clareza da tarefa, conteúdo real e especificidade para o laboratório.

**Evidências de contexto**

| Evidência | Uso neste plano |
|---|---|
| `frontend/src/routes.tsx` e `frontend/src/navigation/profileNavigation.ts` | Rotas, perfis, destinos e alcance da navegação |
| `frontend/src/pages/` e `frontend/src/components/` | Superfícies, estados, componentes compartilhados e documentos gerados |
| `frontend/src/index.css`, `frontend/tailwind.config.js` e `frontend/public/` | Identidade existente, fontes e ativos |
| `frontend/e2e/` e testes próximos dos módulos | Comportamentos protegidos contra regressão |
| `docs/manual/README.md`, demais capítulos e `docs/manual/imagens/` | Jornadas, permissões e capturas da versão documentada |
| PRDs de `frontend-responsivo`, `experiencia-erros-frontend`, `navegacao-pos-autenticacao`, `ciclo-vida-autenticacao-credenciais`, `contratos-dados-usuario` e `visibilidade-posicionamento-funcionalidades` | Compromissos anteriores a preservar ou revisar explicitamente |

**Objetivo e métricas de sucesso**

Entregar uma experiência consistente e reconhecível como LabOn, aprovada por Nathan, que permita concluir as tarefas de todos os perfis em computador e celular, sem regressões funcionais.

| Indicador de aceitação | Medida e evidência |
|---|---|
| Cobertura integral | 100% das superfícies aplicáveis do inventário com resultado registrado: redesenhada e validada, compartilhada e validada, ou exclusão explicitamente aprovada |
| Participação nas decisões | Nenhuma etapa condicionada à aprovação avança sem registro da escolha, artefato e abrangência aprovados |
| Coerência e originalidade | Pilotos e ondas confrontados com a direção aprovada; divergências materiais resolvidas ou devolvidas ao usuário como decisão explícita |
| Preservação funcional | Jornadas críticas e controles de autorização aprovados na validação, sem regressões introduzidas pela reformulação |
| Uso em telas pequenas | Jornadas alcançáveis e utilizáveis na matriz de tamanhos, sem transbordamento horizontal da página em 320 px |
| Prontidão | Nenhum defeito bloqueante ou de impacto alto em aberto; limitações menores registradas com decisão de aceite ou correção |
| Documentação | PDFs e instruções/capturas afetados coerentes com a versão final validada |

Não há medida atual de tempo de tarefa, satisfação ou desempenho percebido que permita prometer um ganho percentual. A linha de base será coletada no diagnóstico. A comparação de usabilidade registrará conclusão, erros, necessidade de ajuda e passos das mesmas tarefas; eventuais metas quantitativas adicionais deverão ser acordadas antes da expansão. As evidências desta elaboração não equivalem à execução desses testes.

**Usuários e jornadas**

| Público | Jornadas a preservar e melhorar |
|---|---|
| Visitante ou usuário sem sessão | Entrar, solicitar cadastro, recuperar acesso, redefinir senha e compreender impedimentos |
| Usuário no primeiro acesso | Concluir troca obrigatória de senha antes de operar e chegar ao destino autorizado |
| Administrador | Consultar/cadastrar/editar materiais, acompanhar alertas, gerir usuários e aprovações, analisar empréstimos, registrar devoluções, consultar auditoria e configurações |
| Mentor | Consultar materiais, gerir sua turma e solicitações permitidas, criar empréstimos, consultar históricos e perfil |
| Mentorado | Consultar materiais, vínculos e históricos permitidos, acessar e atualizar seu perfil conforme as regras existentes |
| Todos os perfis | Entender localização e próximos passos, pesquisar, filtrar, voltar, interpretar feedback e sair com segurança |

O modo predominante do Impeccable será `Operate`: concluir tarefas com clareza e densidade apropriada. O manual tem finalidade `Read`. Expressão visual não deve disputar atenção com quantidades, unidades, status, permissões ou confirmações de operações.

**Escopo**

**Incluído**

- Todas as rotas ativas dos três perfis e as telas públicas de acesso, cadastro, recuperação, troca de senha e página não encontrada.
- Navegação principal e móvel, cabeçalhos, início por perfil, atalhos, busca, conta e notificações.
- Catálogo, filtros, listagens, paginação, cadastro/edição de materiais, detalhes, históricos e alertas.
- Usuários, solicitações, turmas, vínculos, empréstimos, aprovações, recusas, devoluções, auditoria e configurações existentes.
- Formulários, tabelas, diálogos, mensagens e estados de carregamento, vazio, sucesso, erro, sessão expirada, acesso negado e indisponibilidade.
- Hierarquia de informação, textos de interface, foco, navegação por teclado, adaptação a telas e movimento funcional.
- Nome LabOn e símbolos institucionais preservados; logotipo próprio, cores, tipografia, composição e demais elementos abertos à exploração e aprovação. Alterações no logotipo exigem proposta visual explícita.
- Adequação visual dos PDFs gerados, preservando conteúdo obrigatório, dados e assinaturas; preservação do conteúdo das demais exportações existentes.
- Atualização dos capítulos e capturas do manual afetados pelas mudanças.
- Contexto de produto, direção aprovada, sistema visual documentado, evidências e histórico das decisões.

**Fora de escopo**

- Mudança de regras de negócio, permissões, contratos funcionais, dados persistidos ou políticas de aprovação.
- Funcionalidades novas, métricas fictícias, gráficos sem dados existentes ou integrações criadas para preencher um layout.
- Reintroduzir recursos removidos ou não operacionais, como Labon Pro, InterLab, importação de planilhas ou chamadas de funcionalidades “em breve”.
- Criar uma página comercial, aplicativo nativo ou reformular os sites externos de apresentação do projeto.
- Migração de tecnologia, arquitetura, banco ou backend como objetivo desta iniciativa; eventuais necessidades técnicas serão avaliadas na especificação técnica sem ampliar o produto silenciosamente.
- Publicação, deploy, push ou alterações em serviços externos por este PRD.

**Requisitos funcionais**

**RF-001 — Cobertura rastreável**

Manter inventário de rota/superfície × perfil × estado × tamanho de tela. Incluir componentes compartilhados, diálogos, documentos gerados e caminhos secundários. Toda superfície aplicável deve estar associada a uma onda e a evidências de aceite.

**RF-002 — Decisões humanas e fidelidade visual**

Apresentar alternativas de identidade e composição pelo fluxo do Impeccable. Nathan poderá escolher, rejeitar, solicitar nova rodada ou corrigir uma proposta. Registrar as aprovações sem interpretar silêncio ou preferência do agente como aceite. Imagens de alta fidelidade precedem a implementação e tornam-se referência de comparação; diferenças materiais precisam de correção ou nova escolha explícita.

**RF-003 — Contexto e identidade próprios**

Preservar o nome LabOn e os símbolos institucionais, construir a identidade a partir das tarefas e do contexto do laboratório e manter consistência entre superfícies. Distinguir fatos do produto, estratégia de cada superfície e sistema visual. Não inventar capacidades, indicadores, depoimentos ou promessas. Dados usados para demonstração devem ser sintéticos e identificados.

**RF-004 — Navegação e informação por perfil**

Permitir reorganizar menus, agrupamentos, nomes e passos, com aprovação do mapa de navegação e dos pilotos. Cada perfil deve localizar e executar suas ações autorizadas. Preservar destinos após login, parâmetros que identificam registros, atualização da página, retorno e compatibilidade dos acessos existentes; eventual mudança de endereço deve ter continuidade verificável.

**RF-005 — Acesso e ciclo da conta**

Redesenhar login, cadastro, recuperação, redefinição, troca obrigatória, perfil e saída, mantendo validações e políticas atuais. Distinguir conta pendente, falha de credencial, expiração e ausência de permissão, sem revelar informações sensíveis nem permitir contornar etapas obrigatórias.

**RF-006 — Materiais e consulta de dados**

Redesenhar busca, filtros, cadastro, edição, detalhes, acompanhamento e históricos de materiais. Preservar campos, unidades, valores, status, ações e regras de consulta existentes. Suportar nomes longos, ausência de resultados, paginação e diferentes quantidades de registros sem esconder informação necessária à decisão.

**RF-007 — Empréstimos, pessoas e gestão**

Redesenhar as jornadas de criação, análise, aprovação/recusa e devolução de empréstimos; usuários, turmas, vínculos, solicitações, auditoria e configurações. Preservar escopo por perfil, validações, efeitos das ações e informações de confirmação. A nova organização não deve sugerir que uma ação foi concluída quando a operação falhou.

**RF-008 — Estados e linguagem transversal**

Cada família de superfície deve prever conteúdo, carregamento, vazio, sucesso, erro e indisponibilidade, além de acesso negado e sessão expirada quando aplicáveis. Explicar o estado e a próxima ação em português consistente. Associar erros de preenchimento aos campos e manter entrada recuperável quando as regras de segurança permitirem.

**RF-009 — Sistema visual e temas**

Aplicar uma linguagem consistente de tipografia, cor, espaçamento, navegação, formulários, tabelas, ícones e movimento. Nathan decidirá tema único ou claro/escuro durante a exploração, antes de aprovar a base visual. Todos os temas aprovados deverão cobrir todas as superfícies e estados; a existência de regras `.dark` no código atual não conta como uma experiência de tema entregue.

**RF-010 — Documentos e manual**

Alinhar visualmente PDFs gerados à identidade aprovada, conservando informação, legibilidade de impressão, assinaturas e dados. Manter exportações existentes equivalentes em conteúdo. Atualizar instruções e imagens do manual que deixarem de corresponder à experiência final, usando dados sintéticos e identificando a versão validada.

**RF-011 — Revisão e entrega por ondas**

Validar pilotos antes da expansão, e cada onda antes de aceitá-la. As revisões deverão comparar interface executada, proposta aprovada, comportamentos e resultados dos testes. Manter um registro de achados, severidade, resolução e divergências autorizadas. Documentar o sistema visual efetivamente implementado ao final.

**Requisitos não funcionais**

**RNF-001 — Acessibilidade operacional**

Todas as ações devem ser alcançáveis por teclado, com foco visível e ordem compreensível. Controles devem possuir nomes acessíveis, campos devem ter rótulos e erros associados, e mensagens relevantes devem ser percebidas por tecnologia assistiva. Usar contraste mínimo de 4,5:1 para texto normal e 3:1 para texto grande; informações essenciais não dependerão apenas de cor. Validar ampliação de texto a 200% e redução de movimento sem perda de tarefa ou feedback.

**RNF-002 — Responsividade e densidade**

Validar ao menos 320, 375, 767, 768 e 1440 px, preservando a cobertura existente. Acrescentar o tamanho usado por Nathan nas revisões quando diferente. Não permitir transbordamento horizontal da página em 320 px; eventual região tabular com rolagem própria deve ser justificada e aprovada, com informação e ações acessíveis. Manter densidade útil no computador e leitura/acionamento adequado por toque no celular.

**RNF-003 — Integridade, privacidade e segurança**

Não ampliar autorização, alterar dados de domínio nem expor segredos, tokens, senhas ou detalhes técnicos em mensagens, capturas e registros de design. Evidências devem usar dados sintéticos. Testes devem continuar distinguindo sessão expirada e acesso proibido, preservando o comportamento de cada caso.

**RNF-004 — Desempenho e confiabilidade**

Medir carregamento e resposta das jornadas piloto em condições reproduzíveis antes e depois da mudança. Fixar, no diagnóstico e antes de implementar, cenários, ambiente e tolerâncias de comparação para aceite. Nenhuma regressão material observada poderá ser aceita apenas por benefício estético. Movimento e ativos não devem bloquear leitura, entrada, foco ou confirmação de ações. Este PRD não atribui medições inexistentes nem promete ganhos percentuais.

**RNF-005 — Consistência e rastreabilidade de qualidade**

Revisões devem combinar inspeção visual, comportamento executado e achados do detector; ausência de alertas automáticos não prova originalidade ou usabilidade. Registrar versão, superfície, perfil, estado, tamanho de tela, referência aprovada e resultado. Classificar defeitos como bloqueante, alto, menor ou acabamento, com justificativa de impacto.

**Critérios de aceitação**

**CA-001 — Inventário completo (RF-001, RF-011)**

- Dado o conjunto de rotas ativas, componentes transversais e documentos gerados,
- Quando a cobertura da reformulação for revisada,
- Então cada superfície terá perfis, estados, tamanhos, onda e resultado identificados, sem omissões silenciosas; exclusões terão aprovação explícita.

**CA-002 — Escolha visual antes do código (RF-002, RF-003)**

- Dado um conjunto de propostas do Impeccable com conteúdo representativo do LabOn,
- Quando Nathan escolher uma direção e uma composição de alta fidelidade,
- Então a referência, versão, alcance e decisão serão registradas antes da implementação correspondente; rejeição ou falta de resposta manterá essa etapa pendente.

**CA-003 — Fidelidade e identidade (RF-002, RF-003, RF-009, RNF-005)**

- Dada uma tela implementada e sua referência aprovada,
- Quando ambas forem comparadas em dimensões equivalentes e com conteúdo comparável,
- Então composição, hierarquia, tipografia, cores, componentes e comportamento expressarão a direção escolhida, com nome e símbolos preservados e diferenças materiais corrigidas ou explicitamente aprovadas.

**CA-004 — Navegação por perfil (RF-004, RNF-003)**

- Dado cada perfil autorizado e uma tentativa de acesso fora de seu escopo,
- Quando menus, busca, links diretos, retorno e atualização da página forem exercitados,
- Então as jornadas permitidas permanecerão alcançáveis, o registro e contexto corretos serão mantidos e os acessos proibidos continuarão bloqueados.

**CA-005 — Autenticação e primeiro acesso (RF-005, RF-008, RNF-003)**

- Dadas situações de acesso válido, cadastro pendente, recuperação, credencial inválida, sessão expirada e troca obrigatória,
- Quando cada jornada for executada,
- Então validações e destinos respeitarão as políticas existentes, sem contornar troca de senha e sem expor dados sensíveis; acesso proibido não será tratado como expiração de sessão.

**CA-006 — Materiais e limites de conteúdo (RF-006, RNF-002)**

- Dados materiais de categorias distintas, nomes longos, diferentes unidades, listas paginadas e busca sem resultado,
- Quando um perfil consultar ou modificar dados dentro de suas permissões,
- Então campos, valores, unidades, filtros, ações e históricos serão preservados e permanecerão utilizáveis nos tamanhos previstos.

**CA-007 — Empréstimo completo (RF-007, RF-008, RNF-003)**

- Dados os perfis envolvidos e cenários de quantidade inválida, conflito e falha de requisição,
- Quando criar, aprovar, recusar ou devolver um empréstimo,
- Então os efeitos e as restrições serão os existentes, informações necessárias estarão disponíveis antes da confirmação e falhas não produzirão feedback falso de sucesso.

**CA-008 — Gestão e turmas (RF-007, RF-004)**

- Dados usuários, solicitações, vínculos, turmas e registros de auditoria no escopo de cada perfil,
- Quando suas jornadas de gestão e consulta forem executadas,
- Então ações e dados autorizados permanecerão acessíveis, sem ampliar permissões, ressuscitar funcionalidades removidas ou perder referências de registros.

**CA-009 — Estados compreensíveis (RF-008, RNF-001)**

- Dada cada família de superfície com estados aplicáveis de carregamento, vazio, sucesso, erro e indisponibilidade,
- Quando o estado for apresentado ou alterado,
- Então haverá mensagem contextual e próximo passo coerente, feedback acessível e preservação segura dos dados preenchidos quando cabível.

**CA-010 — Sistema e temas (RF-009, RF-002)**

- Dada a escolha registrada de tema único ou claro/escuro e a base visual aprovada,
- Quando as superfícies e estados forem percorridos,
- Então todos obedecerão ao mesmo sistema; cada tema escolhido estará completo e legível, sem depender de estilos legados incompatíveis.

**CA-011 — Teclado, leitura e movimento (RNF-001, RF-008)**

- Dadas as jornadas piloto e componentes reutilizados,
- Quando forem operados por teclado, com tecnologia assistiva, texto ampliado a 200% e redução de movimento,
- Então não haverá armadilhas de foco, ações inacessíveis, campos sem identificação ou perda de informação; os contrastes definidos serão verificados em todos os temas aprovados.

**CA-012 — Computador e celular (RNF-002, RF-006, RF-007)**

- Dadas as larguras previstas e conteúdos vazios, típicos e extensos,
- Quando navegação, tabelas, formulários e diálogos forem usados,
- Então não haverá transbordamento horizontal da página em 320 px nem controles encobertos; a mudança de composição preservará informações e ações da tarefa.

**CA-013 — Documentos e exportações (RF-010, RNF-003)**

- Dados os mesmos registros antes e depois da reformulação,
- Quando PDFs e exportações forem gerados,
- Então conteúdos e valores serão equivalentes; PDFs apresentarão a identidade aprovada e manterão legibilidade, paginação, campos e assinaturas, inclusive com conteúdo longo.

**CA-014 — Manual coerente (RF-010)**

- Dadas jornadas com nomes, passos ou telas alterados,
- Quando o manual for revisado contra a versão final,
- Então instruções, links e capturas corresponderão à experiência validada, com dados sintéticos e versão identificada.

**CA-015 — Desempenho comparável (RNF-004)**

- Dadas a linha de base e as tolerâncias acordadas no diagnóstico,
- Quando os mesmos cenários forem medidos sob condições equivalentes,
- Então os resultados ficarão dentro das tolerâncias e não haverá efeito visual bloqueando tarefas; divergências materiais impedirão aceite até resolução ou revisão explícita da meta.

**CA-016 — Aceite de onda e final (RF-011, RNF-005)**

- Dados resultados de testes, capturas válidas, comparação visual e revisão independente,
- Quando uma onda ou a entrega completa for submetida a Nathan,
- Então será possível identificar exatamente o que foi verificado e o que falta; não haverá achado bloqueante ou alto em aberto, e limitações menores terão decisão registrada.

**Plano de execução e escolhas com Impeccable**

As fases abaixo descrevem entregáveis e condições de passagem. Não constituem tarefas técnicas nem autorização para implementar propostas ainda não escolhidas. Nenhuma fase está marcada como executada pela existência deste documento.

| Fase | Trabalho e fluxo | Entregáveis verificáveis | Decisão ou condição para avançar |
|---|---|---|---|
| 0 — Contexto confirmado | Concluir `init` a partir da descoberta e evidências do repositório; registrar preferência por imagens antes do código | `PRODUCT.md`, preferência `buildPath: comp` e decisões deste PRD | Escopo confirmado nesta conversa; decisões visuais permanecem abertas |
| 1 — Linha de base | Inventariar versão atual e executar `critique` e `audit` sobre superfícies representativas; conferir capturas antigas contra aplicação atual | Matriz de cobertura, capturas atuais, problemas priorizados, jornadas e medições de referência | Nathan valida prioridades, cenários e metas/tolerâncias de desempenho antes da implementação |
| 2 — Organização da experiência | Usar `shape` para tarefas, informação, navegação e estados; comparar alternativas quando houver diferença material | Mapa de navegação por perfil, fluxos e composição funcional dos pilotos | Nathan aprova agrupamentos, passos e densidade pretendida; decidir tema único ou claro/escuro |
| 3 — Nova identidade | Seguir `new-work`: investigar referências do contexto do laboratório, antirreferências e compromissos; executar `concept-seed` e apresentar a rodada de direções | Página de decisão com direção proposta, alternativas previstas pelo fluxo, riscos e alcance entre telas | Nathan escolhe, rejeita ou pede nova rodada; cor, tipografia e eventual novo logotipo não são decididos pelo agente unilateralmente |
| 4 — Propostas de alta fidelidade | Seguir o caminho `comp` e a referência `visualize`: apresentar composições do piloto; a imagem escolhida da direção pode ser reaproveitada conforme a skill | Imagens com conteúdo realista, versões para computador/celular e estados representativos; referências identificadas | Nathan aprova composição e comportamento esperado; imagens não comprovam interação, desempenho ou acessibilidade |
| 5 — Preparação técnica | Criar `techspec.md` e depois `tasks.md` pelas skills correspondentes, com decisões aprovadas e preservação dos contratos existentes | Especificação técnica, dependências, ondas, responsabilidade por arquivos e validações por tarefa | Nenhuma decisão visual material escondida na implementação; requisitos deste PRD rastreados |
| 6 — Pilotos funcionais | Implementar login, início/navegação por perfil, catálogo e fluxo de empréstimo; seguir o contrato visual e as etapas do Impeccable | Pilotos navegáveis, comportamento real, comparações com imagens e evidências de testes | Nathan aprova usabilidade e fidelidade antes de expandir |
| 7 — Expansão integral | Aplicar o sistema aprovado às demais superfícies, por ondas abaixo; usar refinamentos conforme os achados | Cobertura progressiva da matriz, demonstração e relatório de cada onda | Aceite por onda; alterações no sistema aprovado voltam como decisão explícita |
| 8 — Validação final | Revisão funcional, `audit`, detector, comparação das imagens e revisão independente do Impeccable; corrigir achados materiais | Evidências de todos os critérios, achados e resoluções, revisão final e limitações | Nathan valida a entrega completa; cumprir CA-016 |
| 9 — Documentação e encerramento | Documentar o sistema construído e atualizar manual/PDFs afetados | `DESIGN.md`, `.impeccable/design.json`, instruções/capturas atualizadas e rastreabilidade final | Cobertura integral comprovada e documentação coerente; publicação é uma ação separada |

**Pilotos e ondas de expansão**

1. **Pilotos:** login; início e navegação dos três perfis; catálogo com filtro, conteúdo longo e vazio; criação de empréstimo pelo Mentor, análise pelo Administrador e consulta pelo Mentorado. Validar a identidade em informação densa e em formulário, não apenas na abertura.
2. **Acesso e estrutura comum:** cadastro, recuperação, redefinição, troca obrigatória, perfil, busca, notificações, acesso negado e 404. Consolidar os elementos compartilhados aprovados nos pilotos.
3. **Materiais:** cadastro/edição por categoria, detalhes, acompanhamento, alertas e históricos, aproveitando o catálogo piloto.
4. **Pessoas e gestão:** usuários, solicitações, turmas, vínculos, desativados, configurações e auditoria.
5. **Empréstimos e documentos:** demais históricos, detalhes, turmas vinculadas, devoluções, PDFs e verificação das exportações. A jornada piloto deve permanecer protegida durante a expansão.
6. **Integração:** percorrer todas as jornadas entre módulos, finalizar documentação afetada e revisar a cobertura restante.

A ordem poderá ser ajustada por dependências descobertas e prioridade confirmada, mantendo todas as superfícies no escopo. A especificação técnica definirá a decomposição executável; este PRD não impõe organização de arquivos, bibliotecas ou arquitetura.

**Como as escolhas serão registradas**

Cada decisão terá identificador, pergunta, alternativas apresentadas, recomendação, resposta literal ou síntese confirmada, artefatos/versões aprovados, abrangência e efeito sobre as fases seguintes. Rejeições e substituições também serão preservadas. Uma aprovação de identidade não aprova automaticamente navegação, todos os estados ou todas as telas.

Nathan poderá pedir ajustes direcionados por `live`/`generate` quando houver protótipo navegável. `clarify`, `distill`, `adapt`, `harden`, `typeset`, `layout`, `animate` e `polish` serão usados conforme problemas identificados, não como uma lista obrigatória de comandos sem finalidade. `bolder` e `quieter` só entram quando coerentes com a direção escolhida.

**Critério contra aparência genérica**

- Julgar se composição, hierarquia e interação derivam de tarefas e conteúdo reais do LabOn, em vez de apenas copiar um painel genérico.
- Apresentar propostas materialmente distintas; variações apenas de cor não contam como alternativas de direção.
- Não adicionar cartões, números, gráficos, ilustrações ou efeitos para preencher espaço sem papel na tarefa.
- Tornar estados, unidades, quantidades e ações inequívocos, inclusive nos extremos de conteúdo.
- Usar referências visuais como calibração de qualidade, sem transformar preferência do agente em decisão do usuário.
- Confrontar o resultado com a proposta aprovada e com revisão humana. Detector sem achados, isoladamente, não satisfaz o aceite.

**Estratégia de validação**

**Evidências de produto**

Manter os artefatos SDD e evidências rastreáveis sob `.codex/docs/specs/reformulacao-design/`. Artefatos nativos do Impeccable permanecerão nos locais consumidos pela skill, referenciados pelos documentos SDD: `PRODUCT.md`, arquivos sob `.impeccable/` e, após implementação e revisão, `DESIGN.md`.

Na primeira fase, registrar a versão executada, ambiente e dados de demonstração. A matriz será preenchida a partir das rotas correntes; o inventário preliminar deste PRD não substitui essa conferência. Estados compartilhados podem reutilizar evidências do componente, mas cada consumidor deverá comprovar sua integração e permissões.

**Validações automatizadas e manuais**

| Área | Validação necessária |
|---|---|
| Acesso e autorização | Testes de credenciais, primeiro acesso, sessão, destino pós-login e bloqueio por perfil |
| Dados e ações | Testes de contratos existentes, validações, submissão, conflitos, aprovações, devoluções e ausência de regressão nas exportações |
| Interface e estados | Testes de comportamento dos componentes e páginas, incluindo falhas de rede/API, carregamento e vazio |
| Jornadas integradas | Testes de ponta a ponta dos pilotos e caminhos críticos de cada perfil, incluindo retorno e atualização da página |
| Adaptação | Matriz de tamanhos, conteúdo longo, zoom, toque e diálogos; distinguir viewport emulado de teste em dispositivo físico |
| Acessibilidade | Verificações automatizadas complementadas por teclado e tecnologia assistiva; resultado automático não substitui operação manual |
| Fidelidade | Capturas válidas de computador e celular confrontadas com imagens aprovadas; comparação por regiões quando o fluxo `comp` exigir |
| Originalidade e acabamento | Revisão visual independente, detector com achados contextualizados e validação de Nathan |
| Desempenho | Comparação reproduzível com linha de base e tolerâncias acordadas |
| Documentos | Conferência visual de PDFs, inclusive conteúdo extenso, e consistência de manual/capturas com a versão validada |

A especificação técnica definirá os comandos e casos exatos da esteira, aproveitando Vitest, Playwright, lint e compilação existentes. Não substituir testes de regras e permissões por capturas. Atualizar seletores e expectativas de composição quando necessário, preservando as garantias funcionais; mudanças de organização aprovadas não autorizam enfraquecer testes de domínio.

**Revisão Impeccable e limites das evidências**

Aplicar os procedimentos vigentes da skill ao executar cada comando. A inspeção de implementação deve agrupar computador e celular numa rodada, corrigir em lote e confirmar em até mais uma rodada no contexto de construção. A revisão final independente recebe pedido, respostas confirmadas, referências, capturas, achados e evidências; seu resultado define correção, reconstrução, nova captura ou aceite no alcance efetivamente revisado. Não declarar aprovação integral a partir da revisão de apenas uma lista de correções.

Executar o detector sobre os alvos apropriados quando o fluxo exigir; a instalação atual não forneceu um hook ativo nesta sessão. Nas fases de construção, seguir a execução manual prevista pelo Impeccable e evitar varreduras repetidas sem mudança ou falha que as justifique. Rodadas adicionais de decisão solicitadas por Nathan são distintas de um ciclo automático ilimitado de polimento.

O sistema visual definitivo será documentado a partir do resultado construído e revisado. Não criar antecipadamente um `DESIGN.md` com escolhas não aprovadas. A conclusão exige documentação e revisão; uma imagem bonita ou uma compilação bem-sucedida não encerram a reformulação.

**Dependências e riscos**

| Dependência ou risco | Tratamento |
|---|---|
| Disponibilidade de Nathan para escolhas | Apresentar decisões concretas por etapa; manter trabalho dependente pendente até resposta |
| Capturas e manual de versão anterior | Conferir aplicação corrente antes de usar como linha de base |
| Proposta visual não transferível a dados densos | Validar catálogo, formulários e empréstimos antes da expansão |
| Conceito que prejudica operação ou acessibilidade | Revisar a proposta antes de implementá-la; preservar clareza da tarefa e acessibilidade |
| Diferença entre imagem e comportamento real | Aprovar também pilotos navegáveis e estados; manter a comparação visual |
| Mudanças compartilhadas causarem regressão em outro perfil | Cobertura por perfil, teste de consumidores e validação integrada entre ondas |
| Conflito com composição prescrita em PRD anterior | Preservar garantias de dados/acesso; registrar explicitamente a substituição de composição aprovada, como cards versus tabela em telas pequenas |
| Tema adicional aumentar cobertura | Decidir antes da base visual; incluir todos os estados e documentos aplicáveis na matriz |
| Falta de medição de desempenho | Coletar linha de base e fixar tolerâncias antes do código; não substituir por números inventados |
| Ativos sem procedência ou símbolo institucional alterado indevidamente | Conferir arquivos de origem, preservar símbolos obrigatórios e registrar procedência dos ativos finais |
| Redesign tornar manual e PDFs inconsistentes | Atualizar junto das ondas e validar no encerramento |
| Falhas pré-existentes | Registrar separadamente; não apresentar defeito antigo como regressão nova, nem ocultar bloqueio que impeça validar a jornada |

**Suposições**

- O aplicativo existente e suas regras correntes são a referência funcional. Isso não presume que esteja livre de defeitos; a linha de base identificará limitações.
- O contexto laboratorial observado no repositório é suficiente para iniciar a descoberta visual. Frequência real das tarefas, dispositivos predominantes e preferências de densidade ainda serão confirmados na fase 2.
- Não há decisão por mudança de tecnologia nem criação de funcionalidades. Necessidades encontradas fora desses limites deverão ser trazidas como alteração explícita de escopo.
- O nome e símbolos institucionais devem ser preservados, mas a lista exata de ativos obrigatórios será conferida com Nathan antes das propostas de identidade.

**Perguntas abertas**

Não há pergunta bloqueante para escrever este PRD ou iniciar o diagnóstico. As seguintes decisões são intencionalmente futuras e bloqueiam as fases indicadas, sem serem tratadas como suposições aprovadas:

| Decisão | Momento limite | Responsável e evidência esperada |
|---|---|---|
| Prioridade das tarefas, frequência de uso e contexto de computador/celular | Antes de fechar organização e pilotos | Nathan, após apresentação do inventário |
| Linha de base e tolerâncias de desempenho/usabilidade | Antes da implementação | Medições do diagnóstico e aceite de Nathan |
| Densidade, mapa de navegação e mudanças de passos | Antes dos pilotos de alta fidelidade | Nathan sobre fluxos e alternativas concretos |
| Referências e antirreferências; símbolos obrigatórios e eventual novo logotipo | Antes de escolher a identidade | Nathan sobre ativos e propostas |
| Tema único ou claro/escuro | Antes de aprovar a base visual | Nathan, com impacto de cobertura apresentado |
| Direção, tipografia, paleta, composição e movimento | Antes do código correspondente | Rodadas visuais do Impeccable e aprovação explícita |
| Sequência final das ondas | Antes de decompor tarefas de execução | Dependências técnicas e prioridades confirmadas |

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Profundidade | Reformular visual e experiência, preservando regras | “Visual e experiência completos, preservando regras de negócio (recomendado)” | Navegação e organização abertas à revisão; domínio protegido |
| Marca | Manter nome e símbolos; explorar o restante | “Manter nome e símbolos institucionais; explorar todo o restante (recomendado)” | Não fixar verde, fontes ou logotipo próprio sem proposta |
| Caminho de construção | Aprovar imagens de alta fidelidade antes do código | “Imagens de alta fidelidade antes do código (recomendado)” | Preferência Impeccable `buildPath: comp`; comparação com imagem aprovada |
| Escopo consolidado | Todas as telas, estados, três perfis, PDFs e manual afetado; pilotos antes da expansão | “confirmo”, após a pergunta consolidada | Descoberta de escopo concluída; redigir PRD e plano |
| Escolhas futuras | Decidir referências, densidade, cores, fontes e temas com propostas | Incluído na confirmação consolidada | Nenhuma direção visual está aprovada nesta etapa |
| Natureza desta entrega | PRD com fases, entregáveis, critérios e decisões | Incluído na confirmação consolidada | Não implementar a reformulação nem antecipar arquitetura nesta entrega |

Não houve rejeição de recomendação registrada nesta descoberta. A confirmação do escopo não substitui as aprovações futuras de identidade, composição, pilotos e ondas.

**Decisões posteriores — 2026-09-22**

- Nathan confirmou: uso principalmente em computador no laboratório, com celular como apoio.
- Nathan escolheu claro e escuro, com ambos validados. Essa resposta resolve a pergunta de tema antes aberta neste PRD; onde o plano condiciona a escolha futura do número de temas, considerar agora ambos obrigatórios.
- Diagnóstico inicial e limitações em `diagnostico/avaliacao-a.md`, `diagnostico/auditoria-tecnica.md`, `diagnostico/inventario.md` e `diagnostico/detector.json`.
- Organização proposta em `organizacao-experiencia.md`, ainda aguardando aprovação. Direção visual e imagens permanecem pendentes dessa decisão.
- Atualização posterior: Nathan aprovou a organização, o foco em solicitações pendentes e o fluxo contexto/composição/revisão. Escolheu Índice de amostras na página de decisão e mudou o caminho desta rodada para código. A imagem escolhida continua referência; o padrão permanente permanece `comp`. Detalhes em `direcao-visual.md` e aplicação proposta em `brief-pilotos.md`. As aprovações de identidade e organização não equivalem ao aceite de runtime ou de pilotos ainda não implementados.

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/reformulacao-design/prd.md).
---

<a id="prd-remediacao-vulnerabilidades-dependencias"></a>

## PRD: Remediação de vulnerabilidades de dependências

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issue relacionada: #236

**Contexto e problema**

O Dependabot apresenta 99 alertas abertos na consulta de 2026-08-04, majoritariamente npm, e a restauração do .NET sinaliza o AutoMapper 14.0.0 com vulnerabilidade alta. Dependências vulneráveis e possivelmente não utilizadas ampliam a superfície de ataque.

**Objetivo e métricas de sucesso**

Eliminar todos os alertas críticos/altos com correção disponível, remover dependências diretas sem uso e documentar risco/mitigação para casos sem correção. Médios/baixos devem ser atualizados em lotes seguros ou registrados em uma lista de pendências.

**Usuários e jornadas**

Mantenedores recebem builds seguros e previsíveis; operadores deixam de distribuir componentes com vulnerabilidades conhecidas corrigíveis.

**Escopo**

**Incluído**

- Inventário npm/NuGet direto e transitivo.
- Remoção de dependências sem uso e upgrades em lotes compatíveis.
- Validação de compilação, testes e alertas após cada lote.

**Fora de escopo**

- Migração funcional ampla apenas para encerrar alerta médio/baixo.
- Supressão sem justificativa, prazo e responsável.

**Requisitos funcionais**

**RF-001 — Inventariar e priorizar**

Cada alerta deve ser ligado à dependência raiz, severidade, versão corrigida e impacto.

**RF-002 — Remediar risco prioritário**

Alertas críticos/altos corrigíveis devem ser eliminados e dependências diretas sem uso removidas.

**RF-003 — Tratar exceções**

Alertas sem correção devem ter mitigação, risco residual, responsável e revisão; as demais severidades devem ter lote ou registro na lista de pendências.

**Requisitos não funcionais**

**RNF-001 — Compatibilidade**

Cada lote deve preservar compilação e comportamento coberto por testes.

**RNF-002 — Auditabilidade**

Arquivos de bloqueio e evidências de antes/depois devem permitir reproduzir a redução dos alertas.

**Critérios de aceitação**

**CA-001 — Inventário (RF-001, RNF-002)**

- Dados os alertas abertos
- Quando o inventário é produzido
- Então todo crítico/alto aponta dependência raiz, correção e lote

**CA-002 — Prioridade zerada (RF-002, RNF-001)**

- Dados alertas críticos/altos com correção
- Quando os lotes são concluídos
- Então não resta alerta corrigível nessas severidades e compilação/testes passam

**CA-003 — Risco explícito (RF-003)**

- Dado um alerta não corrigido
- Quando o slug é encerrado
- Então existe justificativa, mitigação, responsável e prazo de revisão

**Estratégia de validação**

Capturar `npm audit`, `dotnet list package --vulnerable --include-transitive` e Dependabot antes/depois; executar testes direcionados por lote e validações amplos ao final.

**Dependências e riscos**

Depende de `quality-and-test-foundation` para reduzir risco de upgrades. Atualizações major devem ser divididas e podem exigir adaptação de API.

**Suposições**

- O total de 99 alertas é um retrato e pode mudar.
- Credenciais atuais permitem leitura, mas não encerramento manual de alertas por supressão.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Limite inicial | Zerar críticos/altos corrigíveis; lotear demais | Confirmado | Prioriza risco e compatibilidade |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/remediacao-vulnerabilidades-dependencias/prd.md).
---

<a id="prd-visibilidade-posicionamento-funcionalidades"></a>

## PRD: Visibilidade e posicionamento de funcionalidades

- Status: pronto
- Responsável: não definido
- Atualizado em: 2026-08-04
- Validação de descoberta: confirmada
- Issues relacionadas: #228, #232

**Contexto e problema**

Itens como `Labon Pro (em breve)`, páginas `UnderDevelopment` e importação de planilha aparecem em jornadas de produção sem entrega funcional ou em contexto inadequado.

**Objetivo e métricas de sucesso**

Fazer a interface prometer apenas capacidades operacionais. Sucesso: nenhum recurso incompleto é alcançável na navegação de produção; rotas/ações órfãs são removidas; uma futura importação só reaparece em gestão de produtos com contrato ponta a ponta.

**Usuários e jornadas**

Usuários finais navegam sem placeholders; administradores não encontram importação quebrada na conta.

**Escopo**

**Incluído**

- Inventário de itens “em breve”, indisponíveis e `UnderDevelopment` alcançáveis.
- Remoção de entradas, rotas e imports mortos na produção.
- Remoção da importação da tela de conta.

**Fora de escopo**

- Implementar Labon Pro ou importação de planilha.
- Criar infraestrutura de sinalizadores de funcionalidade.

**Requisitos funcionais**

**RF-001 — Ocultar incompletos**

Funcionalidades não operacionais não devem aparecer nem ser alcançáveis em produção.

**RF-002 — Conta coerente**

A tela de conta não deve conter importação de bens; futura entrega deve pertencer ao módulo de produtos.

**RF-003 — Limpeza segura**

Remoção visual deve incluir rotas/imports sem uso sem afetar funcionalidades prontas.

**Requisitos não funcionais**

**RNF-001 — Clareza**

Textos e ações exibidos devem descrever capacidades disponíveis agora.

**RNF-002 — Manutenibilidade**

Não devem restar caminhos mortos ou avisos novos após a remoção.

**Critérios de aceitação**

**CA-001 — Produção sem placeholders (RF-001, RNF-001)**

- Dada uma compilação de produção
- Quando menus, homes e rotas públicas/autenticadas são percorridos
- Então não há item “em breve”, placeholder alcançável ou ação sem comportamento

**CA-002 — Importação (RF-002)**

- Dada uma conta de administrador
- Quando a página de perfil/conta abre
- Então a importação de bens não aparece

**CA-003 — Limpeza (RF-003, RNF-002)**

- Dados os itens removidos
- Quando lint, compilação e testes executam
- Então não restam imports/rotas mortos nem regressões

**Estratégia de validação**

Busca estática por textos/componentes, testes de navegação/rotas em Vitest e essenciais Playwright de menus por perfil.

**Dependências e riscos**

Pode revelar links diretos usados informalmente; inventariar antes de excluir rota.

**Suposições**

- Nenhum recurso incompleto precisa ser preservado em ambiente de desenvolvimento nesta entrega.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Exposição | Remover da produção até entrega completa | Confirmado | Sem sinalizadores de funcionalidade agora |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/visibilidade-posicionamento-funcionalidades/prd.md).
