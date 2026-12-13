# Product Requirements Document (PRD)

Esta página reúne os documentos de requisitos do produto do LabOn. As seções são publicadas automaticamente a partir dos PRDs versionados no repositório principal.

| PRD | Status | Atualizado em |
| --- | --- | --- |
| [Aumentar a cobertura de branches para 80%](#prd-aumento-cobertura-branches-80) | — | — |
| [cadastro de produtos](#prd-cadastro-de-produtos) | — | — |
| [Ciclo de vida de autenticação e credenciais](#prd-ciclo-vida-autenticacao-credenciais) | pronto | 2026-08-04 |
| [Cobertura de branches, badges e relatório HTML](#prd-cobertura-branches-badges-relatorio-html) | — | — |
| [Cobertura e segurança na CI](#prd-cobertura-e-seguranca-na-ci) | — | — |
| [Conciliação operacional de contas e estoque](#prd-conciliacao-operacional) | rascunho | 2026-11-15 |
| [Cadastro e contratos de dados de usuário](#prd-contratos-dados-usuario) | pronto | 2026-08-04 |
| [decisões e devoluções de empréstimos](#prd-decisoes-e-devolucoes-de-emprestimos) | — | — |
| [Documentação da primeira entrega](#prd-documentacao-primeira-entrega) | proposto para implementação | 2026-09-21 |
| [Exibição de datas de produtos no padrão brasileiro](#prd-exibicao-datas-produtos) | rascunho | 2026-11-25 |
| [Experiência de erros no frontend](#prd-experiencia-erros-frontend) | pronto | 2026-08-04 |
| [Frontend responsivo](#prd-frontend-responsivo) | pronto | 2026-08-04 |
| [Fundação de qualidade e testes críticos](#prd-fundacao-qualidade-testes) | pronto | 2026-08-04 |
| [Governança e evidências da entrega](#prd-governanca-e-evidencias-da-entrega) | — | — |
| [Integração e transferências entre laboratórios](#prd-integracao-laboratorios) | rascunho para validação com o cliente | 2026-11-03 |
| [integridade de produtos, lotes e histórico de saída](#prd-integridade-de-produtos-e-lotes) | — | — |
| [listagem e alertas de produtos](#prd-listagem-e-alertas-de-produtos) | — | — |
| [Manual de uso do LabOn](#prd-manual-usuario) | pronto | 2026-08-04 |
| [Modernização da esteira de contêineres](#prd-modernizacao-esteira-conteineres) | pronto | 2026-08-04 |
| [Navegação e experiência pós-autenticação](#prd-navegacao-pos-autenticacao) | pronto | 2026-08-04 |
| [Notificações e auditoria](#prd-notificacoes-e-auditoria) | rascunho | 2026-11-15 |
| [Observabilidade e teste de carga](#prd-observabilidade-e-carga) | parcial — #519 concluída após validação persistente no host público e promoção a main em 2026-12-04; #520 permanece parcial, com evidência sintética limitada. | 2026-12-04 |
| [Gestão de contêineres, logs, alertas e carga no ambiente publicado](#prd-operacao-e-observabilidade-da-vm) | aprovado | 2026-12-12 |
| [Importação e exportação de planilhas de materiais](#prd-planilhas-materiais) | aprovado para especificação | 2026-12-03 |
| [Privacidade e tratamento de dados pessoais conforme a LGPD](#prd-privacidade-e-lgpd) | aprovado | 2026-12-13 |
| [Proteção de acesso, autenticação e frontend](#prd-protecao-acesso-autenticacao) | pronto para especificação técnica | 2026-10-13 |
| [Proteção da API e do proxy](#prd-protecao-de-api-e-proxy) | rascunho | 2026-11-15 |
| [Cobertura crítica e acessibilidade](#prd-qualidade-critica-e-acessibilidade) | planejado | 2026-11-30 |
| [Qualidade verificável, cobertura de 90% e higiene de releases](#prd-qualidade-e-releases-unidade-2) | aprovado | 2026-12-10 |
| [Rastreabilidade de releases](#prd-rastreabilidade-de-releases) | — | — |
| [Reformulação integral do design do LabOn](#prd-reformulacao-design) | pronto para iniciar o plano de descoberta e design; implementação condicionada às aprovações abaixo | 2026-09-22 |
| [Remediação de vulnerabilidades de dependências](#prd-remediacao-vulnerabilidades-dependencias) | pronto | 2026-08-04 |
| [Preparação e retomada de releases](#prd-retomada-de-release) | pronto para planejamento | 2026-11-30 |
| [Segurança de contas e sessões](#prd-seguranca-de-contas-e-sessoes) | rascunho | 2026-11-15 |
| [Padronizar a seleção de datas civis no site](#prd-selecao-datas-site) | rascunho | 2026-11-25 |
| [Evidências e operação da Unidade 2](#prd-validacao-unidade-dois) | planejado | 2026-11-30 |
| [Visibilidade e posicionamento de funcionalidades](#prd-visibilidade-posicionamento-funcionalidades) | pronto | 2026-08-04 |

<!-- Página gerada automaticamente. Edite os PRDs no repositório principal. -->

---

<a id="prd-aumento-cobertura-branches-80"></a>

## PRD — Aumentar a cobertura de branches para 80%

- **Status** concluído
- **Responsável** a definir
- **Atualizado em** 2026-11-30
- **Validação de descoberta** dispensada pelo usuário

**Contexto e problema**

A issue [#505](https://github.com/ifpebj-ti/lab-solos/issues/505) estabeleceu a medição de cobertura de branches e um gate de CI de 70% por módulo, separando cobertura de linhas. O mantenedor informou que a cobertura atual está em 69% e, na issue [#512](https://github.com/ifpebj-ti/lab-solos/issues/512), definiu a meta de alcançar 80%.

A meta de 80% é um objetivo de qualidade para ampliar os testes. O usuário esclareceu que ela não deve elevar o gate da CI: a exigência automatizada continua em 70% por módulo. A inspeção do run [#45727800901](https://github.com/ifpebj-ti/lab-solos/actions/runs/45727800901), SHA `df1d55f1f0bb88f0a88d792a40efe010d75efe1a`, encontrou frontend em 76,82% (2708/3525 branches) no JSON de cobertura publicado e backend em **69,8% (2521/3610 branches)** no `Summary.json` do artefato HTML do backend. O valor de backend 91,67% (1540/1680) vinha de outro escopo: o coletor normalizado filtrava e deduplicava fontes, divergindo do relatório HTML visto pelo mantenedor. Para o backend, este PRD adota como medida o `Summary.json` do ReportGenerator que acompanha o artefato HTML; o gate e o JSON usado pelos badges devem espelhar suas contagens. T001 confirmou que a coleta e o gate usam essa fonte e identidade.

**Decisão confirmada pelo mantenedor em 26/11/2026:** durante toda a execução deste PRD, avaliar a cobertura de branches do backend exclusivamente pelas contagens `coveredbranches/totalbranches` do `Summary.json` publicado no artefato HTML do backend. O JSON consumido pelo gate deve repetir essas contagens no mesmo run e tentativa. Essa referência define tanto a seleção das tarefas seguintes quanto a verificação da meta de 80%; cobertura de linhas e qualquer contagem normalizada com escopo diferente não substituem essa medida. O gate permanece em 70%.

Na execução da PR [#513](https://github.com/ifpebj-ti/lab-solos/pull/513), Container CI run `45787172610`, tentativa 1, o frontend registrou 2833/3525 branches (80,37%) e o backend 2875/3610 (79,64% pela razão exata das contagens) no `Summary.json` do artefato HTML. O JSON backend do gate e dos badges registra os mesmos 2875/3610, no mesmo run e tentativa; `Coverage policy` aprovou com o limiar de 70%. O artefato identifica o SHA de medição `ea81004acaddb8fc6c10c022f3330c584b87f1c9` (a cabeça da PR é `d2a51377b1bd5bc87236356c3454073ffd951e1f`). O backend ainda precisa de 13 branches cobertos para chegar a 2888/3610 (80%). Todos os checks da Container CI passaram, inclusive Backend quality, quality baseline, CodeQL, Browser security E2E e Authentication E2E. Essa medição do artefato HTML é a referência para selecionar as próximas tarefas e avaliar o cumprimento da meta deste PRD.

Na execução mais recente da PR #513, Container CI run [#45790960272](https://github.com/ifpebj-ti/lab-solos/actions/runs/45790960272), tentativa 1, o frontend mediu 2833/3525 branches (80,36%) e o backend 2883/3610 (79,80% pela razão exata; 79,8% exibidos no HTML). O `backend-coverage.json` usado pelo gate repetiu as contagens e a identidade do mesmo run; `Coverage policy` aprovou com o limiar de 70%, e todos os checks da PR passaram. Para chegar a pelo menos 80% no backend são necessários 2888 branches cobertos; faltam 5.

No push para `develop` na Container CI run [#45807072189](https://github.com/ifpebj-ti/lab-solos/actions/runs/45807072189), SHA `645ea45dc1346d80eb2449f31522b927fdcf373e`, tentativa 1, o artefato `backend-html-coverage/Summary.json` mostrou 2883/3610 branches (79,8%). O JSON consumido pelo gate repetiu os contadores e a identidade dessa execução; a política de 70% passou. As linhas foram 28752/30074 (95,6%), apenas informativas. O Backend quality falhou em um teste, que T040 corrigiu e validou em execução posterior. Os 69,8% (2521/3610) referem-se ao baseline histórico do run #45727800901, anterior ao alinhamento do gate e à ampliação da cobertura.

A validação completa da PR [#515](https://github.com/ifpebj-ti/lab-solos/pull/515), Container CI run [#46474706498](https://github.com/ifpebj-ti/lab-solos/actions/runs/46474706498), tentativa 1, head `71e1ad809ec0a6e092b81595303b8d7c480c749d`, passou em todos os checks. O `Summary.json` e o `backend-coverage.json` usado pelo gate identificam a mesma medição (`27c5ad1bc96dd81fb092fa1526afd8f05e5df541`) e contam 2884/3610 branches backend (79,89% pela razão exata; 79,8% exibidos no HTML). `Coverage policy` aprovou com o gate de 70%. O frontend está em 2833/3525 branches (80,37%). Para o backend chegar a 80% são necessários 2888 branches; faltam 4. As linhas backend (28753/30076, 95,60%) permanecem informativas e não substituem a métrica de branches.

Na Container CI run [#46478645673](https://github.com/ifpebj-ti/lab-solos/actions/runs/46478645673), o artefato de cobertura da tentativa 1, SHA `e1a380f3db55765c40779d207088e0800bd02ce4`, confirma backend em 2897/3610 branches (80,25% pela razão exata; 80,2% no HTML) e frontend em 2833/3525 (80,37%). O `Summary.json` e o JSON do gate coincidem em contagem e identidade; `Coverage policy` passou mantendo o gate de 70%. Backend quality e os demais checks passaram. O Browser security E2E teve uma correspondência concorrente não pareada na primeira tentativa; a repetição dos jobs falhos na tentativa 2 passou, e a run terminou com sucesso. A linha backend ficou em 28757/30076 (95,60%), apenas informativa. Assim, ambos os módulos alcançaram a meta de 80% sem alterar filtros, exclusões ou o limiar da CI.

Sem essa distinção, a equipe pode tratar a meta como uma nova condição de bloqueio da CI ou não conseguir demonstrar quanto os testes avançaram. Também é importante evitar que o percentual suba por exclusões ou mudanças no escopo contabilizado, em vez de cobrir mais decisões relevantes.

**Objetivo e métricas de sucesso**

- Alcançar pelo menos 80% de cobertura de branches em cada módulo: frontend pelo relatório oficial do frontend e backend pelo `Summary.json` que alimenta o artefato HTML do backend.
- Manter a CI exigindo 70% de branches em cada módulo, usando para o backend as mesmas contagens mostradas no artefato HTML; a faixa entre 70% e menos de 80% continua aprovada pelo gate, embora ainda abaixo da meta desta melhoria.
- Manter cobertura de linhas como métrica separada e informativa.
- Registrar os valores e contagens por módulo antes e depois do trabalho, associados às execuções que os produziram.

**Usuários e jornadas**

- A pessoa desenvolvedora consulta os branches descobertos como não cobertos e acrescenta testes para decisões e comportamentos relevantes.
- A pessoa mantenedora compara a cobertura de cada módulo antes e depois e verifica se ambos atingiram 80%, sem alterar o bloqueio de 70% da CI.
- A pessoa revisora consulta os badges e relatórios existentes e encontra documentação que distingue claramente a meta de 80% da exigência automatizada de 70%.

**Escopo**

**Incluído**

- Registrar a linha de base de branches do frontend e do backend antes das alterações.
- Ampliar a suíte com testes de comportamentos e caminhos condicionais relevantes até que cada módulo alcance 80%.
- Preservar o gate da CI em 70% por módulo.
- Documentar, no README e no Plano de Testes, a diferença entre a meta de 80% e o gate de 70%.
- Manter resultados de frontend e backend visíveis individualmente, sem ocultar um módulo atrás de uma média.
- Fazer o gate, o JSON de backend usado pelos badges e o `Summary.json` do artefato HTML compartilharem as mesmas contagens de branches do ReportGenerator.

**Fora de escopo**

- Elevar o gate da CI de 70% para 80%.
- Criar uma exigência mínima de cobertura de linhas.
- Alterar o escopo da métrica para melhorar o percentual sem adicionar cobertura real; a correção para fazer o gate refletir o escopo já exibido no artefato HTML está incluída.
- Alterar requisitos funcionais da aplicação, regras de proteção de branches ou gates de segurança não relacionados.

**Requisitos funcionais**

**RF-001 — Alcançar a meta de cobertura por módulo**

Ao concluir esta melhoria, os relatórios oficiais devem mostrar pelo menos 80% de cobertura de branches separadamente no frontend e no backend. A cobertura deve resultar de testes que exercitam caminhos e decisões relevantes do código elegível.

**RF-002 — Preservar o gate automatizado de 70%**

A CI deve continuar exigindo pelo menos 70% de cobertura de branches em cada módulo, sem adotar 80% como limiar de aprovação. Relatórios ausentes ou inválidos e módulos abaixo de 70% continuam reprovando conforme a política existente.

**RF-003 — Comunicar meta e gate sem ambiguidade**

A documentação do README e do Plano de Testes deve identificar 80% como meta de cobertura e 70% como exigência do gate de CI, ambos aplicados a branches por módulo. A cobertura de linhas deve continuar identificada como uma métrica separada e informativa.

**RF-004 — Registrar a evolução da cobertura**

A linha de base e o resultado após a mudança devem apresentar frontend e backend separadamente, com percentuais e contagens de branches. Os resultados devem permitir identificar as execuções que os produziram.

**RF-005 — Usar no gate a mesma medição de backend exibida no artefato**

Para o backend, o gate e o JSON de cobertura usado pelos badges devem usar os valores inteiros `coveredbranches` e `totalbranches` de `summary` no `Summary.json` do ReportGenerator, o mesmo sumário apresentado pelo artefato HTML. Contar todos os assemblies que esse sumário inclui, sem filtro adicional. A decisão continua usando a razão sem arredondamento; linhas permanecem informativas.

**Requisitos não funcionais**

**RNF-001 — Preservar a integridade da medição**

O aumento deve decorrer de testes adicionais sobre o mesmo escopo de código elegível e da mesma definição de cobertura. Exclusões ou alterações de filtros não podem ser usadas para aumentar artificialmente o percentual.

**RNF-002 — Manter a rastreabilidade**

Os valores registrados antes e depois devem estar associados à revisão e à execução correspondente, sem apresentar resultados antigos como se fossem atuais.

**Critérios de aceitação**

**CA-001 — Linha de base por módulo (RF-004, RNF-002)**

- **Dado** a execução oficial mais recente disponível antes da mudança
- **Quando** a linha de base for registrada
- **Então** os percentuais e as contagens de branches do frontend e do backend aparecem individualmente, vinculados à revisão e à execução de origem
- **E** backend usa `Summary.json` do artefato HTML, que confirma a observação de aproximadamente 69% (2521/3610 no run #45727800901), sem atribuir esse valor ao frontend.

**CA-002 — Meta alcançada nos dois módulos (RF-001, RF-004, RNF-002)**

- **Dado** o relatório oficial de uma revisão após a inclusão dos testes
- **Quando** a melhoria for avaliada para conclusão
- **Então** frontend e backend apresentam pelo menos 80% de cobertura de branches cada um, com percentuais e contagens verificáveis.

**CA-003 — Gate continua em 70% (RF-002)**

- **Dado** resultados válidos de branches de ambos os módulos
- **Quando** cada módulo atinge pelo menos 70%, ainda que algum resultado esteja abaixo de 80%
- **Então** a CI aprova pelo gate de cobertura; esse resultado, porém, não atende à meta de conclusão desta melhoria.
- **E dado** que qualquer módulo esteja abaixo de 70%, ou que sua medição esteja ausente ou inválida
- **Quando** a CI avalia a cobertura
- **Então** o gate reprova conforme a regra existente.

**CA-004 — Documentação diferencia os percentuais (RF-003)**

- **Dado** o README e o Plano de Testes
- **Quando** uma pessoa consultar a política de cobertura
- **Então** encontra 80% como meta de qualidade e 70% como limiar de aprovação da CI, por módulo
- **E** encontra cobertura de linhas claramente separada e sem limiar de aprovação.

**CA-005 — Medição não é inflada por exclusões (RNF-001, RNF-002)**

- **Dado** os relatórios antes e depois da melhoria
- **Quando** suas contagens e fontes forem comparadas
- **Então** o aumento decorre de branches exercitados pelos testes e mantém o escopo de código elegível, com a origem dos resultados identificável.

**CA-006 — Gate de backend corresponde ao artefato HTML (RF-002, RF-005, RNF-002)**

- **Dado** o artefato HTML do backend produzido para uma execução completa de testes
- **Quando** o gate e o JSON backend que alimenta os badges forem gerados para a mesma execução
- **Então** suas contagens de branches cobertos e totais são idênticas às propriedades `coveredbranches` e `totalbranches` do `Summary.json` do artefato
- **E** o gate reprova uma razão exata abaixo de 70%, mesmo que a contagem normalizada anterior indicasse valor maior
- **E** a cobertura de linhas não altera a decisão.

**Estratégia de validação**

- Obter a linha de base oficial e registrar percentuais, contagens, revisão e execução para frontend e backend; para backend usar `Summary.json` do artefato HTML.
- Identificar caminhos condicionais não cobertos e verificar que os novos testes exercitam comportamentos relevantes.
- Conferir a conclusão apenas quando os dois módulos atingirem 80% no relatório oficial.
- Verificar que o gate continua aceitando resultados válidos de 70% ou mais por módulo, inclusive resultados abaixo da meta de 80%, e continua reprovando módulos abaixo de 70% ou resultados inválidos; confirmar que o backend usa as contagens inteiras do `Summary.json`.
- Comparar escopo e contagens para verificar que os percentuais não aumentaram por novas exclusões.
- Conferir o README e o Plano de Testes quanto à distinção entre meta de 80%, gate de 70% e métrica de linhas.

**Dependências e riscos**

- Depende da coleta, do relatório e do gate por módulo entregues na [#505](https://github.com/ifpebj-ti/lab-solos/issues/505) e na [PR #510](https://github.com/ifpebj-ti/lab-solos/pull/510).
- O backend normalizado anteriormente divergia do HTML. No run #45727800901, o artefato HTML informa 2521/3610 (69,8%), enquanto o JSON normalizado anterior informava 1540/1680 (91,67%). A nova fonte oficial do gate e da meta do backend é o `Summary.json` do artefato HTML; a tarefa inicial confirmará os dados da execução mais recente e registrará essa identidade.
- Com a contagem do backend observada no run #45727800901, 2521/3610 (69,8%) fica abaixo do gate de 70%; portanto a correção de medição pode revelar uma reprovação real até que novas execuções cubram branches suficientes. O limiar segue em 70%, sem tolerância baseada no valor arredondado.
- Uma meta por módulo evita que o resultado alto de um lado esconda o menor percentual do outro.
- Buscar o percentual sem priorizar o comportamento pode gerar testes frágeis ou pouco úteis; a revisão deve considerar a relevância dos caminhos cobertos.

**Suposições**

- A cobertura oficial continua dividida em dois módulos, frontend e backend, e o gate de 70% é aplicado separadamente a ambos; o backend usa as contagens agregadas do ReportGenerator `Summary.json` visível no artefato HTML.
- O usuário definiu 80% como meta para cada módulo, não como nova condição de aprovação da CI.
- Cobertura de linhas continua informativa, sem limite mínimo.

**Perguntas abertas**

Nenhuma decisão de produto bloqueia a especificação técnica. A diferença foi explicada: o HTML de backend mostra 69,8% (2521/3610) e o JSON normalizado anterior mostrava 91,67% (1540/1680) porque media outro escopo. A primeira tarefa confirma o run mais recente, mantendo o `Summary.json` como fonte oficial de backend.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Meta de cobertura | 80% por módulo | Confirmada na issue #512; frontend e backend devem chegar a 80% separadamente | Define o resultado necessário para concluir a melhoria. |
| Limiar de aprovação da CI | Manter 70% por módulo | Confirmado pelo usuário após a criação da issue; 80% não deve bloquear a CI | Mantém intacta a regra de aprovação existente. |
| Cobertura de linhas | Métrica informativa separada | Mantida conforme a política existente | Linhas não determinam o gate nem a meta desta melhoria. |
| Fonte da medição de backend | JSON normalizado filtrado ou sumário do artefato HTML | Usar as contagens do ReportGenerator `Summary.json` para gate, JSON de backend e badges | Confirmada pelo usuário após comparar o artefato de 69,8% com o JSON normalizado de 91,67% | O gate pode revelar valor abaixo de 70%; o resultado não será arredondado para passar. |
| Validação de descoberta | Dispensar nova sessão de perguntas | Dispensada conforme orientação anterior do usuário para não fazer perguntas e prosseguir com o contexto disponível | A distinção entre meta e gate foi confirmada diretamente pelo usuário; demais detalhes seguem a issue #512 e o PRD existente de cobertura. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/aumento-cobertura-branches-80/prd.md).
---

<a id="prd-cadastro-de-produtos"></a>

## PRD de cadastro de produtos

- **Status** — rascunho
- **Responsável** — a definir
- **Atualizado em** — 2026-11-15
- **Validação de descoberta** — dispensada pelo usuário

**Contexto e problema**

Em **Produtos > Adicionar**, a administração cadastra químicos e vidrarias. O formulário de químicos tem um campo de fórmula sem formatação por trecho, oferece CATMAT, usa o rótulo Fornecedor e permite selecionar Indefinido como Grupo. Os calendários dificultam informar anos distantes e a validade passada. O cadastro de vidrarias ainda oferece Altura e chama de Formato o que o laboratório chama de Categoria. A revisão do texto da máscara de data se aplica a toda ocorrência visível na interface.

| Issue de origem | Requisitos | Critérios |
| --- | --- | --- |
| [#461 — Máscara de datas em português](https://github.com/ifpebj-ti/lab-solos/issues/461) | RF-001 | CA-001, CA-002, CA-009 |
| [#462 — Subscrito por trecho na fórmula química](https://github.com/ifpebj-ti/lab-solos/issues/462) | RF-002, RNF-001 | CA-003 a CA-006 |
| [#463 — Peso Molecular, Marca e Grupo](https://github.com/ifpebj-ti/lab-solos/issues/463) | RF-003, RNF-002 | CA-007, CA-008 |
| [#464 — Entrada de datas e confirmação de cadastro vencido](https://github.com/ifpebj-ti/lab-solos/issues/464) | RF-001, RF-004, RF-005, RNF-001 | CA-009 a CA-013 |
| [#465 — Altura e Categoria de vidrarias](https://github.com/ifpebj-ti/lab-solos/issues/465) | RF-006, RNF-002 | CA-014, CA-015 |

**Objetivo e métricas de sucesso**

- Exibir `dd/mm/aaaa` em todas as ocorrências de orientação ao usuário antes grafadas com `yyyy`, mantendo a leitura numérica das datas preenchidas.
- Confirmar na consulta os dados e a formatação escolhidos nos cadastros de químicos e vidrarias.
- Demonstrar, com a data de referência controlada, a aceitação das datas válidas e os resultados distintos de confirmar ou cancelar um cadastro vencido.

**Usuários e jornadas**

A administração adiciona um produto, informa seus dados e consulta o registro salvo. Ao cadastrar um químico, pode digitar datas ou escolher ano, mês e dia no calendário, além de revisar o aviso antes de concluir o registro vencido. Qualquer usuário com acesso a um campo ou instrução afetada pela máscara encontra a indicação em português.

**Escopo**

**Incluído**

- Máscara visível em campos, instruções e mensagens de validação em toda a interface.
- Cadastro de químicos com subscrito opcional, dados de identificação e duas formas de entrada de datas, além da consulta dos valores salvos.
- Cadastro de vidrarias sem Altura, com o seletor Categoria e consulta do valor salvo.

**Fora de escopo**

- Mudança do formato interno de armazenamento, intercâmbio ou formatação de datas por causa da máscara exibida.
- Reformulação das telas de edição ou remoção de campos históricos dos produtos por causa da mudança nos formulários de cadastro.
- Nova política de estoque, de validade para outros tipos de produto ou de acesso por perfil.

**Requisitos funcionais**

**RF-001 — Exibir a máscara de data em português**

Todo campo, texto de orientação ou mensagem de validação que apresenta `dd/mm/yyyy` como indicação de preenchimento deve apresentar `dd/mm/aaaa`. Uma data já preenchida deve continuar legível em algarismos no padrão dia, mês e ano.

**RF-002 — Aplicar e remover subscrito nos trechos selecionados**

O campo de fórmula deve manter a digitação na linha de base e permitir aplicar ou remover subscrito nos trechos que o usuário escolher. O cadastro deve aceitar fórmulas com e sem formatação e a consulta deve preservar o texto e a formatação salvos.

**RF-003 — Capturar os dados de identificação do químico**

O cadastro de químicos deve oferecer **Peso Molecular** no lugar de CATMAT e exibir **Marca** no campo antes rotulado Fornecedor. Deve salvar e permitir consultar os valores informados. O seletor de **Grupo** deve oferecer os demais grupos válidos e excluir Indefinido da seleção de novos cadastros.

**RF-004 — Digitar ou selecionar fabricação e validade**

Os campos de fabricação e validade devem aceitar digitação em `dd/mm/aaaa` e permitir selecionar diretamente o ano no calendário antes de escolher mês e dia. Datas impossíveis devem receber mensagem de validação no campo correspondente.

**RF-005 — Confirmar o cadastro de um químico vencido**

Ao enviar um químico válido nos demais campos com validade anterior ao dia atual, o sistema deve informar que o produto está vencido e perguntar se deve adicioná-lo. Confirmar deve gravar a data informada. Cancelar deve devolver o formulário preenchido e impedir a gravação. Validade igual ao dia atual ou posterior segue sem esse aviso.

**RF-006 — Ajustar os dados de cadastro de vidrarias**

O formulário de cadastro de vidrarias deve permitir concluir o registro sem Altura e apresentar **Categoria** no seletor antes rotulado Formato. A categoria escolhida deve ser gravada e recuperada ao consultar o item.

**Requisitos não funcionais**

**RNF-001 — Operação por teclado e mensagens associadas aos campos**

As ações de formatação, a seleção de data e o diálogo de vencimento devem permitir concluir os caminhos previstos com teclado. Quando houver erro de data, o campo afetado e o motivo devem ser identificáveis.

**RNF-002 — Compatibilidade de consulta com registros anteriores**

Químicos cadastrados sem Peso Molecular ou com Grupo Indefinido e vidrarias com Altura informada devem continuar consultáveis, preservando os dados já gravados.

**Critérios de aceitação**

**CA-001 — Máscara nos estados vazio e inválido (RF-001)**

- Dado um campo, instrução ou mensagem que oriente sobre o formato de uma data
- Quando a interface apresentar a máscara em um campo vazio ou em uma validação
- Então a indicação de preenchimento antes apresentada como `dd/mm/yyyy` aparece como `dd/mm/aaaa`

**CA-002 — Data preenchida (RF-001)**

- Dado um campo ou uma consulta com a data de 5 de novembro de 2026 apresentada no padrão dia, mês e ano
- Quando o valor for exibido
- Então a data aparece como `05/11/2026`

**CA-003 — Digitação sem formatação (RF-002)**

- Dado o campo de fórmula de um novo químico
- Quando o usuário digitar `2H2O` sem aplicar formatação
- Então os dois números permanecem na linha de base

**CA-004 — Aplicação e remoção de subscrito (RF-002, RNF-001)**

- Dado o texto `2H2O` no campo de fórmula
- Quando o usuário selecionar somente o segundo `2` e aplicar o subscrito
- Então o campo apresenta `2H₂O` com o coeficiente na linha de base e permite remover a formatação do trecho antes de salvar, inclusive por teclado

**CA-005 — Consulta de fórmulas salvas (RF-002)**

- Dado um químico cadastrado com `2H2O` e outro com `2H₂O`
- Quando o usuário consultar as fórmulas dos registros
- Então cada fórmula mantém a grafia e a formatação escolhidas no cadastro

**CA-006 — Detalhe de fórmula existente (RF-002)**

- Dado um químico já cadastrado com fórmula sem subscrito
- Quando o usuário consultar sua fórmula
- Então a grafia salva continua legível com os caracteres em suas posições originais

**CA-007 — Identificação de um novo químico (RF-003)**

- Dado um cadastro de químico em preenchimento
- Quando o usuário selecionar um grupo válido, preencher Peso Molecular e Marca, salvar e consultar o registro
- Então os valores informados são recuperados, o cadastro exibe Marca e Peso Molecular, o campo CATMAT está ausente e Indefinido fica fora das opções de Grupo

**CA-008 — Consulta de um químico anterior (RNF-002)**

- Dado um químico cadastrado anteriormente sem Peso Molecular e com grupo legado, inclusive Indefinido
- Quando o usuário consultar o registro
- Então o registro continua disponível, os dados existentes são preservados e a ausência de Peso Molecular não resulta em um valor inventado

**CA-009 — Digitação e seleção direta do ano (RF-001, RF-004, RNF-001)**

- Dado cada campo de data do cadastro de químicos
- Quando o usuário digitar uma data válida ou escolher diretamente o ano no calendário e depois o mês e o dia, inclusive por teclado
- Então o formulário aceita o dia correspondente e o apresenta no padrão numérico `dd/mm/aaaa`

**CA-010 — Data impossível (RF-004, RNF-001)**

- Dado o campo de fabricação ou de validade editável
- Quando o usuário tentar enviar `31/02/2026` nesse campo
- Então o campo apresenta uma mensagem de data inválida e o produto permanece sem registro

**CA-011 — Confirmação de validade passada (RF-005, RNF-001)**

- Dado o cadastro preenchido com dados válidos e validade anterior ao dia atual
- Quando o usuário enviar os dados e confirmar no diálogo que informa o vencimento
- Então o produto é cadastrado uma vez com a validade informada

**CA-012 — Cancelamento de cadastro vencido (RF-005, RNF-001)**

- Dado o diálogo de confirmação exibido para uma validade passada
- Quando o usuário cancelar pelo controle do diálogo, inclusive por teclado
- Então volta ao formulário com os dados preenchidos e pode revisá-los, com o produto ainda sem registro

**CA-013 — Validade no dia atual ou no futuro (RF-005)**

- Dado um cadastro preenchido com dados válidos
- Quando a validade informada for igual ao dia atual ou posterior e o usuário enviar o cadastro
- Então o produto é cadastrado sem o diálogo de vencimento

**CA-014 — Categoria de vidraria sem informar Altura (RF-006)**

- Dado o formulário de cadastro de vidrarias
- Quando o usuário escolher uma opção no seletor Categoria, completar o cadastro e consultar o item
- Então o formulário apresenta Categoria no lugar de Formato, dispensa Altura e a consulta recupera a categoria escolhida

**CA-015 — Consulta de vidraria anterior (RNF-002)**

- Dado um registro de vidraria anterior com Altura gravada
- Quando a administração consultar o item após a mudança no formulário
- Então o registro continua disponível e seu dado histórico de Altura permanece preservado

**Estratégia de validação**

Revisar as ocorrências de texto visível e automatizar as jornadas dos formulários e da consulta com dados sintéticos. Conferir a navegação por teclado, a legibilidade das mensagens e a aplicação de subscrito apenas ao trecho selecionado. Usar uma referência de data controlada para observar validade passada, atual e futura e verificar o resultado persistido ou a ausência de registro após cancelar. Registrar os cenários aprovados, incluindo a leitura de produtos anteriores.

**Dependências e riscos**

- [Listagem e alertas de produtos](../listagem-e-alertas-de-produtos/prd.md) compartilha a interpretação de validade, com alerta operacional para químicos vencidos cadastrados.
- [Integridade de produtos, lotes e histórico de saída](../integridade-de-produtos-e-lotes/prd.md) estabelece a preservação de dados nas alterações. A troca de campos do cadastro exige atenção à leitura de registros anteriores.
- Referências do comportamento atual em [manual da administração](../../../../docs/manual/administrador.md#j07--cadastrar-materiais), [formulário de químicos](../../../../frontend/src/components/global/forms/create/FormQuimicos.tsx), [formulário de vidrarias](../../../../frontend/src/components/global/forms/create/FormVidraria.tsx), [entrada de data](../../../../frontend/src/components/global/inputs/DateInput.tsx), [formatação de data](../../../../frontend/src/function/date.ts) e [consulta do produto](../../../../frontend/src/components/screens/VerificationPage.tsx).

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#cadastro-e-alertas).

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Grilling | Aplicar a descoberta prevista na skill `create-prd` | Dispensado pelo usuário para as issues abertas | Os comportamentos confirmados vêm das issues e as decisões pendentes estão explícitas neste PRD. |
| Dia civil da validade | Usar um fuso institucional comum no servidor | Usuário aprovou `America/Sao_Paulo` como padrão | A data de validade conta até o fim do dia nesse fuso. Cadastro, Alertas e recálculos de validade em empréstimos usam a mesma referência. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/cadastro-de-produtos/prd.md).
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

<a id="prd-cobertura-branches-badges-relatorio-html"></a>

## PRD — Cobertura de branches, badges e relatório HTML

- **Status** pronto para especificação
- **Responsável** a definir
- **Atualizado em** 2026-11-25
- **Validação de descoberta** dispensada pelo usuário

**Contexto e problema**

A issue [#505](https://github.com/ifpebj-ti/lab-solos/issues/505) registra o esclarecimento dos professores: a meta mínima de 70% se refere à cobertura de branches, e a cobertura de linhas deve continuar visível como informação separada. A CI em `develop` mede linhas e aplica o limite de 70% a essa métrica. O README tem um badge genérico que aponta para as execuções, sem mostrar valores gerados. Não há um relatório HTML detalhado publicado junto à execução.

O Plano de Testes da Wiki, relacionado à issue [#494](https://github.com/ifpebj-ti/lab-solos/issues/494), também descreve a meta antiga de 70% em linhas. A regra e as referências precisam ficar coerentes entre CI, README e Wiki. Este PRD complementa a cobertura originalmente registrada em [#487](https://github.com/ifpebj-ti/lab-solos/issues/487) e substitui, para a meta de aprovação, a regra anterior baseada em linhas.

**Objetivo e métricas de sucesso**

- Aplicar o limite de 70% a branches em cada módulo, frontend e backend, sem calcular média entre os módulos.
- Continuar publicando cobertura de linhas por módulo, sem usá-la como condição de aprovação.
- Exibir no README os badges `coverage-lines` e `coverage-branches`, com valores provenientes da execução da Action.
- Disponibilizar um relatório HTML de cada execução bem identificada no GitHub, distinguindo frontend e backend.
- Manter a definição da métrica, os resultados e a retenção documentados no README e no Plano de Testes.

**Usuários e jornadas**

- A pessoa que contribui consulta os resultados de linhas e branches no próprio PR e identifica qual módulo ficou abaixo do limite.
- A pessoa revisora abre os badges no README, segue até o relatório da execução correspondente e compara os dois módulos.
- O professor consulta os indicadores atuais e consegue inspecionar os detalhes do relatório sem depender de percentuais escritos manualmente.

**Escopo**

**Incluído**

- Medir linhas e branches individualmente para frontend e backend.
- Exigir pelo menos 70% de branches em cada módulo.
- Exibir a cobertura de linhas sem aplicar a ela o limite de aprovação.
- Gerar e atualizar automaticamente os dois badges solicitados a partir de medidas vinculadas à mesma revisão e execução.
- Mostrar a pior cobertura entre os módulos nos badges, de modo que o módulo com resultado menor não fique oculto.
- Publicar no GitHub um relatório HTML detalhado, com retenção definida e informação suficiente para localizar a revisão e a execução que o produziu.
- Atualizar o README e o Plano de Testes da Wiki para distinguir a meta de branches da métrica informativa de linhas.
- Reprovar relatório ausente, inválido, incompleto ou associado a outra execução.

**Fora de escopo**

- Exigir um percentual mínimo para cobertura de linhas.
- Alterar a cobertura de testes ou os critérios funcionais da aplicação.
- Adotar um provedor externo de cobertura ou alterar a meta de 70% estabelecida pelos professores.
- Alterar as políticas de análise estática, os demais gates de segurança ou as regras de proteção das branches.

**Requisitos funcionais**

**RF-001 — Medir as duas métricas por módulo**

A execução deve apresentar cobertura de linhas e de branches para frontend e backend separadamente. Cada resultado deve identificar o módulo, a revisão, o identificador da execução e a tentativa correspondente.

**RF-002 — Aplicar o limite de branches**

A aprovação deve exigir no mínimo 70% de cobertura de branches em frontend e backend, avaliados de forma independente. Cobertura de linhas não participa dessa decisão.

**RF-003 — Atualizar badges automaticamente**

O README deve apresentar dois badges, `coverage-lines` e `coverage-branches`, cujos valores sejam gerados a partir das medições da Action. O valor exibido deve refletir o menor resultado entre frontend e backend; uma medição indisponível ou inválida deve aparecer como indisponível, não como um resultado anterior.

**RF-004 — Disponibilizar relatório HTML**

Cada execução deve publicar no GitHub um relatório HTML que apresente linhas e branches, seus resultados por módulo e a revisão/execução de origem. O README deve indicar como chegar ao relatório. A retenção do relatório deve estar documentada.

**RF-005 — Manter o Plano de Testes coerente**

O Plano de Testes deve informar que o limite de 70% é aplicado a branches por módulo, que linhas é uma métrica informativa, e como consultar badges e relatórios.

**Requisitos não funcionais**

**RNF-001 — Vincular e validar a origem das medidas**

As quatro medições devem pertencer à mesma revisão, execução e tentativa. Uma medida ausente, malformada, com denominador inválido ou identidade divergente não pode ser aprovada nem apresentada como atual.

**RNF-002 — Restringir a publicação automatizada**

A publicação persistente dos badges deve ocorrer apenas a partir de código confiável integrado em `develop`. Execuções de PR não devem receber permissão de escrita para publicação.

**RNF-003 — Documentar acesso e retenção**

O README e o Plano de Testes devem informar onde o relatório está disponível, quem consegue consultá-lo e por quanto tempo o artefato da execução fica retido.

**Critérios de aceitação**

**CA-001 — Medições separadas e identificadas (RF-001, RNF-001)**

- **Dado** uma execução válida das suítes de frontend e backend
- **Quando** a CI normaliza as medições
- **Então** há resultados de linhas e branches por módulo, todos ligados ao mesmo SHA, `run_id` e `run_attempt`.

**CA-002 — Limite de branches aplicado sem média (RF-002)**

- **Dado** um módulo com exatamente 70% de branches e outro com resultado acima do limite
- **Quando** o gate avalia os módulos
- **Então** o gate aprova.
- **E dado** qualquer módulo abaixo de 70% ou sem medição válida
- **Quando** o gate avalia a execução
- **Então** reprova e identifica o módulo e a causa.

**CA-003 — Linhas continuam informativas (RF-001, RF-002)**

- **Dado** que ambos os módulos atingem 70% de branches e pelo menos um tem menos de 70% de linhas
- **Quando** o gate avalia a execução
- **Então** a aprovação depende das branches, e os percentuais de linhas continuam visíveis sem reprovar por si sós.

**CA-004 — Badges atuais e sem ocultar o menor módulo (RF-003, RNF-001, RNF-002)**

- **Dado** resultados válidos de frontend e backend para uma execução integrada em `develop`
- **Quando** a Action atualiza os badges
- **Então** o README mostra `coverage-lines` e `coverage-branches` com valores gerados automaticamente e cada badge mostra o menor percentual dos dois módulos.
- **E dado** um resultado ausente ou inválido
- **Então** o badge correspondente mostra indisponibilidade em vez de reutilizar um valor antigo.

**CA-005 — Relatório HTML consultável (RF-004, RNF-001, RNF-003)**

- **Dado** uma execução com relatórios de frontend e backend
- **Quando** o professor segue a indicação do README até os artefatos da execução
- **Então** encontra HTML detalhado para os dois módulos, com linhas, branches, SHA, execução/tentativa e informação de retenção.

**CA-006 — Plano de Testes coerente (RF-005, RNF-003)**

- **Dado** o Plano de Testes da Wiki
- **Quando** a pessoa leitora consulta a política de cobertura
- **Então** encontra 70% como meta de branches em cada módulo, linhas como informação e links para o README e para a consulta dos relatórios.

**Estratégia de validação**

- Cobrir o limiar exato de 70%, valores abaixo, resultado de um módulo isoladamente abaixo e linhas abaixo de 70% com branches aprovadas.
- Cobrir relatório ausente, vazio, malformado, sem branches contabilizáveis ou de SHA/execução/tentativa divergente.
- Verificar a geração dos badges com os dois módulos, o menor percentual e o estado de medida indisponível.
- Em uma execução integrada, abrir os dois relatórios HTML a partir do GitHub e conferir os metadados de origem e retenção.
- Conferir que PRs não publicam nem recebem permissão de escrita e que o push confiável em `develop` atualiza os badges.

**Dependências e riscos**

- A atualização da Wiki se relaciona à issue #494 e deve respeitar o checkout local e as alterações preexistentes da página.
- A cobertura de branches pode ter denominadores distintos entre Vitest/V8 e Coverlet. Os coletores precisam aplicar filtros de fontes elegíveis de forma explícita e testada.
- A publicação de badges depende da permissão mínima do `GITHUB_TOKEN` no job confiável. Se o repositório não permitir escrita na branch dedicada, a Action deve falhar de forma visível e não expandir permissões automaticamente.
- Artefatos HTML podem expirar; o README deve encaminhar à execução e declarar a retenção, sem prometer disponibilidade permanente.

**Suposições**

- Frontend e backend continuam sendo avaliados como módulos separados.
- O branch badge representa o menor dos dois módulos, e o relatório detalhado apresenta ambos individualmente.
- O relatório de uma execução será retido por 30 dias, igual aos artefatos de cobertura existentes.

**Perguntas abertas**

Nenhuma decisão de produto permanece pendente. A permissão operacional para publicar na branch dedicada precisa ser conferida durante a execução da tarefa correspondente.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Métrica que governa o limite | Branches por módulo | 70% em branches; linhas informativas, conforme pedido registrado na issue #505 | Altera coletor, gate, badges e Plano de Testes. |
| Como exibir os módulos nos badges | Mostrar o menor percentual e detalhar ambos no relatório | Aprovado pela regra da issue: o badge não deve mascarar o módulo abaixo | Garante que o indicador resumido não esconda o resultado mais fraco. |
| Validação de descoberta | Dispensar nova sessão de perguntas | Dispensada pelo usuário; issue existente contém escopo e critérios | Permite concluir o PRD sem nova consulta. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/cobertura-branches-badges-relatorio-html/prd.md).
---

<a id="prd-cobertura-e-seguranca-na-ci"></a>

## PRD — Cobertura e segurança na CI

- **Status** rascunho
- **Responsável** a definir
- **Atualizado em** 2026-11-15
- **Validação de descoberta** dispensada pelo usuário

**Contexto e problema**

A avaliação da Unidade 1 pede evidência verificável de cobertura e de análise com Semgrep e OWASP ZAP. A CI já executa testes de frontend e backend e tem jobs de segurança, incluindo CodeQL e testes de navegador em stack descartável. O backend declara Coverlet, mas executar as suítes por si só não informa a parcela de código exercitada. O Plano de Testes da Wiki cita ZAP e JMeter sem indicar como comprovar as respectivas execuções. [Cobertura #487](https://github.com/ifpebj-ti/lab-solos/issues/487) · [Semgrep #489](https://github.com/ifpebj-ti/lab-solos/issues/489) · [ZAP #490](https://github.com/ifpebj-ti/lab-solos/issues/490) · [Plano de Testes #494](https://github.com/ifpebj-ti/lab-solos/issues/494)

**Objetivo e métricas de sucesso**

- Publicar cobertura de código por módulo e exigir pelo menos 70% em cada um na métrica documentada.
- Permitir que a equipe confirme no PR quando Semgrep e ZAP passaram, bloquearam ou ficaram sem evidência válida.
- Permitir que o avaliador parta do README ou da Wiki e localize a cobertura, os resultados disponíveis e os procedimentos para conferir cada camada de testes.

**Usuários e jornadas**

- A pessoa que contribui com uma mudança abre um PR, consulta as verificações, identifica o módulo ou regra que causou uma falha e encontra o relatório correspondente.
- A pessoa revisora verifica se o resultado corresponde à revisão do PR e se exceções de análise foram justificadas.
- O avaliador abre o badge de cobertura ou o Plano de Testes, distingue as ferramentas em uso das planejadas e localiza os registros de execução.

**Escopo**

**Incluído**

- Medição de cobertura no frontend com Vitest e no backend .NET, relatórios por módulo, verificação bloqueante na CI e badge no README.
- Análise estática defensiva com Semgrep para código React/TypeScript e .NET, mantendo a execução de CodeQL.
- Análise passiva com ZAP sobre o tráfego HTTP dos testes existentes na stack descartável da CI com dados sintéticos.
- Atualização do Plano de Testes na Wiki com as camadas executadas, seus ambientes, dados, comandos, gatilhos, verificações bloqueantes e resultados.

**Fora de escopo**

- Elevar o limiar de cobertura para 90% nesta entrega.
- Substituir CodeQL ou os testes atuais e acrescentar novas jornadas E2E.
- Varredura ativa, exploração de vulnerabilidades, geração de tráfego pelo ZAP, uso de ambientes reais ou de dados de produção.
- Implantação de uma ferramenta de desempenho apenas por constar no plano atual.

**Requisitos funcionais**

**RF-001 — Coletar e publicar cobertura por módulo**

A CI deve publicar para o frontend e para o backend o percentual de cobertura da revisão testada. A documentação deve definir a métrica usada no limiar, o que integra o cálculo e as exclusões. O README deve apresentar badge vinculado à cobertura gerada pela CI e indicar onde consultar os dois resultados. [#487](https://github.com/ifpebj-ti/lab-solos/issues/487)

**RF-002 — Exigir o limiar de cobertura de cada módulo**

A verificação de cobertura deve falhar quando pelo menos um módulo ficar abaixo de 70% na métrica definida. O resultado deve indicar qual módulo descumpriu o limiar ou ficou sem medição válida. [#487](https://github.com/ifpebj-ti/lab-solos/issues/487)

**RF-003 — Analisar o código com Semgrep**

Nos PRs abrangidos pelos eventos documentados, a CI deve executar análise estática defensiva com Semgrep para frontend e backend e disponibilizar o resultado de ambos à revisão. A política deve identificar o conjunto de regras, severidades ou condições bloqueantes e o tratamento de exceções justificadas. Um achado sujeito a bloqueio deve fazer a verificação falhar. CodeQL deve continuar na esteira. [#489](https://github.com/ifpebj-ti/lab-solos/issues/489)

**RF-004 — Analisar passivamente o tráfego HTTP dos testes**

A CI deve usar ZAP em modo exclusivamente passivo sobre o tráfego gerado pelos testes existentes da stack descartável, sem acrescentar requisições. A execução deve produzir relatório consultável e falhar quando detectar um achado enquadrado nas regras bloqueantes documentadas. [#490](https://github.com/ifpebj-ti/lab-solos/issues/490)

**RF-005 — Orientar a consulta à estratégia de testes**

O Plano de Testes da Wiki deve identificar testes unitários, de integração, ponta a ponta e de segurança em uso. Para cada camada deve informar o ambiente, os dados utilizados, o comando ou workflow, os gatilhos aplicáveis, as condições de falha e como consultar resultados. Deve documentar a meta de cobertura e orientar o leitor a localizar a execução e o relatório do ZAP. As ferramentas planejadas devem ter seu estado explícito. [#490](https://github.com/ifpebj-ti/lab-solos/issues/490) · [#494](https://github.com/ifpebj-ti/lab-solos/issues/494)

**Requisitos não funcionais**

**RNF-001 — Preservar o isolamento e proteger as evidências**

Todo tráfego avaliado pelo ZAP deve pertencer à execução dos testes existentes contra a composição descartável da CI, com dados sintéticos. Resumos e artefatos compartilháveis devem omitir segredos, credenciais e dados de sessão. [#490](https://github.com/ifpebj-ti/lab-solos/issues/490)

**RNF-002 — Vincular resultados à execução e registrar falhas de medição**

Relatórios e resumos devem indicar a execução ou revisão a que se referem e permitir distinguir aprovação, falha da política e ausência de resultado válido. A indisponibilidade de relatório deve ficar visível e não pode ser contabilizada como aprovação. [#487](https://github.com/ifpebj-ti/lab-solos/issues/487) · [#489](https://github.com/ifpebj-ti/lab-solos/issues/489) · [#490](https://github.com/ifpebj-ti/lab-solos/issues/490)

**Critérios de aceitação**

**CA-001 — Relatórios e badge conferíveis (RF-001, RNF-002)**

- **Dado** que as suítes de frontend e backend geram medidas válidas para a mesma revisão
- **Quando** a pessoa revisora consulta a execução da revisão testada e segue o badge no README
- **Então** encontra na execução o percentual de cada módulo e no README a referência à cobertura gerada pela CI, com acesso à definição da métrica e a seus critérios de inclusão e exclusão.

**CA-002 — Limite por módulo e medição indisponível (RF-002, RNF-002)**

- **Dado** um conjunto de execuções de validação com ambos os módulos no limiar ou acima dele, outro com apenas um módulo abaixo de 70% e outro com medição ausente ou inválida
- **Quando** a CI avalia cada execução
- **Então** aprova a verificação de cobertura no primeiro caso, falha identificando o módulo abaixo da meta no segundo e sinaliza no terceiro qual módulo ficou sem medida válida, sem aprovar a verificação.

**CA-003 — Políticas de análise estática (RF-003, RNF-002)**

- **Dado** um PR abrangido e amostras sintéticas que exercitam os casos de aprovação, bloqueio e exceção justificada previstos na política
- **Quando** a análise estática roda
- **Então** o resultado identifica a revisão e os dois módulos, o caso bloqueante falha, o tratamento da exceção é conferível e CodeQL continua disponível nos seus eventos documentados.

**CA-004 — Resultados da análise passiva (RF-004, RNF-001, RNF-002)**

- **Dado** que os testes existentes rodam na stack descartável da CI com dados sintéticos e respostas controladas, em uma execução sem achado bloqueante e em outra com um achado bloqueante
- **Quando** ZAP analisa passivamente o tráfego produzido pelos testes
- **Então** cada execução produz relatório vinculado ao resultado, o caso bloqueante falha, a análise fica restrita ao tráfego previsto e as evidências compartilháveis omitem dados de sessão e credenciais.

**CA-005 — Execução de segurança sem resultado válido (RF-003, RF-004, RNF-002)**

- **Dado** uma execução abrangida em que Semgrep não conclui ou o tráfego esperado para a análise passiva não está disponível
- **Quando** a CI consolida o resultado
- **Então** a execução identifica a verificação incompleta e a causa observada, sem registrá-la como aprovada.

**CA-006 — Plano de Testes consistente com a CI (RF-005)**

- **Dado** que o avaliador consulta o Plano de Testes da Wiki
- **Quando** segue referências amostrais de cada camada e o procedimento de consulta do ZAP
- **Então** encontra comandos ou workflows e resultados coerentes com a execução, com identificação dos ambientes, dados, gatilhos, bloqueios, meta de cobertura e itens planejados.

**Estratégia de validação**

- Automatizar verificações dos limiares nos dois módulos e validar o tratamento de resultados ausentes ou inválidos.
- Exercitar aprovação, bloqueio e exceção do Semgrep com amostras sintéticas de análise estática. Exercitar aprovação e bloqueio do ZAP com respostas de teste controladas, conferindo o isolamento e a publicação dos resultados.
- Conferir o badge a partir do README e navegar pelas referências da Wiki com o perfil destinado à avaliação. Guardar os links das execuções de aceite e de falha, os resultados dos módulos e a revisão da página.

**Dependências e riscos**

- As suítes atuais, os workflows `.github/workflows/container-ci.yml` e `.github/workflows/codeql-quality.yml`, o `docker-compose-security-e2e.yml` e a documentação de [fundação de qualidade e testes](../fundacao-qualidade-testes/prd.md) são o ponto de partida.
- Exclusões ou formatos de relatório diferentes podem gerar percentuais pouco comparáveis. A definição documentada e o vínculo com a execução permitem interpretar o número de cada módulo.
- A consulta pelo avaliador depende das permissões e da disponibilidade das evidências. O plano deve explicar como localizar os resultados enquanto permanecem consultáveis.

**Suposições**

- Suposição — A composição descartável e os testes HTTP existentes fornecem tráfego suficiente para validar o comportamento da análise passiva. Confirmar na especificação técnica.

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#cobertura-análise-defensiva-e-releases). A integração depende dos mantenedores, das regras pinadas, do ensaio passivo e do acesso do avaliador aos relatórios.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Validação de descoberta | Usar o recorte registrado nas issues e conferir a esteira existente | Grilling dispensado pelo usuário | Política e métrica pendentes permanecem explícitas para refinamento |
| Limiar e isolamento | Adotar 70% por módulo e limitar ZAP ao tráfego dos testes existentes | Escopo registrado em #487 e #490 | O limiar é individual e a análise HTTP é exclusivamente passiva |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/cobertura-e-seguranca-na-ci/prd.md).
---

<a id="prd-conciliacao-operacional"></a>

## PRD: Conciliação operacional de contas e estoque

- Status: rascunho
- Responsável: não definido
- Atualizado em: 2026-11-15
- Validação de descoberta: dispensada-pelo-usuário

**Contexto e problema**

A avaliação de segurança recomenda que os responsáveis revisem as contas privilegiadas e a integridade dos registros operacionais. A conciliação deve estabelecer uma referência verificável de permissões, saldos, unidades de medida e movimentações históricas. Cada regularização precisa de justificativa, autorização operacional, evidências de antes e depois e uma forma de retorno validada.

O produto representa contas e seus papéis em `Usuario.cs` e `UsuariosController.cs`. Produtos, lotes e empréstimos estão representados em `Produto.cs`, `Lote.cs`, `Emprestimo.cs`, `EmprestimoProduto.cs` e nos respectivos controladores. Esses módulos orientam a revisão dos conceitos e das relações entre os registros.

| Issue | Requisitos | Critérios |
| --- | --- | --- |
| [#470 — Contas privilegiadas e dados operacionais](https://github.com/ifpebj-ti/lab-solos/issues/470) | RF-001 a RF-006, RNF-001, RNF-002 | CA-001 a CA-010 |

**Objetivo e métricas de sucesso**

Obter uma decisão ou pendência registrada para cada conta privilegiada inventariada e cada divergência operacional incluída. Para cada regularização autorizada no ensaio controlado, demonstrar o estado anterior, o resultado esperado, o estado observado e uma evidência verificável de retorno. Identificar responsáveis e validar os três tipos de sinal previstos, concessão de papel, divergência de estoque e falha nos fluxos revistos.

**Usuários e jornadas**

- Responsável pelo acesso que valida o papel, o estado e a justificativa de cada conta privilegiada.
- Responsável pelo estoque que revisa saldos, unidades de medida, lotes e movimentações com base nas evidências disponíveis.
- Responsável pela operação que revisa a proposta, autoriza a aplicação, valida retorno e acompanha sinais de recorrência.

**Escopo**

**Incluído**

- Inventário de contas privilegiadas, permissões e pendências de validação.
- Comparação de saldos, unidades e movimentações históricas com as evidências aceitas pelos responsáveis.
- Proposta de regularização com revisão, autorização operacional, cópia de segurança, retorno, trilha e evidências.
- Definição e ensaio dos sinais de monitoramento em condições controladas.

**Fora de escopo**

- Correções de regras de produto previstas nos PRDs de segurança de contas, empréstimos e integridade de estoque.
- Aplicação de mudanças em ambiente operacional nesta entrega documental.

**Requisitos funcionais**

**RF-001 — Inventário de contas e decisões de acesso**

O inventário cobre as contas privilegiadas no recorte acordado e registra papel, estado, justificativa e resultado da revisão pelo responsável. A revisão distingue conta confirmada, regularização proposta e caso pendente. A identificação da conta fica disponível somente nas evidências de acesso restrito pertinentes à operação.

**RF-002 — Conciliação de registros operacionais**

A revisão identifica os registros afetados e compara saldos, unidades de medida e movimentações históricas com as referências aceitas pelos responsáveis. A proposta registra divergência, evidência disponível e correção esperada. Casos com evidência insuficiente ficam pendentes de decisão.

**RF-003 — Revisão e autorização da regularização**

Cada proposta deve indicar justificativa, escopo, responsáveis, critérios de conferência e relação com as regras existentes. Uma alteração só pode ser aplicada após revisão, disponibilização de cópia de segurança, validação do procedimento de retorno e autorização explícita do responsável pela operação para aquele recorte.

**RF-004 — Comparação e trilha do resultado**

A conferência registra o estado anterior, o resultado esperado e o estado observado de cada registro regularizado. A trilha vincula a mudança à justificativa, à autorização e à pessoa responsável pela execução ou validação. Divergências remanescentes são registradas para decisão.

**RF-005 — Retorno validado**

O procedimento de retorno deve identificar quem decide aplicá-lo e quais condições justificam seu uso. O ensaio controlado verifica recuperação de permissões e dados afetados e valida os resultados contra o estado de referência anterior à alteração.

**RF-006 — Sinais de acompanhamento**

O plano define como o responsável acompanha concessões de papel, divergências de estoque e falhas nos fluxos revisados. Para cada sinal, a equipe registra condição observável, responsável pela análise e forma de encaminhar um caso identificado.

**Requisitos não funcionais**

**RNF-001 — Privacidade e acesso à evidência**

Evidências de operação devem estar disponíveis aos responsáveis autorizados. O ensaio usa uma cópia controlada com dados sanitizados. Evidências compartilháveis de validação devem permitir a conferência das decisões e resultados sem expor informações identificáveis ou material de autenticação.

**RNF-002 — Integridade e rastreabilidade**

Cada regularização deve ser rastreável da divergência inicial até a validação final ou o retorno. A conferência deve identificar diferenças fora do escopo e divergências remanescentes para que o responsável decida os próximos passos.

**Critérios de aceitação**

**CA-001 — Revisão de contas privilegiadas (RF-001)**

- Dado um inventário sintético de contas privilegiadas com casos confirmados, divergentes e pendentes
- Quando o responsável revisa cada caso
- Então cada conta recebe estado de revisão e, para as regularizações propostas, há justificativa registrada

**CA-002 — Saldos, unidades e histórico (RF-002)**

- Dados registros sintéticos com saldos, unidades e movimentações coerentes e divergentes
- Quando o responsável compara os registros com a evidência de referência
- Então consegue identificar os registros afetados, documentar a diferença e indicar correção proposta ou pendência devido à insuficiência de evidência

**CA-003 — Ausência de divergências (RF-001, RF-002)**

- Dado um recorte revisado sem divergências de papéis ou registros operacionais
- Quando os responsáveis encerram a conferência do recorte
- Então a evidência registra o escopo revisado e o resultado sem regularizações propostas

**CA-004 — Proposta sem condição de aplicação (RF-003)**

- Dada uma proposta sem revisão, sem cópia de segurança disponível, sem procedimento de retorno validado ou sem autorização operacional
- Quando a prontidão do recorte é avaliada
- Então a proposta permanece pendente e a condição faltante fica documentada, sem alteração dos registros

**CA-005 — Comparação após regularização autorizada (RF-003, RF-004, RNF-002)**

- Dada uma proposta completa e autorizada para o ensaio com dados sanitizados
- Quando a regularização é conferida nessa cópia controlada
- Então a trilha permite ligar a autorização e sua justificativa aos estados anterior, esperado e observado de cada registro afetado e indicar divergências remanescentes ou diferenças fora do escopo

**CA-006 — Retorno no ensaio controlado (RF-005, RNF-002)**

- Dado um ensaio em que ocorre uma condição de retorno prevista
- Quando o responsável avalia e aplica o retorno na cópia controlada
- Então permissões e registros afetados são conferidos contra a referência anterior e o resultado do retorno fica registrado

**CA-007 — Acompanhamento após revisão (RF-006)**

- Dados eventos sintéticos que representem concessão de papel, divergência de estoque e falha em fluxo revisado
- Quando o plano de monitoramento é verificado
- Então cada caso pode ser identificado pelo sinal correspondente e encaminhado ao responsável indicado

**CA-008 — Acesso às evidências (RF-004, RNF-001)**

- Dadas evidências de conciliação e perfis com e sem autorização operacional
- Quando os perfis tentam consultá-las
- Então os responsáveis autorizados obtêm as evidências pertinentes, os demais perfis ficam sem acesso e o material compartilhável de validação usa dados sanitizados

**CA-009 — Pendência de comprovação (RF-001, RF-002, RF-003)**

- Dado um caso em que as evidências disponíveis não sustentam uma decisão de conta, saldo, unidade ou movimentação
- Quando o caso é revisado
- Então a pendência identifica a informação ou decisão faltante e o registro fica sem regularização até revisão conclusiva

**CA-010 — Continuidade da administração (RF-003, RNF-002)**

- Dada uma proposta de regularização de papéis com efeito sobre os administradores habilitados
- Quando o responsável confere o estado resultante proposto
- Então a revisão verifica a preservação de ao menos um administrador habilitado antes de autorizar qualquer aplicação

**Estratégia de validação**

Revisar a completude do inventário e da matriz de decisões e ensaiar conciliação, comparação, retorno e monitoramento em cópia controlada com dados sanitizados. Usar verificações repetíveis para comparar permissões, saldos, unidades, movimentações e recorte afetado. Registrar a revisão dos responsáveis, a autorização do ensaio, o comparativo e o resultado de retorno e acompanhamento. A eventual aplicação operacional depende da autorização específica do recorte.

**Dependências e riscos**

- A revisão de privilégios usa [Segurança de contas e sessões](../seguranca-de-contas-e-sessoes/prd.md) como referência para papéis e estados. A conciliação deve preservar a continuidade administrativa prevista em [Integridade de produtos, lotes e histórico de saída](../integridade-de-produtos-e-lotes/prd.md).
- A revisão de estoque e de histórico usa as invariantes de [Decisões e devoluções de empréstimos](../decisoes-e-devolucoes-de-emprestimos/prd.md) e [Integridade de produtos, lotes e histórico de saída](../integridade-de-produtos-e-lotes/prd.md). O inventário pode começar enquanto as decisões dessas regras seguem em revisão.
- [Notificações e auditoria](../notificacoes-e-auditoria/prd.md) fornece o contexto de autoria e histórico esperado para eventos que apoiam o acompanhamento.
- Evidência incompleta, divergência de unidades e movimentações registradas durante a conferência podem mudar a interpretação do saldo. A autorização depende de uma referência aceita e de um estado anterior comparável.

**Suposições**

- Suposição — Os responsáveis têm acesso autorizado às referências necessárias para revisar contas e registros. Quando a evidência não estiver disponível, o resultado é uma pendência explícita.

**Perguntas abertas**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#pré-requisitos-operacionais).

- Quem revisa contas, estoque e evidências de movimentação, quem autoriza a aplicação e quem decide o retorno?
- Qual é o recorte de contas, produtos, lotes, unidades e período histórico? Quais evidências os responsáveis aceitam quando as fontes divergem?
- Qual cópia de referência e quais condições de retorno devem ser validadas antes de autorizar o recorte operacional?
- Qual periodicidade e quais condições de acionamento cabem a cada sinal, e onde as evidências ficarão acessíveis aos responsáveis?

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Dispensa do grilling | Definir requisitos com base na issue e nas invariantes documentadas | Dispensada pelo usuário | Recorte, responsáveis e autorizações operacionais constam como decisões pendentes |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/conciliacao-operacional/prd.md).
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

<a id="prd-decisoes-e-devolucoes-de-emprestimos"></a>

## PRD de decisões e devoluções de empréstimos

- **Status** — rascunho
- **Responsável** — a definir
- **Atualizado em** — 2026-11-15
- **Validação de descoberta** — dispensada pelo usuário

**Contexto e problema**

No detalhe de uma solicitação pendente, as ações Aceitar e Rejeitar precisam permanecer distinguíveis durante a interação. Uma aprovação compromete o saldo e registra a saída, o que exige validações consistentes, inclusive quando o saldo muda entre a solicitação e a decisão. A devolução precisa verificar quem pode agir sobre o empréstimo em questão e identificar o responsável no registro de auditoria.

| Issue de origem | Requisitos | Critérios |
| --- | --- | --- |
| [#468 — Cores e interação das ações de decisão](https://github.com/ifpebj-ti/lab-solos/issues/468) | RF-001, RNF-002 | CA-001, CA-002 |
| [#471 — Quantidades, prazos e cálculos de estoque](https://github.com/ifpebj-ti/lab-solos/issues/471) | RF-002, RNF-001 | CA-003 a CA-006 |
| [#472 — Atualização atômica na aprovação](https://github.com/ifpebj-ti/lab-solos/issues/472) | RF-003, RNF-001 | CA-006 a CA-009 |
| [#477 — Responsabilidade na devolução](https://github.com/ifpebj-ti/lab-solos/issues/477) | RF-004, RF-005, RNF-001 | CA-010 a CA-013 |

**Objetivo e métricas de sucesso**

- Aceitar e Rejeitar permanecem identificáveis em repouso e ao passar o mouse, e cada ação conclui a decisão correspondente.
- As operações aceitas atendem aos limites documentados. Em recusas de validação, a variação do saldo e a quantidade de movimentações registradas são zero.
- Aprovações concorrentes respeitam o saldo inicial. Uma aprovação concluída produz uma única baixa por item, ainda que a decisão seja reenviada.
- Cada devolução efetivada tem um ator identificável na auditoria. Devoluções sem autorização sobre o recurso preservam estado e estoque.

**Usuários e jornadas**

- **Administrador** — abre um empréstimo pendente a partir da lista, decide e consulta o resultado. No fluxo autorizado do histórico, registra a devolução do empréstimo aprovado.
- **Solicitante autorizado** — informa quantidades válidas, envia a solicitação e consegue identificar a causa quando o sistema recusa um dado ou uma decisão por regra de negócio.
- **Mentor autorizado** — registra devolução apenas para empréstimos dentro de seu escopo de responsabilidade. A equipe autorizada a consultar auditoria identifica o responsável pelo registro.

**Escopo**

**Incluído**

- Cores, mudança visual e legibilidade dos botões no detalhe aberto a partir da lista.
- Validação de quantidades, prazos e cálculos de estoque na solicitação, na decisão e na gravação dos efeitos da movimentação.
- Consistência entre aprovação, baixa e movimentações, incluindo disputa de saldo, interrupções e reenvios.
- Autorização por empréstimo e identificação do ator na auditoria das devoluções.

**Fora de escopo**

- Devolução parcial, novo perfil e novo caminho de interface para mentores registrarem devolução.
- Ajuste dos saldos e históricos anteriores à correção, tratado em [Conciliação operacional](../conciliacao-operacional/prd.md).

**Requisitos funcionais**

**RF-001 — Distinguir Aceitar e Rejeitar no detalhe**

Em um empréstimo pendente aberto a partir da lista, **Aceitar** deve aparecer em verde e **Rejeitar**, em vermelho. Cada botão deve apresentar alteração visual perceptível ao passar o mouse e efetivar a decisão indicada por seu rótulo para o empréstimo exibido.

**RF-002 — Validar quantidades, prazos e cálculos**

O prazo de novas solicitações é de cinco dias corridos a partir do envio. Aceitar quantidades inteiras positivas na unidade cadastrada do produto, até o saldo disponível. Na aprovação, revalidar a quantidade e o saldo daquele momento, inclusive para solicitações já pendentes, que preservam a data prevista registrada. Recusar operações que produziriam saldo negativo ou fora da faixa suportada. Uma data, quantidade ou operação de estoque fora das regras deve receber uma resposta de domínio que indique a causa da recusa e preservar o saldo e as movimentações.

**RF-003 — Efetivar a aprovação de forma indivisível**

Uma aprovação deve completar conjuntamente a decisão, as baixas de estoque e as movimentações correspondentes. Quando outra decisão comprometer o estoque necessário, o sistema deve retornar um resultado de conflito identificável e preservar os dados já efetivados. Uma interrupção antes da conclusão deve preservar o estado anterior. Reenviar uma decisão já concluída deve produzir resposta previsível, com a decisão e a baixa registradas uma única vez.

Aprovar, rejeitar ou devolver com sucesso retorna `204`. Reenvio de ação efetivada e conflitos retornam `409` com códigos específicos. Quando a concorrência deixar o saldo insuficiente, a resposta identifica a insuficiência. A devolução de um empréstimo ainda não aprovado retorna `409` com código próprio. A interface explica o resultado por código e recarrega o estado gravado após conflito. Os casos constam no [contrato dos comandos](./techspec.md#respostas-dos-comandos-de-empréstimo).

**RF-004 — Autorizar devolução pelo vínculo com o empréstimo**

O sistema deve verificar, antes da devolução, o perfil habilitado e o escopo do ator sobre o empréstimo. Um Mentor autorizado deve poder devolver apenas os empréstimos do seu escopo de responsabilidade. O fluxo administrativo autorizado permanece disponível. A devolução efetivada restaura as quantidades do empréstimo aprovado, registra sua data efetiva e mantém separada a data prevista de devolução.

**RF-005 — Identificar quem efetivou a devolução**

A auditoria da devolução concluída deve vincular a ação ao empréstimo e identificar a pessoa autenticada que a realizou. O registro deve permitir consultar o momento e o responsável conforme as permissões de auditoria.

Cada baixa ou devolução registra uma única vez o empréstimo, o produto, a quantidade, o lote vinculado no momento da operação, quando houver, e a autoria. O registro é gravado junto da mudança no empréstimo e no saldo e serve de fonte para o histórico e a auditoria. Saídas e lotes antigos só são confirmados com evidência existente. Encaminhar lacunas à conciliação.

**Requisitos não funcionais**

**RNF-001 — Preservar a consistência dos dados gravados**

O saldo gravado deve permanecer não negativo e dentro da faixa admitida pelo domínio. Após cada operação, o estado do empréstimo, o saldo e as movimentações devem concordar, inclusive diante de conflitos, falhas e reenvios. Uma devolução concluída deve ser rastreável à pessoa responsável.

**RNF-002 — Preservar legibilidade e acionamento das decisões**

Os rótulos **Aceitar** e **Rejeitar** devem continuar legíveis em repouso e ao passar o mouse. Ambos os controles devem continuar identificáveis e acionáveis por teclado com foco perceptível.

**Critérios de aceitação**

**CA-001 — Ações visíveis no detalhe (RF-001, RNF-002)**

- Dado um empréstimo pendente aberto pela administração a partir da lista
- Quando a administração visualizar os botões, passar o mouse sobre cada um ou navegar até eles por teclado
- Então Aceitar aparece em verde e Rejeitar em vermelho, cada botão responde visualmente à passagem do mouse, o texto permanece legível e o foco é perceptível

**CA-002 — Decisões correspondentes aos rótulos (RF-001, RNF-002)**

- Dados dois empréstimos pendentes e aptos a receber decisão
- Quando a administração acionar Aceitar para um deles e Rejeitar para o outro, inclusive por teclado
- Então o primeiro passa a aprovado e o segundo a rejeitado, com o resultado exibido no detalhe correspondente

**CA-003 — Solicitação dentro dos limites (RF-002)**

- Dado um solicitante autorizado, produtos disponíveis e uma quantidade e um prazo dentro dos limites documentados
- Quando a solicitação for enviada
- Então o empréstimo é registrado como pendente, com os itens e a data prevista de devolução correspondentes, sem baixa antes da aprovação

**CA-004 — Limites e valores inválidos (RF-002, RNF-001)**

- Dado um conjunto de casos com valores nos limites admitidos e valores fora das regras de quantidade ou prazo
- Quando o sistema avaliar cada caso na etapa aplicável
- Então os casos válidos seguem quando as outras condições são atendidas, e os casos inválidos retornam a causa de validação sem modificar saldo ou movimentações

**CA-005 — Cálculo fora da faixa (RF-002, RNF-001)**

- Dado que um resultado de estoque excederia a faixa documentada do domínio
- Quando a operação de movimentação for avaliada
- Então o sistema retorna uma recusa de domínio previsível e mantém os saldos e as movimentações anteriores

**CA-006 — Revalidação do saldo no momento da aprovação (RF-002, RF-003, RNF-001)**

- Dado um empréstimo pendente válido cujo estoque disponível ficou insuficiente antes da decisão
- Quando a administração solicitar a aprovação
- Então o sistema informa a insuficiência, mantém o saldo não negativo e preserva as movimentações e o estado anteriores à tentativa

**CA-007 — Decisões concorrentes (RF-003, RNF-001)**

- Dado um conjunto de empréstimos pendentes válidos disputando um saldo finito
- Quando as decisões de aprovação forem processadas de forma concorrente
- Então a soma das baixas de aprovações efetivadas respeita o saldo inicial, e cada aprovação que ficar sem saldo recebe um resultado de conflito sem efeitos parciais

**CA-008 — Interrupção de uma aprovação (RF-003, RNF-001)**

- Dado um empréstimo pendente cuja aprovação ainda não foi concluída
- Quando ocorrer uma falha intermediária
- Então a consulta posterior apresenta o estado, os saldos e as movimentações anteriores à operação

**CA-009 — Reenvio da aprovação (RF-003, RNF-001)**

- Dado um empréstimo cuja aprovação foi efetivada
- Quando a mesma decisão for reenviada
- Então o resultado comunica a decisão já processada de modo previsível, com uma única baixa por item e uma única decisão efetivada

**CA-010 — Devolução pelo mentor responsável (RF-004, RF-005, RNF-001)**

- Dado um empréstimo aprovado, ainda não devolvido e no escopo de um mentor habilitado
- Quando o mentor registrar a devolução
- Então as quantidades são restituídas uma única vez, a data efetiva fica registrada e a auditoria identifica o mentor responsável

**CA-011 — Devolução fora do escopo (RF-004, RF-005, RNF-001)**

- Dado um empréstimo aprovado fora do escopo de um mentor, ou um ator sem permissão para devolução
- Quando o ator solicitar uma devolução
- Então o sistema recusa a operação e preserva o empréstimo, o saldo e os registros de devoluções efetivadas

**CA-012 — Devolução administrativa autorizada (RF-004, RF-005, RNF-001)**

- Dado um empréstimo aprovado, ainda não devolvido e acessível no fluxo administrativo autorizado
- Quando a administração registrar a devolução
- Então o detalhe apresenta a devolução registrada, os itens voltam ao estoque e a auditoria identifica quem realizou a operação

**CA-013 — Empréstimo inelegível para devolução (RF-004, RNF-001)**

- Dado um empréstimo ainda não aprovado ou com devolução já registrada
- Quando um ator autorizado sobre o recurso solicitar sua devolução
- Então o sistema informa a condição impeditiva e preserva o saldo e os registros de devolução existentes

**Estratégia de validação**

Demonstrar o detalhe de empréstimos pendentes no navegador, com evidências das cores, do estado ao passar o mouse e dos resultados das duas decisões. Cobrir com testes de integração e dados sintéticos os limites de validação, o saldo atualizado, as decisões concorrentes, a interrupção e o reenvio. Comparar o estado do empréstimo, do saldo e do histórico antes e depois de cada operação. Exercitar a matriz de atores e vínculos da devolução e verificar a presença da identidade correta na auditoria dos casos efetivados.

**Dependências e riscos**

- [Segurança de contas e sessões](../seguranca-de-contas-e-sessoes/prd.md) e o [PRD existente de proteção de acesso](../protecao-acesso-autenticacao/prd.md) situam as permissões de perfil e a autorização por recurso. O vínculo que permite devolver deve ficar explícito no aceite deste fluxo.
- [Integridade de produtos, lotes e histórico de saída](../integridade-de-produtos-e-lotes/prd.md) usa o saldo consistente e o registro da saída efetiva. [Notificações e auditoria](../notificacoes-e-auditoria/prd.md) trata a consulta à trilha de auditoria.
- Referências do comportamento atual em [manual da administração](../../../../docs/manual/administrador.md#j09--decidir-empréstimos), [manual do mentor](../../../../docs/manual/mentor.md), [detalhe do empréstimo](../../../../frontend/src/pages/loan/LoanHistory.tsx), [solicitação de empréstimos](../../../../frontend/src/pages/mentor/LoanCreation.tsx) e [operações de empréstimos](../../../../backend/LabSolos-Server-DotNet8/Controllers/EmprestimosController.cs).

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#empréstimos-e-integridade).

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Grilling | Aplicar a descoberta prevista na skill `create-prd` | Dispensado pelo usuário para as issues abertas | Os comportamentos confirmados vêm das issues e as decisões de domínio pendentes estão explícitas neste PRD. |
| Limites e legado (#471) | Formalizar a regra de prazo, quantidade e saldo | Usuário aprovou a regra registrada em RF-002 | Fecha a decisão D1 da especificação técnica. |
| Consistência do estoque e do histórico (#472, #477) | Coordenar as escritas e registrar os movimentos na mesma transação | Usuário aprovou a regra de [D4](./techspec.md#alternativas-e-decisões) | Histórico e auditoria passam a usar a evidência durável do movimento. |
| Respostas dos comandos (#472, #477) | Manter `204` para sucesso e distinguir as causas de conflito por código | Usuário aprovou a regra de [D2](./techspec.md#respostas-dos-comandos-de-empréstimo) | A interface informa o resultado e lê o estado gravado após conflito. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/decisoes-e-devolucoes-de-emprestimos/prd.md).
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

<a id="prd-exibicao-datas-produtos"></a>

## PRD: Exibição de datas de produtos no padrão brasileiro

- Status: rascunho
- Responsável: a definir
- Atualizado em: 2026-11-25
- Validação de descoberta: dispensada-pelo-usuário

**Contexto e problema**

A administração e as pessoas que acompanham o estoque consultam datas de fabricação e validade em listagens, alertas e detalhes de produtos. A issue [#507 — Corrigir a exibição de datas de produtos para o padrão brasileiro](https://github.com/ifpebj-ti/lab-solos/issues/507) registra valores como `11/13/2026 00:00:00` na coluna **Data de Validade**. O valor usa uma ordem mês/dia e inclui horário, embora represente uma data civil. A mesma evidência mostra `01/01/0001 00:00:00`. O código atual usa o valor mínimo de data como fallback em um caminho, indicando um marcador técnico de ausência.

O padrão desejado já aparece em textos e campos da interface em português do Brasil. A apresentação atual da data do produto não é uniforme e pode variar conforme a origem do texto e a localidade usada para produzi-lo, dificultando reconhecer dia e mês.

| Issue de origem | Requisitos | Critérios |
| --- | --- | --- |
| [#507 — Exibição de datas de produtos](https://github.com/ifpebj-ti/lab-solos/issues/507) | RF-001 a RF-003, RNF-001 e RNF-002 | CA-001 a CA-006 |

**Objetivo e métricas de sucesso**

- Exibir datas civis de fabricação e validade de produtos no padrão inequívoco `dd/MM/yyyy` em todas as listas, alertas e detalhes cobertos.
- Alcançar 100% de consistência nas superfícies de produto incluídas: nenhum valor de data civil apresentado em ordem mês/dia nem com horário.
- Preservar o dia informado ao consultar o produto, independentemente da localidade do servidor ou do navegador.

As métricas são verificadas na validação de aceite; esta entrega não exige telemetria de uso.

**Usuários e jornadas**

- **Administração do laboratório** — consulta os produtos e seus alertas, interpreta a validade e decide quais itens precisam de atenção.
- **Pessoa autorizada a consultar produtos** — abre uma listagem ou detalhe e reconhece a data de fabricação ou validade sem depender da localidade do dispositivo.

**Escopo**

**Incluído**

- Apresentação das datas de fabricação e validade de produtos nas listagens, no acompanhamento de alertas e nos detalhes acessíveis a partir dessas telas.
- Consistência da leitura para produtos químicos, vidrarias e demais tipos de produto que exibam esses campos.
- Apresentação explícita para datas ausentes ou que não possam ser interpretadas como datas válidas, sem expor valores técnicos brutos.
- Preservação do mesmo dia civil entre a consulta do produto e sua apresentação.

**Fora de escopo**

- Interação para digitar ou selecionar datas em formulários, coberta pela issue [#508 — Padronizar todos os campos de seleção de data do site conforme Químicos](https://github.com/ifpebj-ti/lab-solos/issues/508).
- Alteração das regras de validade, dos alertas, do cadastro de datas passadas ou do fuso institucional.
- Reformatação de registros que representam instantes com hora, como criação, empréstimos ou auditoria.
- Correção ou migração de valores históricos armazenados sem evidência suficiente sobre a data pretendida.

**Requisitos funcionais**

**RF-001 — Apresentar datas civis de produto em dia, mês e ano**

Toda data de fabricação ou validade de produto exibida ao usuário deve seguir `dd/MM/yyyy`, com dia antes do mês. O formato apresentado deve ser o mesmo em listagens, alertas e detalhes abrangidos, para qualquer tipo de produto que exponha a data.

**RF-002 — Distinguir data civil de instante com horário**

A fabricação e a validade, quando representam apenas um dia civil, devem ser mostradas sem componente de horário. A apresentação não deve sugerir uma hora que não faça parte do valor informado.

**RF-003 — Tratar datas ausentes, inválidas ou marcadas como ausência**

Quando uma data de produto estiver ausente, inválida ou representada pelo marcador de ausência `01/01/0001`, a interface deve apresentar o estado de ausência ou erro já reconhecível ao usuário. Ela não deve mostrar texto bruto da API, marcador interno ou uma data aparentemente válida que represente ausência.

**Requisitos não funcionais**

**RNF-001 — Manter leitura independente da localidade**

A ordem dia/mês/ano e o dia civil apresentado não podem variar conforme a localidade configurada no servidor, navegador ou dispositivo da pessoa usuária.

**RNF-002 — Preservar compreensão e acessibilidade**

A data deve estar disponível como texto legível e compreensível por tecnologias assistivas. A informação de dia, mês e ano não pode depender somente de cor, posição ou ícone.

**Critérios de aceitação**

**CA-001 — Data válida na lista de produtos (RF-001)**

- Dado um produto cuja data de validade corresponde a 13 de novembro de 2026
- Quando a administração consulta uma lista ou o acompanhamento de alertas
- Então a data aparece como `13/11/2026`, com dia antes do mês

**CA-002 — Mesma apresentação em diferentes localidades (RF-001, RNF-001)**

- Dado o mesmo produto e a mesma data civil
- Quando a consulta é feita em ambientes com localidades distintas
- Então a interface apresenta a mesma data no formato `dd/MM/yyyy`

**CA-003 — Data civil sem horário (RF-002)**

- Dado um produto com uma data de fabricação ou validade que representa somente um dia
- Quando o campo é exibido em uma lista, alerta ou detalhe
- Então a data aparece sem horário, inclusive sem `00:00:00`

**CA-004 — Valor ausente, inválido ou marcador de ausência (RF-003)**

- Dado um produto cuja data esteja ausente, não possa ser reconhecida como válida ou corresponda ao marcador `0001-01-01`
- Quando a interface renderiza o campo
- Então apresenta um estado de ausência ou erro compreensível e não exibe o valor bruto recebido

**CA-005 — Preservação do dia civil (RF-001, RNF-001)**

- Dado um produto com uma data civil válida
- Quando a pessoa usuária consulta o mesmo produto em uma tela diferente ou em outro ambiente de localidade
- Então o dia, o mês e o ano permanecem iguais aos do produto, sem deslocamento de calendário

**CA-006 — Data legível por tecnologia assistiva (RF-001, RNF-002)**

- Dado que uma pessoa consulta a lista ou o detalhe de um produto usando tecnologia assistiva
- Quando o campo de fabricação ou validade é lido
- Então a data é anunciada como texto compreensível com dia, mês e ano, sem depender de ícone, cor ou ordenação visual

**Estratégia de validação**

- Automatizar a apresentação de datas válidas, ausentes e inválidas nas superfícies de produto incluídas.
- Cobrir uma data em que dia e mês não possam ser trocados sem tornar o exemplo inválido, como 13 de novembro, e uma data em que ambos sejam menores ou iguais a 12 para garantir que o resultado não dependa de interpretação regional.
- Verificar visualmente as listagens, alertas e detalhes nos estados com data e sem data; confirmar que campos de data civil não exibam horário.
- Conferir na árvore de acessibilidade que a data de fabricação e validade é exposta como texto legível.
- Comparar a data consultada com a apresentada para detectar deslocamentos de dia.
- Registrar evidência visual da coluna **Data de Validade** que motivou a issue e das telas abrangidas após o aceite.

**Dependências e riscos**

- A issue #508 trata da interação de seleção e digitação de datas; este PRD trata da leitura de datas já consultadas. Os dois resultados devem manter o mesmo entendimento de dia civil.
- Valores textuais produzidos com convenções regionais diferentes podem ser ambíguos quando dia e mês são ambos menores ou iguais a 12. A validação não deve inferir um dia pretendido somente pela ordem do texto.
- O código usa o valor mínimo de data como fallback em um caminho de patch. A apresentação trata esse marcador como ausência sem regravar nem migrar o registro.

**Suposições**

- **Suposição** — Fabricação e validade são datas civis, sem horário relevante à leitura do usuário.
- **Suposição** — Quando não existir um valor de data utilizável, a tela deve usar o estado de ausência já adotado pelo produto para campos equivalentes, sem criar um novo significado de negócio.
- **Suposição** — A preferência confirmada pelo usuário é a apresentação brasileira `dd/MM/yyyy` nas telas de produto.
- **Suposição** — `01/01/0001` na evidência corresponde ao valor mínimo usado como marcador técnico de ausência, não a uma fabricação ou validade efetiva.

**Perguntas abertas**

Não há pergunta bloqueante para a apresentação. A procedência histórica de registros `0001-01-01` pode ser investigada separadamente; esta entrega os apresenta como ausência e não altera os dados armazenados.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Validar issues existentes por grilling | Aplicar o grilling da skill a requisitos já definidos | Dispensado pelo usuário para as issues existentes | O PRD segue a issue #507; dúvidas remanescentes ficam explícitas, sem interromper a documentação |
| Padrão visível de datas civis | Usar dia, mês e ano no padrão brasileiro e omitir horário de datas que não têm hora | Confirmado pelo usuário e registrado na issue #507 | Listas, alertas e detalhes de produto compartilham a mesma leitura |
| Valor `01/01/0001` | Apresentar o marcador de ausência como campo sem data e preservar o registro armazenado | Decidido autonomamente conforme a autorização do usuário e o fallback de valor mínimo encontrado no código | A interface não exibe `01/01/0001`; não há migração nem regravação do histórico |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/exibicao-datas-produtos/prd.md).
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

<a id="prd-governanca-e-evidencias-da-entrega"></a>

## PRD — Governança e evidências da entrega

- **Status** rascunho
- **Responsável** a definir
- **Atualizado em** 2026-11-24
- **Validação de descoberta** dispensada pelo usuário

**Contexto e problema**

A avaliação da Unidade 1 apontou lacunas para consultar o sistema e o backlog, entender as proteções das branches e conferir os alertas. O usuário esclareceu em 2026-11-24 que não existe protótipo independente aprovado: o cliente aprovou o próprio sistema LabOn em andamento. O sistema publicado passa a ser a referência visual da entrega; não se afirma que um protótipo Figma foi aprovado ou novamente testado. A issue de backlog informa que o Project é privado. A avaliação também identificou um único modelo de issue, ausência de instruções próprias de relato de segurança e de responsáveis por áreas, além de saídas de compilação versionadas em `backend/Tests`. [Referência do sistema #492](https://github.com/ifpebj-ti/lab-solos/issues/492) · [Backlog #493](https://github.com/ifpebj-ti/lab-solos/issues/493) · [Artefatos #495](https://github.com/ifpebj-ti/lab-solos/issues/495) · [Governança #496](https://github.com/ifpebj-ti/lab-solos/issues/496) · [Evidências #497](https://github.com/ifpebj-ti/lab-solos/issues/497)

**Objetivo e métricas de sucesso**

- Encontrar pelo README o sistema aprovado pelo cliente e os seis fluxos principais existentes; consultar estados, prioridades e vínculos no backlog pelo procedimento aprovado.
- Oferecer modelos de bug e melhoria, um canal privado funcional para relatos de segurança e responsáveis pelas áreas de revisão acordadas.
- Manter zero saídas geradas de `backend/Tests/bin` e `backend/Tests/obj` rastreadas pelo Git e demonstrar restauração, compilação e testes a partir de checkout limpo.
- Disponibilizar evidências datadas e verificáveis dos alertas consultados e das regras efetivamente aplicadas a `main` e `develop`.

**Usuários e jornadas**

- O avaliador abre o README ou os materiais de entrega e segue os caminhos indicados para consultar o sistema aprovado, o backlog e as evidências de segurança e proteção de branches.
- A pessoa que contribui escolhe o modelo de issue adequado, registra o comportamento esperado e abre um PR para revisão pela área responsável.
- A pessoa que identifica um possível problema de segurança encontra um canal privado com instruções de uso.
- A equipe de manutenção comprova as configurações consultadas e executa os testes do backend sem introduzir ruído de compilação na revisão.

**Escopo**

**Incluído**

- Referenciar no README o sistema LabOn aprovado pelo cliente e identificar os seis fluxos principais. Não exigir protótipo independente, pois não existe um aprovado no escopo informado pelo usuário.
- Definir com o responsável um meio de consulta ao backlog compatível com o barema, testar o acesso e atualizar os materiais de entrega.
- Retirar do índice os artefatos gerados em `backend/Tests/bin` e `backend/Tests/obj`, verificar o ignore e comprovar que os testes continuam executáveis.
- Oferecer modelos de bug e melhoria, instruções de divulgação responsável em `SECURITY.md` e responsabilidades de revisão em `CODEOWNERS`.
- Registrar evidências consultáveis sobre alertas do Dependabot e de code scanning e as proteções efetivamente aplicadas a `main` e `develop`.

**Fora de escopo**

- Redesenhar o sistema ou criar e validar um protótipo independente, que não integra o escopo aprovado pelo usuário.
- Alterar a visibilidade do Project #41 sem decisão do responsável sobre o meio de consulta e os dados autorizados.
- Alterar as regras de proteção ou corrigir alertas eventualmente encontrados durante a coleta.
- Limpar artefatos de outros diretórios ou reescrever o histórico do Git.

**Requisitos funcionais**

**RF-001 — Tornar o sistema aprovado encontrável pelo README**

A seção de telas do README deve trazer um link direto para o sistema LabOn aprovado pelo cliente e identificar os seis fluxos principais existentes. Não deve declarar a existência ou aprovação de um protótipo independente. [#492](https://github.com/ifpebj-ti/lab-solos/issues/492)

**RF-002 — Oferecer consulta verificável ao backlog**

O responsável deve definir um meio de acesso compatível com o barema e com os dados autorizados. Pelo meio aprovado, o avaliador deve conseguir consultar itens, prioridades, estados e vínculos com requisitos, PRDs ou issues. Os materiais de entrega devem indicar o link ou procedimento de acesso. [#493](https://github.com/ifpebj-ti/lab-solos/issues/493)

**RF-003 — Retirar saídas geradas do controle de versão**

Os artefatos gerados em `backend/Tests/bin` e `backend/Tests/obj` devem sair do índice Git e continuar fora das alterações versionáveis após restauração, compilação e testes. Essas atividades devem funcionar em checkout limpo. [#495](https://github.com/ifpebj-ti/lab-solos/issues/495)

**RF-004 — Orientar relatos de bug e melhoria**

O repositório deve oferecer modelos distintos para relatar bug e propor melhoria. Cada modelo deve orientar o registro do contexto, do resultado esperado e de critérios verificáveis no padrão de contribuição do projeto, incluindo a reprodução ou observação atual para relatos de bug. [#496](https://github.com/ifpebj-ti/lab-solos/issues/496)

**RF-005 — Indicar um canal privado de segurança**

O arquivo `SECURITY.md` deve informar como enviar relatos de segurança por um canal privado funcional, confirmado com as pessoas responsáveis pelo recebimento. [#496](https://github.com/ifpebj-ti/lab-solos/issues/496)

**RF-006 — Identificar responsáveis por áreas de revisão**

O arquivo `CODEOWNERS` deve associar as áreas acordadas a pessoas ou equipes confirmadas com as permissões adequadas para revisar. O repositório deve refletir a atribuição em um PR que altere uma dessas áreas. [#496](https://github.com/ifpebj-ti/lab-solos/issues/496)

**RF-007 — Registrar as evidências de alertas e proteções**

Os materiais da entrega devem indicar evidências datadas para o repositório `ifpebj-ti/lab-solos`. O registro de alertas deve mostrar contagens, filtros de estado e severidade aplicáveis e o nível de permissão usado na consulta a Dependabot e code scanning. O registro de proteção deve mostrar as regras efetivamente aplicadas a `main` e `develop` e os checks exigidos para cada branch. [#497](https://github.com/ifpebj-ti/lab-solos/issues/497)

**Requisitos não funcionais**

**RNF-001 — Limitar a exposição ao conteúdo autorizado**

O meio de consulta do backlog e os materiais de evidência devem expor somente os dados autorizados para o perfil da avaliação. O registro do perfil ou nível de acesso usado na coleta deve omitir credenciais. [#493](https://github.com/ifpebj-ti/lab-solos/issues/493) · [#497](https://github.com/ifpebj-ti/lab-solos/issues/497)

**RNF-002 — Delimitar a validade das evidências**

As evidências de segurança devem informar data, fonte, escopo, filtros e permissão usada. Quando uma consulta estiver indisponível ou incompleta, a limitação deve ficar explícita. Uma contagem igual a zero deve corresponder a uma consulta concluída com a permissão necessária. [#497](https://github.com/ifpebj-ti/lab-solos/issues/497)

**Critérios de aceitação**

**CA-001 — Referência ao sistema aprovado (RF-001)**

- **Dado** que o cliente aprovou o sistema LabOn em andamento e não existe protótipo independente aprovado
- **Quando** a pessoa avaliadora consulta a seção de telas do README
- **Então** encontra o sistema publicado e a lista dos seis fluxos existentes, sem que a documentação alegue aprovação de um protótipo separado.

**CA-002 — Consulta ao backlog com o perfil aprovado (RF-002, RNF-001)**

- **Dado** que o responsável aprovou o meio de consulta e o recorte de dados permitido
- **Quando** o avaliador segue o procedimento publicado com o perfil destinado à avaliação
- **Então** consegue verificar prioridades, estados e vínculos de uma amostra de itens com requisitos, PRDs ou issues, dentro do recorte autorizado.

**CA-003 — Validação de acesso ao backlog encontra bloqueio (RF-002, RNF-001)**

- **Dado** que o perfil destinado à avaliação recebe uma restrição de acesso ou visualiza um recorte incompleto
- **Quando** a equipe valida o procedimento e a amostra de itens
- **Então** registra a limitação e quais evidências faltam verificar, aguardando um meio aprovado que as torne consultáveis antes de aceitar a entrega.

**CA-004 — Restauração, compilação e testes sem artefatos rastreados (RF-003)**

- **Dado** um checkout limpo e os pré-requisitos usuais para os testes do backend
- **Quando** a pessoa revisora verifica o índice e executa a restauração, a compilação e os testes
- **Então** todos os comandos terminam com sucesso, nenhum artefato de `backend/Tests/bin` ou `backend/Tests/obj` consta no índice e os novos arquivos gerados nesses caminhos permanecem ignorados pelo Git.

**CA-005 — Seleção de modelos de issue (RF-004)**

- **Dado** que uma pessoa abre o seletor de criação de issue
- **Quando** examina os modelos de bug e melhoria
- **Então** encontra os dois modelos com orientações para descrever o contexto, o resultado esperado e critérios verificáveis adequados à demanda.

**CA-006 — Relato privado recebido (RF-005)**

- **Dado** um relato benigno de teste preparado com a equipe responsável
- **Quando** a pessoa segue as instruções de `SECURITY.md` e envia o relato pelo canal indicado
- **Então** a equipe confirma o recebimento em ambiente privado.

**CA-007 — Área encaminhada para revisão (RF-006)**

- **Dado** que a equipe acordou a área e confirmou o acesso dos responsáveis
- **Quando** um PR de teste altera arquivos dessa área
- **Então** a solicitação de revisão identifica os responsáveis definidos em `CODEOWNERS`.

**CA-008 — Evidências de alertas e regras conferíveis (RF-007, RNF-001, RNF-002)**

- **Dado** que a coleta foi realizada com permissão autorizada para verificar alertas e regras do repositório
- **Quando** uma pessoa revisora consulta o registro e compara uma amostra com a fonte
- **Então** encontra as contagens de Dependabot e code scanning com data, filtros e nível de acesso, além das regras e checks vigentes para `main` e `develop`, sem credenciais no material.

**CA-009 — Consulta de segurança parcial ou indisponível (RF-007, RNF-002)**

- **Dado** que a permissão utilizada não permite consultar uma fonte ou parte das regras
- **Quando** a equipe registra o resultado
- **Então** identifica o dado indisponível, o escopo consultado e a limitação observada, sem converter a falta de acesso em contagem zero.

**Estratégia de validação**

- Conferir documentalmente o link do sistema e os seis fluxos no README. A aprovação do sistema é informação confirmada pelo usuário; não representa uma nova sessão de avaliação nem teste de protótipo independente. Registrar separadamente os resultados de acesso ao backlog.
- Repetir restauração, compilação e testes do backend em checkout limpo e registrar a saída da lista de arquivos rastreados e o estado do Git após a execução.
- Conferir o seletor de issues, o recebimento de um relato benigno em canal privado e a atribuição de revisão em PR de teste.
- Coletar as consultas de alertas e proteções com acesso autorizado próximo à data da entrega. Registrar data, escopo, filtros, nível de acesso, regras aplicadas e checks exigidos. Conferir se as evidências consultáveis pelo avaliador respeitam as permissões aprovadas.

**Dependências e riscos**

- [Documentação da primeira entrega](../documentacao-primeira-entrega/prd.md), README, guia de contribuição e Project #41 fornecem o contexto. O usuário confirmou que o sistema em andamento foi aprovado pelo cliente; acesso ao Project ainda depende do responsável com permissão.
- Alertas e proteções podem mudar entre coleta e avaliação. O registro datado deve apontar para a fonte e identificar limites de acesso.
- Atribuições de revisão dependem de nomes, áreas e permissões confirmados. O canal de segurança depende de um destinatário que confirme o recebimento privado.

**Suposições**

- Fato confirmado pelo usuário em 2026-11-24 — O cliente aprovou o sistema LabOn em andamento; não há protótipo independente aprovado.
- Suposição — Os materiais de entrega atuais podem indicar o acesso ao sistema, ao backlog e às evidências após confirmação das permissões.

**Perguntas abertas**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#pré-requisitos-operacionais).

- Pergunta aberta — Qual meio de consulta ao backlog o responsável aprova para o perfil do avaliador e qual recorte atende ao barema?
- Pergunta aberta — Quais áreas, responsáveis com acesso e canal privado deverão constar de `CODEOWNERS` e `SECURITY.md`?
- Pergunta aberta — Quem fará a coleta autorizada de alertas e proteções para a Unidade 1 e em que meio as evidências poderão ser consultadas?

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Validação de descoberta | Usar o diagnóstico e o recorte registrados nas issues | Grilling dispensado pelo usuário | As decisões ainda necessárias aparecem nas perguntas abertas |
| Referência visual | Procurar protótipo independente e confirmar perfil | Usar o sistema LabOn em andamento, aprovado pelo cliente; não há protótipo independente aprovado | Confirmada pelo usuário em 2026-11-24 | O README lista o sistema e os seis fluxos da apresentação de 2026-11-04; não se alega nova sessão de avaliação |
| Acesso ao backlog | Validar o meio aprovado com o perfil destinado à avaliação | Meio pendente de confirmação do responsável em #493 | O aceite depende da consulta ao recorte autorizado |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/governanca-e-evidencias-da-entrega/prd.md).
---

<a id="prd-integracao-laboratorios"></a>

## PRD: Integração e transferências entre laboratórios

- Status: rascunho para validação com o cliente
- Responsável pela definição: Nathan Maciel
- Atualizado em: 2026-11-03
- Validação de descoberta: confirmada
- Confirmação da descoberta: usuário confirmou o escopo após 39 decisões de descoberta e a consolidação da rodada 40
- Validação com o cliente: pendente, conforme informado pelo usuário
- Etapa: requisitos de produto; não autoriza implementação nem representa aprovação do cliente

**Contexto e problema**

O LabOn gerencia materiais, estoques, usuários e empréstimos. Sua proposta histórica de **Comunicação InterLab** previa um mural de pedidos e ofertas de materiais entre laboratórios, com contato externo para combinar a transação. As telas eram protótipos com dados simulados e sem um fluxo operacional completo; posteriormente foram retiradas da navegação.

A necessidade atual é mais ampla: permitir que laboratórios parceiros encontrem materiais compartilháveis, solicitem uma cessão, negociem a quantidade, aprovem o compromisso e registrem saída e recebimento. As equipes precisam saber o que foi acordado, o que saiu e o que foi aceito pelo destinatário, com efeitos coerentes nos dois estoques.

O produto também precisa distinguir os laboratórios e suas equipes. A base atual não possui um vínculo explícito de laboratório em usuários e produtos. Portanto, organizar a operação por laboratório, admitir participantes e delimitar acessos são partes do escopo, e não capacidades existentes presumidas.

**Evidências do repositório**

- `README.md`: propósito de gestão de insumos, estoque e permissões.
- Histórico Git, commit `fbf70419c0091e68abffa5b2bdec97b6b2167554`: construção de telas de comunicação intercampi.
- Histórico `078b893^:frontend/src/pages/admin/ViewInfo.tsx`, `CreateInfo.tsx` e `frontend/src/components/global/table/ItemViewInfo.tsx`: pedidos/ofertas, dados simulados, submissão sem persistência e orientação de contato externo.
- `.codex/docs/specs/visibilidade-posicionamento-funcionalidades/techspec.md` e `tasks.md`: inventário e remoção das entradas não operacionais de InterLab.
- `.codex/docs/specs/reformulacao-design/prd.md`: reintroduzir InterLab não operacional não fazia parte do redesenho.
- `backend/LabSolos-Server-DotNet8/Data/Context/AppDbContext.cs`, `Models/Usuario.cs`, `Models/Produto.cs`, `Models/Lote.cs` e `Models/Academico.cs`: contexto atual sem organização explícita por laboratório; instituição textual de acadêmico não equivale a esse vínculo.
- `Enums/TipoProduto.cs`, `Enums/UnidadeMedida.cs` e modelos de produtos no mesmo projeto: químicos, vidrarias e outros, com unidades e características próprias.
- `docs/manual/perfis-e-permissoes.md`: perfis e jornadas atuais. As permissões InterLab definidas neste PRD são próprias desta funcionalidade; não devem ser deduzidas das permissões de empréstimo.

Os caminhos são evidências de contexto. Não prescrevem arquitetura, contratos técnicos, estrutura de dados ou reaproveitamento de componentes.

**Objetivo e métricas de sucesso**

Permitir uma cessão definitiva de material entre dois laboratórios parceiros, desde a descoberta até o recebimento, com compromisso de quantidade explícito, rastreabilidade das decisões e atualização dos estoques sem lançamentos manuais duplicados.

| Resultado | Medida e evidência de sucesso | Momento de validação |
| --- | --- | --- |
| Jornada completa utilizável | Dois laboratórios parceiros concluem uma cessão real: localizar, solicitar, acordar, reservar, registrar saída e confirmar recebimento. | Piloto após homologação. |
| Estoques coerentes | Na cessão do piloto, saída descontada da origem e quantidade aceita adicionada ao destino correspondem ao histórico, sem duplicação ou necessidade de repetir manualmente os lançamentos. | Homologação e piloto. |
| Compromissos respeitados | Os cenários de concorrência demonstram que uma quantidade reservada não pode ser comprometida ou retirada novamente. | Homologação controlada. |
| Exceções rastreáveis | Cancelamento, expiração, divergência, complementação, encerramento acordado e correção têm os resultados especificados e registros verificáveis pelos envolvidos. | Homologação controlada. |
| Acesso delimitado | A matriz de permissões é comprovada, inclusive para mentorados, não parceiros e administrador da rede. | Homologação controlada. |

Não foram definidas metas de adesão, volume de transferências, economia financeira ou redução percentual de tempo. Não atribuir esses resultados ao produto antes de pactuar uma linha de base e validá-los com o cliente.

**Usuários e jornadas**

**Papéis**

| Papel | Responsabilidades e limites |
| --- | --- |
| Administrador da rede | Validar dados institucionais e vínculo do responsável; aprovar ou recusar a admissão; administrar a participação e suspender laboratórios. O papel não concede acesso a estoques ou negociações. |
| Administrador do laboratório | Aprovar ingresso e definir perfil da equipe; estabelecer e encerrar parcerias; gerenciar catálogo; executar solicitações, negociações, saídas, recebimentos e resoluções em nome do próprio laboratório. |
| Mentor | Gerenciar catálogo e executar as mesmas operações de transferência do administrador local. Não pode, por esse papel, admitir laboratórios, aprovar ingresso na equipe ou estabelecer e encerrar parcerias. |
| Mentorado | Consultar diretório e catálogos dos parceiros do próprio laboratório. Não pode solicitar, negociar ou acessar transferências, comentários e seus avisos. |

Cada conta de equipe pertence a um único laboratório. As regras de provisionamento e eventual acúmulo do papel de administrador da rede precisam do refinamento indicado nas perguntas abertas; esse papel nunca concede permissões locais automaticamente.

**Jornadas principais**

1. O responsável solicita a admissão do laboratório. A administração da rede verifica os dados e o vínculo, registra a decisão justificada e, em caso de aprovação, libera a participação.
2. Uma pessoa solicita ingresso em um laboratório. O administrador desse laboratório aprova o vínculo e define seu perfil antes de conceder acesso.
3. Um administrador local encontra outro laboratório no diretório, solicita parceria e aguarda aceite da outra instituição.
4. Um administrador ou mentor publica materiais compartilháveis e a cota que pretende ceder. Parceiros consultam o catálogo; não recebem acesso ao estoque interno completo.
5. Um administrador ou mentor encontra um material e abre uma solicitação com uma quantidade. O fornecedor aprova integralmente, recusa ou propõe quantidade menor.
6. A aprovação integral reserva a quantidade; a contraproposta reserva somente após o aceite e nova verificação de disponibilidade. O fornecedor informa uma data limite para a saída.
7. Um administrador ou mentor da origem registra a saída principal pela quantidade acordada. O estoque de origem é descontado e o destinatário é avisado.
8. Um administrador ou mentor do destino informa quanto aceita, escolhe um registro compatível ou cria um novo, e confirma a entrada. Diferenças ficam pendentes para os dois laboratórios.
9. As equipes usam comentários e ações rastreáveis para complementar o que falta, encerrar uma divergência em comum acordo ou corrigir um lançamento equivocado.

**Vocabulário de produto**

- **Estoque interno:** saldo gerenciado pelo laboratório; não é integralmente exposto aos parceiros.
- **Cota compartilhada:** quantidade que o laboratório explicitamente decide disponibilizar para cessão. É consumida pelas saídas e não se recompõe automaticamente com novas entradas.
- **Quantidade reservada:** compromisso confirmado que permanece no estoque de origem até a saída, mas não pode ser destinado a outro uso.
- **Disponível para solicitar:** quantidade compartilhada ainda livre, limitada também pelo estoque efetivamente disponível e pelas reservas existentes.
- **Quantidade acordada:** quantidade aprovada integralmente ou aceita pelo solicitante em uma contraproposta.
- **Quantidade aceita:** parte do material recebido que o destinatário admite no próprio estoque. Pode ser zero em caso de recusa total.
- **Divergência:** diferença ainda não resolvida entre o acordado/enviado e o aceito, incluindo falta, avaria ou especificação incorreta.

**Escopo**

**Incluído**

- Operação com equipes, estoques e dados delimitados por laboratório dentro do LabOn.
- Vinculação dos dados existentes a um laboratório inicial, preservando contas, perfis e histórico.
- Admissão institucional sujeita a validação manual, ingresso de equipe sujeito a aprovação local e suspensão de participação.
- Diretório institucional e parcerias bilaterais entre laboratórios, inclusive de instituições diferentes.
- Catálogo selecionado por laboratório, com cota compartilhada para químicos, vidrarias e outros materiais.
- Cessões definitivas, um material por solicitação e uma saída principal pela quantidade acordada.
- Aprovação, recusa, contraproposta, aceite, reserva, cancelamento, expiração, saída e recebimento.
- Atualização dos estoques e preservação da procedência e das características do material recebido.
- Divergências, complementações, encerramento em comum acordo e correções de quantidade rastreáveis.
- Comentários vinculados à solicitação e avisos exclusivamente dentro do LabOn.
- Homologação controlada e piloto real entre dois laboratórios parceiros.

**Fora de escopo**

- Rastreamento de transporte, localização de carga, transportadora ou acompanhamento de entrega física.
- Empréstimos InterLab com obrigação de devolver ou repor materiais.
- Vários materiais em uma solicitação ou divisão planejada da saída principal em vários envios.
- Rede de materiais aberta a qualquer laboratório sem parceria aceita.
- Exposição do estoque interno completo e renovação automática de cotas compartilhadas.
- Integração de estoque com outros softwares ou participação de parceiros cujo estoque permaneça exclusivamente em outro sistema.
- Uma conta de equipe vinculada simultaneamente a vários laboratórios.
- Chat geral entre laboratórios e avisos por e-mail.
- Transferência de materiais vencidos mediante exceção de autorização.
- Acesso geral do administrador da rede aos estoques e negociações.
- Definição de arquitetura, contratos técnicos, estrutura de dados e plano de implementação; pertencem às próximas etapas do SDD.

**Requisitos funcionais**

**RF-001 — Delimitar a operação por laboratório**

O produto deve identificar a qual laboratório pertencem contas de equipe, materiais, estoques e operações. Cada conta de equipe deve ter um único vínculo de laboratório. Permissões locais e dados internos ficam restritos a esse vínculo, salvo o acesso compartilhado expressamente definido para parcerias e transferências.

**RF-002 — Preservar a base existente**

A introdução de laboratórios deve vincular os dados atuais a um laboratório inicial, preservando contas, perfis, saldos, relacionamentos e histórico. A habilitação da rede não deve publicar automaticamente esse estoque nem criar parcerias.

**RF-003 — Solicitar admissão institucional**

O responsável deve solicitar a inclusão do laboratório informando nome do laboratório, instituição, localização, contato institucional e sua identificação. A solicitação ainda não aprovada não autoriza participação no diretório de laboratórios admitidos, consulta de catálogos ou operações InterLab.

**RF-004 — Validar e decidir a admissão**

O administrador da rede deve validar manualmente os dados institucionais e o vínculo do responsável por meio de contato institucional verificável. Deve registrar o resultado e uma decisão de aprovação ou recusa com justificativa. A validação com o cliente deste PRD não substitui a validação institucional de cada participante.

**RF-005 — Aprovar ingresso e perfil de equipe**

A pessoa deve poder solicitar ingresso em um laboratório. Somente um administrador desse laboratório pode aprovar o vínculo e definir o perfil. A simples escolha de laboratório no cadastro não concede acesso e não permite um segundo vínculo simultâneo.

**RF-006 — Aplicar os papéis InterLab**

Administradores locais e mentores devem poder gerenciar o catálogo e operar todas as ações de transferência autorizadas pelo lado que representam e pelo estado da solicitação. Mentorados só consultam diretório e catálogos de parceiros. O papel de administrador da rede não concede acesso a estoques, transferências ou comentários.

As permissões de catálogo não ampliam automaticamente as permissões de edição do estoque interno fora desta funcionalidade. Encerrar uma divergência ou aceitar uma correção que depende do outro laboratório não pode ser substituído por uma segunda ação de alguém do mesmo laboratório.

**RF-007 — Consultar diretório institucional**

Os participantes autorizados devem encontrar laboratórios admitidos por nome, instituição e localização. Antes de uma parceria aceita, o diretório expõe somente identificação institucional, sem catálogo, saldo interno ou negociações. Estados sem participantes ou sem correspondências de busca devem ser informados claramente.

**RF-008 — Estabelecer parceria bilateral**

Somente administradores locais devem enviar, aceitar ou recusar solicitações de parceria em nome do próprio laboratório. O aceite da outra parte libera acesso ao catálogo compartilhado. Uma solicitação pendente não equivale a uma parceria e não libera esse acesso.

**RF-009 — Encerrar parceria preservando compromissos**

Somente administradores locais podem encerrar uma parceria. O encerramento deve bloquear o acesso aos catálogos e novas solicitações entre as partes, preservando o acesso às solicitações existentes para acompanhamento, conclusão ou cancelamento conforme seu estado. O histórico das transferências realizadas permanece acessível aos participantes autorizados.

**RF-010 — Gerenciar e pesquisar o catálogo compartilhado**

Administradores locais e mentores devem escolher quais materiais do próprio laboratório publicar ou retirar do catálogo e informar a quantidade disponibilizada. Parceiros autorizados devem encontrar os materiais publicados e sua quantidade compartilhada disponível. Químicos, vidrarias e outros materiais são elegíveis, respeitadas suas características, unidades e validade.

A retirada de uma publicação ou alteração da cota não deve apagar o histórico nem desfazer silenciosamente uma reserva confirmada.

**RF-011 — Controlar a cota e a disponibilidade**

A quantidade publicada deve funcionar como uma cota que se esgota com as transferências. Reservas reduzem temporariamente o disponível para novas solicitações; uma saída consome a quantidade correspondente da cota. Cancelar ou expirar antes da saída libera a reserva sem consumir a cota. Aumento da cota depende de ação explícita de administrador local ou mentor.

Novas entradas de estoque não renovam a cota automaticamente. O catálogo nunca deve prometer uma quantidade superior ao estoque efetivamente disponível para aquele uso. Uma redução do estoque interno não pode consumir quantidades já reservadas.

**RF-012 — Bloquear materiais vencidos**

Materiais com validade vencida não podem ser publicados, aprovados ou enviados. A validade deve ser reavaliada na saída, mesmo quando o material estava válido na aprovação. Se vencer durante a reserva, a saída é bloqueada e a transferência pode ser cancelada. Materiais sem exigência de validade seguem as regras aplicáveis à sua categoria.

**RF-013 — Solicitar uma cessão definitiva**

Um administrador local ou mentor deve solicitar um único material publicado por um parceiro, indicando uma quantidade válida na unidade desse material. A solicitação deve identificar origem, destino, material e quantidade, sem obrigação de devolução. Solicitações pendentes não reservam estoque. Quantidades inválidas ou superiores ao disponível informado no momento da solicitação devem receber um resultado claro, sem criar um compromisso indevido.

**RF-014 — Aprovar integralmente ou recusar**

O laboratório fornecedor, por administrador local ou mentor, deve poder aprovar a quantidade solicitada ou recusar a solicitação. A aprovação depende de material elegível e disponibilidade atual tanto no estoque quanto na cota. Uma aprovação sem disponibilidade suficiente deve ser impedida e informada, sem baixa ou reserva parcial implícita. A recusa não movimenta estoque.

**RF-015 — Propor e aceitar quantidade menor**

O fornecedor deve poder propor quantidade positiva menor que a solicitada. O solicitante deve aceitar expressamente antes de a transferência prosseguir. A proposta pendente não reserva material. No aceite, o sistema deve verificar novamente validade, prazo e disponibilidade; somente um aceite viável confirma a quantidade acordada e a reserva.

Se a disponibilidade tiver ficado insuficiente, a proposta não pode ser confirmada como se houvesse reserva; as partes devem ser informadas e poder renegociar pelo fluxo de contraproposta. Recusar a proposta ou cancelar antes da saída não movimenta estoque.

**RF-016 — Reservar o compromisso confirmado**

A aprovação integral e o aceite viável de uma contraproposta devem reservar a quantidade acordada no estoque de origem. Uma reserva não é baixa física, mas deve impedir a destinação da mesma quantidade a outra transferência ou retirada interna. Confirmações concorrentes não podem reservar o mesmo saldo mais de uma vez.

**RF-017 — Definir prazo e expirar antes da saída**

O fornecedor deve informar uma data limite para a saída ao aprovar ou fazer uma contraproposta. O prazo deve ficar visível aos dois lados. O aceite de uma contraproposta vencida deve ser impedido. Se o prazo vencer antes da saída, a transferência deve expirar, liberar eventual reserva e avisar os dois laboratórios. Uma saída já registrada não deve ser desfeita pelo vencimento posterior desse prazo.

**RF-018 — Cancelar antes da saída**

Administradores locais e mentores de qualquer uma das partes devem poder cancelar antes da saída, inclusive depois de uma aprovação ou aceite. O cancelamento libera eventual reserva e avisa a outra parte, sem baixa ou entrada de estoque. Após a saída, cancelamento não pode substituir recebimento, divergência ou correção rastreável.

**RF-019 — Registrar a saída principal**

Um administrador local ou mentor da origem deve registrar uma única saída principal correspondente à quantidade acordada e reservada, respeitando validade e prazo. A operação deve converter o compromisso em baixa no estoque de origem, consumir a cota correspondente e avisar o destinatário.

A saída principal não pode ser planejada em parcelas. Repetir sua confirmação não pode gerar outra baixa. O histórico deve indicar material, quantidade, unidade, origem, destino, responsável e momento da saída.

**RF-020 — Registrar recebimento e entrada**

Um administrador local ou mentor do destino deve registrar quanto aceita do material enviado, inclusive zero em caso de recusa total. A quantidade aceita deve entrar no estoque do destino uma única vez e o laboratório de origem deve ser avisado. Confirmar o recebimento não registra rastreamento de transporte.

O recebimento deve permitir escolher um registro compatível ou criar um novo. Deve preservar a procedência da transferência e os dados do material, impedindo a soma em registros incompatíveis, como lote, validade, especificação ou unidade diferentes.

**RF-021 — Abrir e acompanhar divergência**

Recebimento inferior ao acordado, avaria ou especificação diferente devem permitir registrar quantidade aceita, justificativa do problema e divergência pendente sobre o restante. Somente o que foi aceito entra no estoque disponível. Os dois laboratórios devem poder identificar o que foi enviado, aceito e continua pendente; um recebimento parcial não deve encerrar silenciosamente a transferência.

**RF-022 — Resolver por complementação ou acordo**

As partes devem poder resolver uma divergência por complementação ou por encerramento justificado sem reposição, com concordância dos dois laboratórios. Uma complementação deve ter seus próprios registros vinculados de saída e recebimento, refletindo as quantidades efetivamente movimentadas nos estoques e sem reutilizar a baixa da saída principal como se fosse uma nova saída.

O encerramento sem reposição preserva no histórico a diferença, a justificativa e a concordância das partes; não cria uma entrada fictícia. A ausência de obrigação de devolução da cessão não elimina a necessidade de resolver uma divergência. O tratamento de retornos físicos de materiais recusados e de complementações envolvendo laboratório suspenso depende das perguntas abertas.

**RF-023 — Corrigir quantidade com acordo rastreável**

Um laboratório deve poder propor a correção de uma quantidade de saída ou recebimento lançada por engano, com justificativa. A concordância do outro laboratório é necessária antes de alterar os estoques. Os registros originais devem ser preservados, identificando proposta, responsáveis, decisão e efeitos do ajuste.

Uma correção que retire material de algum estoque depende de disponibilidade suficiente e não pode consumir outra reserva. Sem concordância ou sem disponibilidade necessária, o ajuste não deve ser aplicado nem sobrescrever o registro original.

**RF-024 — Comentar no contexto da solicitação**

Administradores locais e mentores dos laboratórios envolvidos devem poder trocar comentários vinculados à solicitação, inclusive para esclarecer especificações e resolver divergências. Os comentários integram o histórico e não constituem um chat geral. Comentários não substituem os aceites e ações explícitas exigidos para alterar compromissos ou estoques.

**RF-025 — Avisar dentro do LabOn**

Eventos que exigem ação ou ciência devem produzir avisos dentro do LabOn, sem e-mail. Os avisos operacionais devem chegar a todos os administradores e mentores do laboratório que precisa agir ou ser informado, e não somente à pessoa que iniciou a operação.

Devem abranger solicitações e decisões de parceria, novas solicitações de material, aprovação ou recusa, contraproposta e sua resposta, cancelamento, expiração, saída, recebimento, divergência, complementação, proposta/decisão de encerramento ou correção, comentários e suspensão que afete operações. Mentorados não recebem avisos de negociações. O aviso não deve ampliar o acesso do destinatário ao conteúdo protegido.

**RF-026 — Suspender participação na rede**

O administrador da rede deve poder suspender um laboratório com justificativa registrada e aviso aos envolvidos, sem acessar o conteúdo de estoques ou negociações. A suspensão deve bloquear novas parcerias e solicitações, cancelar transferências que ainda não tiveram saída e liberar suas reservas.

Materiais que já saíram devem continuar com recebimento e resolução de divergências disponíveis aos participantes autorizados, preservando os registros. A suspensão não gera reversão automática de baixas ou entradas já ocorridas. A autorização de uma nova saída complementar durante a suspensão precisa do refinamento indicado em PA-001.

**RF-027 — Consultar acompanhamento e histórico**

Administradores locais e mentores devem consultar as solicitações enviadas e recebidas do próprio laboratório, seus estados, quantidades, prazos, ações pendentes, comentários e decisões. O acompanhamento deve distinguir ao menos espera de decisão, espera de aceite de contraproposta, reserva aguardando saída, saída aguardando recebimento, divergência, conclusão, recusa, cancelamento e expiração, sem impor nomes técnicos de implementação.

Histórico e operações em andamento permanecem acessíveis aos participantes autorizados após encerramento da parceria e, nos limites definidos, durante suspensão. Listagens vazias e buscas sem resultado devem explicar a ausência e apresentar apenas ações permitidas. O administrador da rede não recebe acesso a esse acompanhamento.

**Requisitos não funcionais**

**RNF-001 — Autorização e isolamento verificáveis**

Toda consulta e ação deve verificar sessão válida, perfil, vínculo de laboratório e alcance do registro. Ocultar uma opção na interface não é suficiente. Alterar um identificador ou tentar uma ação por outro caminho não pode revelar dados de terceiros nem executar uma operação proibida. Estoques internos, negociações e comentários não devem vazar pelo diretório, catálogo ou avisos.

**RNF-002 — Consistência entre compromissos e estoques**

Reservas, saídas, recebimentos, cancelamentos, expirações, complementações e correções devem manter saldos e compromissos coerentes. Nenhuma confirmação válida pode criar estoque negativo ou comprometer a mesma quantidade duas vezes. Uma operação recusada ou interrompida não pode aparecer como concluída com apenas parte dos seus efeitos.

**RNF-003 — Repetição segura de ações**

Repetir uma confirmação por duplo clique, recarregamento ou nova tentativa após falha de comunicação não deve duplicar solicitação confirmada, reserva, baixa, entrada, ajuste ou respectivo aviso do mesmo evento. O usuário deve conseguir verificar o resultado efetivo antes de tentar novamente.

**RNF-004 — Rastreabilidade e preservação histórica**

Decisões institucionais e eventos de parceria, catálogo, transferência e estoque devem permitir identificar autor, laboratório representado, momento, ação e justificativa quando exigida pelo fluxo. Alterações de quantidade devem preservar os valores originais e os ajustes. Encerrar parceria, suspender participação ou corrigir um lançamento não apaga o ocorrido.

**RNF-005 — Privacidade conforme o papel**

O diretório deve expor apenas identificação institucional. Catálogos de parceiros devem expor os materiais selecionados e sua disponibilidade compartilhada, sem revelar o saldo interno completo. O administrador da rede consulta os dados necessários à admissão e participação institucional; seu papel não lhe permite consultar estoques, negociações ou comentários.

**RNF-006 — Clareza, acessibilidade e erros recuperáveis**

As jornadas devem ser utilizáveis por teclado, com controles identificados, foco perceptível e estados compreensíveis sem depender apenas de cor. Quantidade, unidade, laboratório representado, prazo e efeito sobre estoque devem estar claros nas confirmações. Erros de disponibilidade, prazo, autorização ou comunicação não devem ser apresentados como sucesso; deve ser possível consultar o resultado atual sem refazer indevidamente a movimentação.

**RNF-007 — Evidência da entrega**

A entrega deve produzir evidências da homologação dos critérios aplicáveis e de uma cessão real entre dois laboratórios após a homologação. Deve ser possível comparar o histórico com os saldos e compromissos antes e depois, demonstrando a ausência de lançamentos duplicados. Evidências de teste não equivalem à aprovação do cliente nem à realização do piloto.

**Critérios de aceitação**

**CA-001 — Vínculo único e alcance local (RF-001, RF-005, RNF-001)**

- Dado um usuário de equipe vinculado ao laboratório A
- Quando consulta dados internos ou tenta ingressar simultaneamente no laboratório B
- Então seu acesso continua limitado ao vínculo autorizado e um segundo vínculo simultâneo não é concedido.

**CA-002 — Organização da base atual (RF-001, RF-002, RNF-004)**

- Dado o conjunto atual de contas, perfis, materiais, saldos e histórico
- Quando a organização por laboratório é habilitada
- Então esses dados ficam associados ao laboratório inicial sem perda de valores ou relacionamentos e sem publicação automática no catálogo.

**CA-003 — Solicitação de admissão ainda pendente (RF-003, RNF-001)**

- Dado um responsável que informou dados institucionais e solicitou inclusão
- Quando a validação ainda não foi aprovada
- Então o laboratório não participa do diretório de admitidos nem obtém acesso a catálogos ou transferências; dados obrigatórios ausentes impedem concluir a solicitação com mensagem clara.

**CA-004 — Decisão institucional justificada (RF-004, RNF-004, RNF-005)**

- Dado um laboratório aguardando validação e um administrador da rede
- Quando o administrador verifica dados e vínculo do responsável e aprova ou recusa com justificativa
- Então o resultado da verificação e a decisão ficam registrados, e somente a aprovação libera a participação, sem conceder ao administrador acesso a estoques ou negociações.

**CA-005 — Aprovação de ingresso pela equipe correta (RF-005, RF-006, RNF-001)**

- Dado um pedido de ingresso no laboratório A
- Quando um administrador de A aprova e define o perfil
- Então o vínculo e as permissões correspondentes são concedidos; a mesma ação por mentor, mentorado ou administrador de B é recusada.

**CA-006 — Permissões de administradores e mentores (RF-006, RF-010)**

- Dado um administrador local ou mentor de um laboratório admitido
- Quando gerencia o próprio catálogo ou executa uma transferência no lado e estado autorizados
- Então a ação é permitida sem conceder gestão de parcerias ao mentor nem ampliar automaticamente a edição do estoque interno fora do InterLab.

**CA-007 — Consulta limitada do mentorado (RF-006, RF-007, RF-010, RNF-001)**

- Dado um mentorado vinculado a laboratório admitido
- Quando consulta o diretório e o catálogo de um parceiro ou tenta acessar uma negociação
- Então as consultas permitidas funcionam, mas solicitação, negociação, comentários e avisos de negociação permanecem inacessíveis, inclusive por acesso direto ao registro.

**CA-008 — Diretório e busca sem resultados (RF-007, RNF-005, RNF-006)**

- Dado um participante autorizado, com ou sem laboratórios correspondentes à busca
- Quando pesquisa por nome, instituição ou localização
- Então recebe apenas identificação institucional dos laboratórios admitidos correspondentes, ou uma indicação clara de lista vazia, sem exposição de estoque, catálogo não autorizado ou negociações.

**CA-009 — Parceria depende do outro laboratório (RF-008, RNF-001)**

- Dado um administrador de A que solicita parceria a B
- Quando a solicitação permanece pendente, é recusada ou é aceita por administrador de B
- Então somente o aceite de B libera o acesso bilateral aos catálogos; mentor ou administrador de A não pode aceitar em nome de B.

**CA-010 — Encerramento preserva solicitações existentes (RF-009, RF-027, RNF-004)**

- Dado uma parceria com solicitações pendentes, transferências em andamento e histórico
- Quando um administrador de uma das partes encerra a parceria
- Então novos pedidos e consulta ao catálogo do antigo parceiro ficam bloqueados, mas as solicitações existentes continuam tratáveis conforme seus estados e seu histórico permanece acessível aos operadores autorizados.

**CA-011 — Catálogo selecionado e sem publicação implícita (RF-010, RNF-005)**

- Dado materiais químicos, vidrarias e outros no estoque de um laboratório
- Quando administrador ou mentor publica apenas alguns deles com suas cotas
- Então parceiros encontram somente os publicados e sua quantidade compartilhada disponível; um parceiro sem publicações apresenta catálogo vazio, sem expor os demais materiais ou o saldo interno.

**CA-012 — Cota consumida sem recomposição automática (RF-011)**

- Dado um laboratório com 2 litros em estoque e uma cota publicada de 500 mL
- Quando transfere 200 mL e posteriormente recebe mais estoque interno
- Então a cota remanescente é 300 mL e só aumenta por uma ação explícita autorizada, sempre limitada pela disponibilidade real.

**CA-013 — Reserva e liberação na disponibilidade do catálogo (RF-011, RF-016, RF-018)**

- Dado uma cota disponível de 500 mL
- Quando uma transferência reserva 200 mL e depois é cancelada antes da saída
- Então o disponível para novos pedidos passa a 300 mL durante a reserva e retorna a 500 mL após a liberação, sem baixa de estoque ou consumo definitivo da cota.

**CA-014 — Estoque interno menor que a cota e alteração da publicação (RF-010, RF-011, RNF-002)**

- Dado uma cota publicada, retiradas internas possíveis e reservas confirmadas
- Quando o saldo livre diminui ou um operador altera ou retira a publicação
- Então o catálogo não oferece mais que o saldo livre real, nenhuma reserva é consumida por retirada interna e os compromissos e o histórico não são apagados pela alteração da publicação.

**CA-015 — Bloqueio por validade vencida (RF-012)**

- Dado um material sujeito a validade que já venceu ou vence depois da aprovação
- Quando um operador tenta publicá-lo, aprová-lo ou registrar sua saída após o vencimento
- Então a ação correspondente é bloqueada; uma reserva anterior não autoriza a saída e pode ser liberada por cancelamento. Material sem exigência de validade não é bloqueado por ausência desse dado.

**CA-016 — Pedido de um material e quantidade válida (RF-013)**

- Dado um catálogo de parceiro aceito com material disponível
- Quando um administrador ou mentor solicita uma quantidade válida na unidade do material
- Então é criada uma solicitação de cessão definitiva com um único material, sem reserva ou baixa; quantidade não positiva, inválida ou superior ao disponível na solicitação é rejeitada com explicação.

**CA-017 — Pedido fora do alcance (RF-008, RF-013, RNF-001)**

- Dado um laboratório sem parceria aceita, uma publicação indisponível ou um usuário sem permissão
- Quando tenta solicitar um material por qualquer caminho
- Então a ação é recusada sem criar solicitação ou revelar dados internos que não lhe são acessíveis.

**CA-018 — Aprovação integral ou recusa (RF-014, RF-016)**

- Dado uma solicitação pendente com estoque e cota suficientes
- Quando o fornecedor aprova integralmente ou recusa
- Então a aprovação confirma a quantidade e cria sua reserva; a recusa não reserva nem movimenta estoque, e a decisão é identificável pelo solicitante.

**CA-019 — Aprovação sem saldo suficiente (RF-014, RF-016, RNF-002)**

- Dado uma solicitação cuja disponibilidade diminuiu desde sua criação
- Quando o fornecedor tenta aprovar quantidade que não pode mais comprometer
- Então a aprovação é impedida com informação de indisponibilidade, sem reserva parcial implícita, baixa ou compromisso inválido.

**CA-020 — Contraproposta depende de aceite (RF-015, RF-016)**

- Dado uma solicitação de 500 mL
- Quando o fornecedor propõe 300 mL e o solicitante aceita enquanto há prazo e disponibilidade
- Então os 300 mL só ficam reservados no aceite, tornam-se a quantidade acordada e a transferência pode seguir; propor sem receber aceite não bloqueia o material.

**CA-021 — Contraproposta inviável ou não aceita (RF-015, RF-017)**

- Dado uma contraproposta pendente
- Quando o solicitante tenta aceitar após perder disponibilidade ou após o prazo, ou decide não aceitar
- Então não surge uma reserva inválida; o motivo da impossibilidade é informado, e os envolvidos podem renegociar pelo fluxo permitido ou cancelar antes da saída, sem movimentação de estoque.

**CA-022 — Concorrência entre compromissos e retiradas (RF-011, RF-016, RNF-002)**

- Dado 300 mL livres e ações concorrentes que, juntas, pretendem comprometer ou retirar mais que isso
- Quando aprovações, aceites e retiradas são confirmados
- Então somente operações compatíveis com o saldo livre têm sucesso, não há quantidade comprometida duas vezes e a parte reservada permanece indisponível para outros usos.

**CA-023 — Prazo obrigatório e visível (RF-017, RNF-006)**

- Dado uma aprovação ou contraproposta em preparação
- Quando o fornecedor confirma a decisão
- Então deve existir data limite válida e visível aos dois laboratórios; ausência de prazo não produz compromisso aprovado sem vencimento.

**CA-024 — Expiração antes da saída (RF-017, RF-025)**

- Dado uma transferência aprovada com reserva ou uma contraproposta sem aceite
- Quando o prazo vence antes da saída
- Então a transferência expira, eventual reserva é liberada, nenhum saldo físico é movimentado e os dois laboratórios recebem aviso.

**CA-025 — Cancelamento por qualquer lado e limite pós-saída (RF-018)**

- Dado uma solicitação pendente, uma reserva confirmada ou uma saída já registrada
- Quando um operador de qualquer um dos lados tenta cancelar
- Então o cancelamento é permitido antes da saída, libera eventual reserva e avisa a outra parte; após a saída é impedido e não reverte os estoques como se nada tivesse ocorrido.

**CA-026 — Saída principal integral e autorizada (RF-019, RNF-002)**

- Dado uma reserva válida de 500 mL, dentro do prazo e da validade
- Quando um operador da origem registra a saída principal
- Então são descontados 500 mL do estoque e da cota correspondente, a reserva é consumida e o destinatário é avisado; saída principal parcial ou confirmação pelo lado destinatário não é permitida.

**CA-027 — Sem baixa duplicada ou expiração retroativa (RF-017, RF-019, RNF-003)**

- Dado uma saída principal registrada
- Quando sua confirmação é repetida ou a data limite posteriormente vence
- Então nenhuma segunda baixa ocorre e a saída não é revertida ou convertida em expiração, permanecendo aguardando recebimento ou resolução aplicável.

**CA-028 — Recebimento integral em registro compatível (RF-020, RNF-002, RNF-003)**

- Dado material enviado e um registro compatível no destino
- Quando o destinatário confirma a quantidade integral aceita e escolhe esse registro
- Então a quantidade é adicionada uma única vez, sua procedência fica preservada e a origem recebe aviso; nova tentativa da mesma confirmação não duplica a entrada.

**CA-029 — Novo registro e incompatibilidade (RF-020)**

- Dado material recebido sem registro compatível no destino
- Quando o operador cria um registro para recebê-lo ou tenta somá-lo a um registro de lote, validade, especificação ou unidade incompatível
- Então a criação preserva os dados e a procedência, enquanto a soma incompatível é impedida sem crédito indevido de estoque.

**CA-030 — Recebimento parcial com falta (RF-020, RF-021)**

- Dado uma saída de 500 mL e recebimento aceito de 400 mL
- Quando o destinatário confirma o recebimento
- Então entram somente 400 mL no destino e os 100 mL restantes ficam como divergência pendente visível aos dois lados, sem encerramento automático.

**CA-031 — Avaria, especificação incorreta e recusa total (RF-020, RF-021)**

- Dado material recebido parcialmente avariado ou diferente do acordado
- Quando o destinatário informa o problema e a quantidade que aceita, inclusive zero
- Então somente a quantidade aceita entra no estoque e o restante fica em divergência com justificativa, sem entrada de material não aceito.

**CA-032 — Complementação rastreada (RF-022, RNF-002, RNF-004)**

- Dado uma divergência que as partes resolvem por complementação
- Quando são registrados o envio complementar e seu recebimento aceito
- Então esses movimentos ficam ligados à transferência, a nova saída desconta sua quantidade da origem e o aceite adiciona sua quantidade ao destino uma única vez, reduzindo a pendência correspondente sem reutilizar a baixa principal.

**CA-033 — Encerramento sem reposição exige os dois lados (RF-022)**

- Dado uma divergência que uma parte propõe encerrar sem reposição
- Quando registra justificativa e aguarda ou recebe concordância do outro laboratório
- Então a divergência só é encerrada após a concordância do outro lado, preservando a diferença e os responsáveis no histórico, sem crédito fictício; duas ações do mesmo laboratório não substituem esse acordo.

**CA-034 — Correção acordada e preservação do original (RF-023, RNF-004)**

- Dado uma quantidade de saída ou recebimento lançada por engano
- Quando um laboratório propõe ajuste justificado e o outro concorda, havendo disponibilidade para os efeitos necessários
- Então os estoques recebem somente o ajuste correspondente e o registro original permanece consultável com proposta, concordância e responsáveis.

**CA-035 — Correção não autorizada ou inviável (RF-023, RNF-001, RNF-002)**

- Dado uma proposta de correção sem concordância do outro laboratório ou que exige retirar saldo indisponível ou reservado
- Quando se tenta aplicá-la
- Então o ajuste não é aplicado, o motivo é informado e os estoques e registros originais não são sobrescritos.

**CA-036 — Comentários restritos à solicitação (RF-024, RF-006)**

- Dado uma solicitação entre A e B
- Quando um administrador ou mentor de A ou B comenta, ou alguém fora desse alcance tenta ler ou escrever
- Então o comentário permitido fica no histórico e pode ser consultado pelo outro lado; os demais acessos são recusados, e texto de comentário não equivale a aceite ou movimentação de estoque.

**CA-037 — Avisos institucionais somente no sistema (RF-025, RNF-001, RNF-003)**

- Dado um evento que exige ação ou ciência do laboratório A
- Quando o evento é confirmado
- Então o aviso correspondente fica disponível dentro do LabOn para todos os administradores e mentores de A, sem e-mail, sem aviso de negociação a mentorados e sem duplicação causada por repetição da mesma confirmação.

**CA-038 — Suspensão antes da saída (RF-026, RF-025, RNF-005)**

- Dado um laboratório com solicitações sem saída, inclusive reservas confirmadas
- Quando o administrador da rede o suspende com justificativa
- Então novas parcerias e pedidos são bloqueados, solicitações sem saída são canceladas e suas reservas liberadas, com aviso aos envolvidos, sem revelar o conteúdo das negociações ao administrador da rede.

**CA-039 — Suspensão com material já enviado (RF-026, RF-027)**

- Dado uma transferência cuja saída ocorreu antes da suspensão de um dos laboratórios
- Quando os operadores consultam o registro, confirmam recebimento ou resolvem a divergência por encerramento acordado
- Então essas ações continuam disponíveis conforme suas permissões, e os movimentos já realizados não são revertidos pela suspensão.

**CA-040 — Acompanhamento, histórico e listas vazias (RF-027, RNF-006)**

- Dado um administrador local ou mentor com ou sem transferências correspondentes à consulta
- Quando consulta o acompanhamento ou histórico
- Então distingue estado, quantidades, prazos e ações pendentes dos registros do próprio laboratório, ou recebe indicação clara de lista vazia, sem acesso a negociações de terceiros ou ações incompatíveis com o estado.

**CA-041 — Tentativa de ampliação de alcance (RF-001, RF-006, RNF-001, RNF-005)**

- Dado um usuário sem alcance sobre determinado estoque ou negociação, inclusive um administrador da rede
- Quando tenta acessar seu identificador diretamente, alterar parâmetros ou executar uma ação fora das opções permitidas
- Então não obtém conteúdo protegido nem efeitos de estoque ou compromisso, e o acesso ao diretório ou a um aviso não contorna essa restrição.

**CA-042 — Falha ou repetição sem efeitos parciais (RNF-002, RNF-003, RNF-006)**

- Dado uma reserva, saída, entrada ou correção em confirmação
- Quando há interrupção da comunicação ou repetição da ação
- Então o usuário consegue verificar o resultado efetivo, sem operação apresentada como concluída parcialmente, saldos negativos ou duplicação de efeitos.

**CA-043 — Evidência de autoria e valores (RNF-004)**

- Dado uma decisão institucional ou evento de parceria, catálogo ou transferência
- Quando uma pessoa autorizada consulta o registro correspondente
- Então identifica autor, laboratório, momento, ação e justificativa exigida, além dos valores originais e ajustes quando houver, sem ganhar acesso a registros fora de seu papel.

**CA-044 — Jornada compreensível e acessível (RNF-006)**

- Dado um participante autorizado que usa teclado e não depende de distinção por cor
- Quando percorre busca, solicitação, decisão, saída e recebimento
- Então consegue identificar controles e foco, compreender estado, quantidade, unidade, prazo e efeito da confirmação, e distinguir sucesso, erro e ausência de resultados.

**CA-045 — Homologação e piloto da primeira versão (RNF-007)**

- Dado os cenários homologados, dois laboratórios parceiros e uma cessão real autorizada por eles
- Quando as equipes concluem a jornada no piloto e comparam histórico e estoques
- Então ficam registradas evidências do acordo, reserva, saída e entrada aceita, com saldos correspondentes e sem lançamentos manuais duplicados; aprovação do cliente e execução do piloto são registradas separadamente.

**Estratégia de validação**

**Validação do produto com o cliente**

O documento registra decisões confirmadas pelo usuário, mas ainda será submetido ao cliente. Essa revisão deve confirmar os papéis, as políticas institucionais, a adequação da cessão definitiva e os refinamentos pendentes. Não tratar a confirmação da descoberta como homologação, autorização de produção ou resultado de piloto.

**Comportamentos que exigem testes automatizados**

- Isolamento por laboratório e matriz de perfis, inclusive acesso direto a dados e decisões que dependem do outro lado.
- Admissão, ingresso e efeitos de parceria aceita, encerrada e de suspensão.
- Elegibilidade por validade; cotas explícitas, saldo real e reservas; concorrência com outras transferências e retiradas internas.
- Solicitação, aprovação, recusa, contraproposta, aceite, cancelamento e expiração, incluindo ações incompatíveis com o estado.
- Baixa principal, entrada em registro compatível ou novo, divergências, complementações e correções, com conferência de saldos e procedência.
- Repetições e falhas que poderiam duplicar ou aplicar parcialmente um compromisso ou movimentação.
- Público e conteúdo dos avisos; limites dos comentários e do histórico; estados vazios e mensagens de erro.
- Preservação e delimitação dos dados atuais no laboratório inicial.

Os testes devem demonstrar os comportamentos de produto e seus limites. A especificação técnica definirá sua distribuição, preparação de dados e comandos, sem antecipação neste PRD.

**Homologação controlada**

Exercitar a jornada com administradores locais, mentores, mentorados e administrador da rede. Conferir os critérios de aceitação com dados de teste, incluindo duas tentativas sobre o mesmo saldo, vencimento antes da saída, recebimento parcial ou recusado, ajuste sem saldo, encerramento de parceria e suspensão. Verificar uso por teclado e clareza das confirmações com as equipes.

**Piloto real**

Após homologação, dois laboratórios parceiros devem concluir uma cessão real. Registrar material, quantidades, unidade, responsáveis, acordo, reserva, saída, quantidade aceita e saldos anteriores e posteriores. Confirmar que o registro da transferência bastou para atualizar ambos os estoques e que a equipe de origem soube do recebimento pelo LabOn. Exceções são simuladas na homologação, sem necessidade de provocar perdas ou problemas na operação real.

O piloto está planejado; não foi executado nesta etapa de documentação. O responsável e os laboratórios do piloto serão definidos na validação com o cliente.

**Dependências e riscos**

| Item | Implicação e tratamento necessário |
| --- | --- |
| Ausência atual de organização por laboratório | É necessário delimitar as operações existentes, além de introduzir telas InterLab. O laboratório inicial deve preservar a continuidade de uso. |
| Alcance administrativo atualmente amplo | As autorizações de estoque, equipe, histórico e demais consultas existentes precisam respeitar o laboratório. Adicionar um diretório sem essa delimitação não atende ao PRD. |
| Permissões atuais de empréstimo distintas do novo fluxo | Não reutilizar regras de aprovação ou devolução como decisão implícita do InterLab. A cessão é definitiva, e mentores também aprovam e movimentam transferências. |
| Quantidades e características heterogêneas | A base atual permite diferentes unidades e saldos, enquanto contratos atuais de empréstimo usam quantidades inteiras. As regras técnicas futuras devem atender ao produto sem conversão ou mistura incompatível implícita. |
| Reserva coexistindo com retiradas internas | As operações que consomem o mesmo estoque precisam respeitar compromissos confirmados, inclusive fora das telas InterLab. |
| Responsáveis e equipes reais | A verificação institucional e o ingresso precisam de responsáveis disponíveis para decidir; não são verificações automáticas presumidas. |
| Avisos exclusivamente internos | A resposta depende de as equipes acessarem o LabOn. E-mail não será adicionado como compensação sem nova decisão de produto. |
| Divergências e correções | Encerrar sem reposição não equivale a receber material; corrigir exige acordo e saldo. Não criar ajustes silenciosos para forçar conclusão. |
| Validação com o cliente ainda pendente | O escopo pode ser revisado antes de especificação técnica e execução. Decisões novas devem ser registradas, preservando rastreabilidade. |
| Políticas institucionais de cessão | A adequação da operação e eventuais restrições específicas dos participantes precisam ser confirmadas com o cliente; este PRD não presume autorização institucional de toda cessão de químico ou outro material. |

**Suposições**

- **Suposição S-001:** os laboratórios participantes possuem autorização institucional para realizar as cessões que aprovarem. Isso ainda deve ser validado com o cliente; a admissão na rede não substitui essa autorização.
- **Suposição S-002:** a base existente pode ser atribuída a um laboratório inicial sem redistribuição entre instituições. Essa direção foi confirmada pelo usuário; a conferência dos dados reais ainda deve anteceder a transição.
- **Suposição S-003:** as equipes terão acesso ao LabOn para acompanhar os avisos internos. Não há meta confirmada de tempo de resposta, disponibilidade contínua dos usuários ou latência dos avisos.

As suposições não concedem permissões adicionais, não indicam aprovação do cliente e não resolvem as perguntas abaixo por conveniência técnica.

**Perguntas abertas**

O usuário autorizou a redação com o escopo confirmado e informou que ainda o validará com o cliente. As questões abaixo ficam explícitas para essa revisão; não foram respondidas no grilling e não devem ser convertidas em políticas presumidas.

| ID | Pergunta | Momento e impacto |
| --- | --- | --- |
| PA-001 | Uma suspensão permite uma nova saída de complementação para resolver transferência que já havia saído, ou permite apenas recebimento, ajustes autorizados e encerramento sem novo envio? | Resolver antes de especificar a combinação entre suspensão e complementação. Recebimento e preservação dos registros já estão confirmados. |
| PA-002 | Caso um material recusado seja fisicamente devolvido, o primeiro escopo precisa registrar uma movimentação de retorno à origem, ou esse acerto permanecerá fora do fluxo InterLab? | Resolver antes de especificar retorno de material recusado. A cessão não tem devolução obrigatória e o PRD não introduz automaticamente um fluxo de retorno. |
| PA-003 | Como a aprovação de ingresso no laboratório se articula com a aprovação atual de mentorados por mentores e seus vínculos de responsabilidade? | Resolver antes de especificar a jornada de cadastro e a transição dos vínculos existentes. O ingresso institucional depende de administrador local, conforme decisão confirmada. |
| PA-004 | Como será designado o administrador inicial da rede, e uma conta poderá acumular esse papel e um vínculo local? | Resolver antes de especificar provisionamento e combinação de papéis. O papel da rede isoladamente não autoriza acesso a estoques ou negociações. |
| PA-005 | Quem representará o cliente na aprovação e quais laboratórios e responsáveis participarão do piloto? Há restrições institucionais adicionais aos materiais cedidos? | Resolver na validação com o cliente e antes do piloto real. Não escolher participantes nem presumir autorizações nesta etapa. |
| PA-006 | Quais volumes esperados, metas de desempenho e políticas de retenção devem ser atendidos? | Refinamento com o cliente antes de fixar metas técnicas. Não há números confirmados; preservar histórico após encerramento de parceria e suspensão já é requisito. |

Não há pergunta bloqueando a entrega deste **rascunho de PRD**. As perguntas de alcance funcional devem ser resolvidas antes da especificação dos respectivos fluxos; o documento não é apresentado como pronto para implementação.

**Decisões da validação de descoberta**

O usuário confirmou a consolidação na rodada 40 e, em seguida, autorizou criar o PRD, informando que ainda validará o conteúdo com o cliente. A tabela registra recomendações e respostas, inclusive as recomendações não adotadas.

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Q1 — Problema e jornada | Começar pela descoberta e oferta de recursos. | A + B: encontrar, solicitar, aprovar, registrar saída e confirmar recebimento. | O escopo inclui transação e efeitos de estoque, sem transporte. |
| Q2 — Participantes | Instituições diferentes com parceria aceita. | Aceita. | Rede interinstitucional com acesso condicionado à parceria. |
| Q3 — Visibilidade dos materiais | Catálogo selecionado de materiais compartilháveis. | Aceita. | Estoque interno completo não é exposto. |
| Q4 — Quantidade visível | Somente a disponibilizada para compartilhar. | Aceita. | Reserva interna do laboratório não é revelada como oferta. |
| Q5 — Natureza da transferência | Cessão definitiva na primeira versão. | Aceita. | Sem obrigação de devolução ou reposição. |
| Q6 — Efeito nos estoques | Baixa na saída e entrada no recebimento. | Aceita. | Movimentações integradas ao fluxo. |
| Q7 — Momento da reserva | Na aprovação. | Aceita. | Pedido pendente não bloqueia; compromisso confirmado bloqueia outros usos. |
| Q8 — Quantidade menor | Contraproposta sujeita a aceite. | Aceita. | Não há aprovação parcial imposta ao solicitante. |
| Q9 — Reserva da contraproposta | Somente no aceite, com nova verificação. | Aceita. | Proposta sem resposta não reserva estoque. |
| Q10 — Cancelamento antes da saída | Qualquer um dos dois lados. | Aceita. | Libera reserva e comunica a outra parte. |
| Q11 — Recebimento com falta | Entrada da quantidade recebida e divergência pendente. | Aceita. | Diferença não desaparece no encerramento. |
| Q12 — Resolução de divergência | Complementação ou encerramento justificado com acordo. | Aceita. | Registros próprios para complementos e concordância bilateral. |
| Q13 — Itens por solicitação | Um material por solicitação. | Aceita. | Acompanhamento independente de cada material. |
| Q14 — Descoberta de parceiros | Diretório institucional dentro do LabOn. | Aceita. | Parceria pode ser solicitada a laboratório encontrado no sistema. |
| Q15 — Admissão de laboratório | Solicitação com aprovação da rede. | Aceita. | Participação não é liberada automaticamente pelo cadastro. |
| Q16 — Operadores de transferência | Administradores operam tudo; mentores apenas solicitam. | Rejeitada: administradores e mentores operam todas as ações de transferência. | Mentor também aprova, contrapropõe, registra saída e recebe. |
| Q17 — Vínculos da conta | Vários laboratórios com permissões por vínculo. | Rejeitada: um laboratório por conta. | Sem alternância entre múltiplos laboratórios na mesma conta de equipe. |
| Q18 — Gestão de parceria | Somente administradores locais. | Aceita. | Mentor não estabelece nem encerra parceria. |
| Q19 — Gestão do catálogo | Somente administradores locais. | Rejeitada: administradores e mentores. | Mentor pode publicar, retirar e definir cotas. |
| Q20 — Categorias | Todas as categorias atuais. | Aceita. | Químicos, vidrarias e outros materiais. |
| Q21 — Entrada no destino | Registro compatível existente ou novo. | Aceita. | Sem soma de lotes, validades, especificações ou unidades incompatíveis. |
| Q22 — Semântica da cota | Cota que se esgota e exige aumento explícito. | Aceita. | Reposição interna não renova automaticamente a oferta. |
| Q23 — Duração da reserva | Data limite definida pelo fornecedor. | Aceita. | Vencimento antes da saída expira e libera a reserva. |
| Q24 — Fim da parceria com pendências | Bloquear novas operações, preservar existentes. | Aceita. | Solicitações em andamento podem ser concluídas ou canceladas conforme estado. |
| Q25 — Ingresso na equipe | Pedido aprovado pelo administrador local com definição de perfil. | Aceita. | Escolha do laboratório não concede acesso automático. |
| Q26 — Acesso do mentorado | Diretório e catálogo, sem negociações. | Aceita. | Não solicita nem consulta comentários ou histórico de transferências. |
| Q27 — Alcance do administrador da rede | Gestão institucional, sem estoques ou negociações. | Aceita. | Papel central não equivale a administrador de todos os laboratórios. |
| Q28 — Canal dos avisos | Dentro do LabOn e por e-mail para eventos relevantes. | Rejeitada: somente dentro do LabOn. | Sem envio de e-mail pela funcionalidade. |
| Q29 — Destinatários dos avisos | Todos os administradores e mentores do laboratório envolvido. | Aceita. | Comunicação institucional, sem dependência do autor original. |
| Q30 — Materiais vencidos | Bloquear publicação, aprovação e saída. | Aceita. | Validade reavaliada na saída, sem autorização de exceção. |
| Q31 — Sistemas participantes | Laboratórios com estoque gerenciado no LabOn. | Aceita. | Sem integração inicial com outros softwares de estoque. |
| Q32 — Dados atuais | Vincular a um laboratório inicial. | Aceita. | Preservação de contas, perfis, estoque e histórico. |
| Q33 — Comprovação institucional | Validação manual de dados e vínculo por contato institucional verificável. | Aceita. | Decisão justificada de admissão pela rede. |
| Q34 — Comunicação contextual | Comentários dentro da solicitação. | Aceita. | Sem chat geral; comentários não substituem decisões. |
| Q35 — Suspensão | Bloquear novas operações, cancelar sem saída e preservar tratamento do enviado. | Aceita. | Liberação de reservas e preservação de recebimentos e divergências. |
| Q36 — Avaria ou material diferente | Quantidade aceita, inclusive zero, e divergência do restante. | Aceita. | Material não aceito não entra no estoque disponível. |
| Q37 — Correção de quantidade | Ajuste justificado, com concordância do outro laboratório e histórico preservado. | Aceita. | Sem sobrescrita ou movimentação silenciosa. |
| Q38 — Saídas parciais planejadas | Uma saída principal integral. | Aceita. | Complementações permanecem restritas a divergências. |
| Q39 — Evidência da entrega | Homologação controlada e piloto real com dois laboratórios. | Aceita. | Validar uso real e coerência dos estoques sem duplicar lançamentos. |
| Q40 — Entendimento compartilhado | Confirmar a consolidação antes da redação. | Confirmada; redação autorizada, com validação do cliente ainda pendente. | Descoberta confirmada pelo usuário; PRD permanece rascunho para revisão do cliente. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/integracao-laboratorios/prd.md).
---

<a id="prd-integridade-de-produtos-e-lotes"></a>

## PRD de integridade de produtos, lotes e histórico de saída

- **Status** — rascunho
- **Responsável** — a definir
- **Atualizado em** — 2026-11-15
- **Validação de descoberta** — dispensada pelo usuário

**Contexto e problema**

A administração precisa editar produtos, retirá-los de operação quando necessário, consultar o histórico de saída e localizar os lotes relacionados. Alterações parciais podem comprometer campos omitidos e registros vinculados. O histórico de saída precisa refletir as movimentações efetivas e expor apenas os dados necessários para o perfil e o vínculo de quem consulta. O cadastro de lotes precisa validar as entradas e garantir a rastreabilidade no inventário. A continuidade da administração também exige que desativações e exclusões de contas preservem pelo menos um administrador habilitado.

| Issue de origem | Requisitos | Critérios |
| --- | --- | --- |
| [#474 — Informações e vínculos ao editar ou desativar](https://github.com/ifpebj-ti/lab-solos/issues/474) | RF-001 a RF-003, RNF-001 | CA-001 a CA-005 |
| [#476 — Privacidade e integridade do histórico de saída](https://github.com/ifpebj-ti/lab-solos/issues/476) | RF-002, RF-004, RF-005, RNF-002 | CA-004, CA-006 a CA-009 |
| [#486 — Validação e rastreabilidade dos lotes](https://github.com/ifpebj-ti/lab-solos/issues/486) | RF-006, RF-007, RNF-001 | CA-010 a CA-012 |

**Objetivo e métricas de sucesso**

- Em cada edição parcial admitida, os campos omitidos mantêm seus valores. Nas operações sobre registros vinculados, o resultado preserva os vínculos e o histórico exigidos.
- O número de administradores habilitados permanece igual ou superior a um após as operações de desativação ou exclusão.
- As consultas autorizadas exibem apenas as movimentações efetivas no escopo solicitado e incluem zero endereços de e-mail na resposta.
- Um lote cadastrado com dados válidos é recuperável com seu vínculo no inventário. A revisão dos lotes existentes registra os vínculos confirmados e as lacunas com evidências.

**Usuários e jornadas**

- **Administrador** — edita dados específicos de um produto, desativa ou exclui registros elegíveis, cadastra lotes e consulta sua relação com os produtos. Em administração de contas, atua conforme as regras de continuidade e autorização.
- **Pessoa autorizada pelo vínculo** — consulta apenas as movimentações de saída que pode acessar, com os dados necessários à conferência.
- **Equipe de operação** — confere lotes antigos e encaminha lacunas comprovadas à conciliação operacional.

**Escopo**

**Incluído**

- Edição parcial de produtos, operações explícitas admitidas por campo, exclusão e desativação com preservação de vínculos históricos.
- Continuidade de pelo menos um administrador habilitado nas operações de desativação ou exclusão de contas.
- Autorização por vínculo, dados pessoais mínimos e preservação do histórico de saída.
- Validação de números, datas, opções enumeradas e vínculos de lotes, além da conferência da rastreabilidade dos lotes existentes.

**Fora de escopo**

- Mudança dos formulários de cadastro de químicos e vidrarias, definida em [Cadastro de produtos](../cadastro-de-produtos/prd.md).
- Saneamento dos dados históricos sem evidência e autorização operacional. A aplicação de correções em registros existentes pertence à [Conciliação operacional](../conciliacao-operacional/prd.md).
- Redefinição geral dos perfis administrativos e da política de contas.

**Requisitos funcionais**

**RF-001 — Restringir a edição aos dados explicitamente informados**

O sistema deve alterar somente os campos que o ator tem permissão para editar e que foram explicitamente incluídos na operação. Campos omitidos mantêm seus valores. A remoção de um valor deve ser explícita e permitida para o campo. Se a solicitação contiver uma alteração inválida, o sistema deve indicar a condição de validação e preservar o registro.

**RF-002 — Preservar vínculos ao excluir ou desativar**

O sistema deve avaliar os vínculos existentes antes de excluir ou desativar um registro. Se a operação comprometer dados referenciados ou histórico, deve ser recusada com resposta de domínio coerente. Uma desativação admitida retira o produto da operação e preserva suas movimentações registradas, acessíveis conforme a política de histórico.

**RF-003 — Preservar pelo menos um administrador habilitado**

Antes de desativar ou excluir uma conta administrativa, o sistema deve verificar se outro administrador continuará habilitado. A operação sobre a última conta habilitada deve ser recusada com indicação da regra de continuidade. As demais operações seguem as permissões e condições de [Segurança de contas e sessões](../seguranca-de-contas-e-sessoes/prd.md).

**RF-004 — Consultar apenas o histórico de saída autorizado**

A consulta deve verificar o perfil e o vínculo do ator para delimitar as movimentações acessíveis. Deve retornar somente os registros e campos necessários à conferência por esse ator, com endereços de e-mail omitidos da resposta. Informações de resumo devem respeitar o mesmo escopo das linhas apresentadas.

**RF-005 — Refletir as saídas efetivamente registradas**

O histórico deve apresentar as saídas efetivas, incluindo as que posteriormente tiveram devolução, e preservar informações necessárias para conferência, como produto, quantidade e lote quando registrado. Solicitações pendentes ou rejeitadas sem saída ficam fora do histórico e dos totais de saída. A desativação do produto preserva as saídas que já foram registradas.

**RF-006 — Validar e vincular lotes ao inventário**

O sistema deve validar os dados numéricos, as datas, as opções enumeradas e o vínculo entre lote e produto conforme as regras documentadas. Um lote aceito deve ser recuperável na consulta com os vínculos esperados. Uma entrada inválida deve informar o campo ou vínculo impeditivo e preservar os registros do inventário.

**RF-007 — Conferir a rastreabilidade dos lotes existentes**

A operação deve revisar os lotes existentes no recorte acordado e registrar quais vínculos com produtos puderam ser comprovados, quais estão ausentes ou inconsistentes e a evidência usada para cada conclusão. Lacunas devem ficar identificadas para conciliação.

**Requisitos não funcionais**

**RNF-001 — Manter a integridade após sucesso ou recusa**

Após editar, excluir, desativar ou cadastrar, uma nova consulta deve confirmar os dados esperados e os vínculos preservados. Uma recusa deve preservar a versão anterior e impedir registros ou vínculos incompletos.

**RNF-002 — Minimizar os dados pessoais enviados pelo histórico**

A resposta de histórico deve omitir e-mails e informações pessoais além do conjunto de campos aprovado para o perfil e o vínculo, inclusive nos dados aninhados e nos resumos. A interface deve respeitar o mesmo recorte.

**Critérios de aceitação**

**CA-001 — Edição parcial com campos omitidos (RF-001, RNF-001)**

- Dado um produto com dados e vínculos existentes e um ator autorizado a editar um de seus campos
- Quando o ator enviar uma alteração válida contendo apenas esse campo
- Então a consulta apresenta o novo valor, mantém os campos omitidos e conserva os vínculos existentes

**CA-002 — Remoção explícita e alteração inválida (RF-001, RNF-001)**

- Dado um produto com um campo cujo valor pode ser removido e outro cuja alteração é vedada ao ator
- Quando o ator solicitar separadamente a remoção explícita permitida e a alteração vedada
- Então a primeira limpa somente o campo indicado, e a segunda é recusada com indicação da condição impeditiva e preserva o registro

**CA-003 — Exclusão impedida por dependência (RF-002, RNF-001)**

- Dado um produto com registro histórico ou vínculo referencial que seria comprometido pela exclusão
- Quando um administrador autorizado solicitar excluir o produto
- Então o sistema informa a dependência impeditiva e preserva o produto e os dados relacionados

**CA-004 — Desativação com histórico preservado (RF-002, RF-005, RNF-001)**

- Dado um produto elegível para desativação com movimentações efetivas registradas
- Quando um administrador autorizado desativar o produto
- Então o produto deixa de estar ativo e as movimentações e vínculos históricos continuam disponíveis para consulta autorizada

**CA-005 — Continuidade administrativa (RF-003, RNF-001)**

- Dado que apenas uma conta administrativa permanece habilitada
- Quando uma ação autorizada em outros aspectos tentar desativar ou excluir essa conta
- Então o sistema recusa cada ação pela regra de continuidade e mantém a conta habilitada

**CA-006 — Histórico restrito ao vínculo (RF-004, RNF-002)**

- Dado um ator autorizado a consultar parte das movimentações de um produto
- Quando ele consultar o histórico de saída
- Então as linhas, totais e campos correspondem apenas ao escopo autorizado e a resposta omite endereços de e-mail

**CA-007 — Histórico sem vínculo autorizado (RF-004, RNF-002)**

- Dado um ator que não tem permissão para consultar as movimentações do recurso
- Quando ele solicitar o histórico de saída
- Então a consulta é recusada sem expor movimentações, totais ou dados pessoais desse recurso

**CA-008 — Histórico de saídas efetivas (RF-005)**

- Dado um produto com saídas efetivas, uma delas seguida de devolução, e com solicitações pendentes e rejeitadas sem saída
- Quando uma pessoa com acesso a essas movimentações consultar o histórico
- Então o histórico inclui as saídas efetivas, preserva os dados de conferência disponíveis e exclui dos resultados e totais as solicitações sem saída

**CA-009 — Produto sem saídas no escopo (RF-004, RF-005)**

- Dado um ator autorizado a consultar o produto, sem saídas efetivas dentro do seu escopo
- Quando ele abrir o histórico
- Então a consulta retorna estado vazio e totais zerados para o escopo permitido

**CA-010 — Cadastro e recuperação de lote válido (RF-006, RNF-001)**

- Dado um cadastro de lote preenchido com dados válidos e referência válida ao produto esperado
- Quando a administração salvar o lote e consultar o registro e seu vínculo com o inventário
- Então os dados do lote e a associação ao produto são recuperados de forma coerente

**CA-011 — Recusa de lote com dados inválidos (RF-006, RNF-001)**

- Dado um conjunto de casos com valores numéricos fora do limite, datas inválidas, opções enumeradas não admitidas ou vínculo inválido
- Quando cada cadastro for avaliado
- Então o sistema identifica o campo ou vínculo impeditivo e nenhum lote inválido ou associação incompleta é gravado

**CA-012 — Conferência dos lotes existentes (RF-007)**

- Dado um recorte de lotes históricos acordado com a operação
- Quando a revisão das relações com os produtos for concluída
- Então o registro da revisão discrimina os vínculos comprovados e as lacunas a conciliar, com referências às evidências correspondentes

**Estratégia de validação**

Automatizar testes de integração com produtos, contas e lotes sintéticos para edição parcial, exclusão com dependências, desativação, continuidade administrativa e cadastro e consulta de lotes. Cobrir a matriz de perfis e vínculos no histórico, avaliando a resposta entregue, os totais, o estado vazio e as saídas após desativação. Registrar a inspeção dos vínculos históricos no recorte acordado e as evidências de cada lacuna, com acesso conforme a política de dados.

**Dependências e riscos**

- [Segurança de contas e sessões](../seguranca-de-contas-e-sessoes/prd.md) define a política de perfis e habilitação usada para preservar a continuidade administrativa. O [PRD existente de proteção de acesso](../protecao-acesso-autenticacao/prd.md) contextualiza a autorização por recurso.
- [Decisões e devoluções de empréstimos](../decisoes-e-devolucoes-de-emprestimos/prd.md) define as invariantes de estoque e a aprovação atômica. O histórico depende da distinção entre solicitação e saída efetiva.
- [Conciliação operacional](../conciliacao-operacional/prd.md) recebe as lacunas de vínculos históricos para revisão com a operação. Valores ausentes exigem evidência antes de qualquer vínculo corretivo.
- Referências do comportamento atual em [manual da administração](../../../../docs/manual/administrador.md#j07--cadastrar-materiais), [operações de produtos](../../../../backend/LabSolos-Server-DotNet8/Controllers/ProdutosController.cs), [histórico de saída de produtos](../../../../backend/LabSolos-Server-DotNet8/Services/ProdutoService.cs) e [operações de lotes](../../../../backend/LabSolos-Server-DotNet8/Controllers/LotesController.cs).

**Suposições**

- **Suposição** — a conferência inicial de lotes usa registros e documentos que a operação pode relacionar a cada produto. Quando a evidência é insuficiente, o vínculo permanece pendente de conciliação.

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#empréstimos-e-integridade). A conferência de lotes anteriores depende do recorte, das fontes disponíveis e do responsável operacional.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Grilling | Aplicar a descoberta prevista na skill `create-prd` | Dispensado pelo usuário para as issues abertas | O PRD registra as condições trazidas pelas issues e as decisões de domínio que ainda exigem fechamento. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/integridade-de-produtos-e-lotes/prd.md).
---

<a id="prd-listagem-e-alertas-de-produtos"></a>

## PRD de listagem e alertas de produtos

- **Status** — rascunho
- **Responsável** — a definir
- **Atualizado em** — 2026-11-15
- **Validação de descoberta** — dispensada pelo usuário

**Contexto e problema**

A administração usa **Produtos > Meus Produtos** para acompanhar o estoque e **Produtos > Alertas** para localizar itens que precisam de atenção. A primeira lista não evidencia estoque abaixo do mínimo. Na aba Alertas, o filtro de validade presume que todos os registros sem alerta de estoque têm alerta de validade. Vidrarias aparecem com quantidades em litros e sem capacidade no nome, o que dificulta distinguir peças do mesmo tipo.

| Issue de origem | Requisitos | Critérios |
| --- | --- | --- |
| [#466 — Indicador na listagem e filtros de alertas](https://github.com/ifpebj-ti/lab-solos/issues/466) | RF-001 a RF-003, RNF-001 | CA-001 a CA-007 |
| [#467 — Quantidade e capacidade de vidrarias](https://github.com/ifpebj-ti/lab-solos/issues/467) | RF-004 | CA-008 a CA-010 |

**Objetivo e métricas de sucesso**

- Identificar em Meus Produtos se cada item tem alerta e reconhecer seus motivos pelo estado visível da listagem.
- Fazer os resultados dos filtros Todos, Validade e Estoque corresponderem às respectivas regras de inclusão, com uma linha por produto no filtro Todos.
- Conferir três condições na listagem de vidrarias: quantidade singular e plural, capacidade disponível junto ao nome e nome legível quando a capacidade está ausente.

**Usuários e jornadas**

A administração consulta Meus Produtos para distinguir materiais e reconhecer quais precisam de atenção. Na aba Alertas, pesquisa um material e usa os filtros Todos, Validade ou Estoque para orientar a conferência e a reposição. Ao comparar vidrarias com o mesmo nome, identifica a capacidade de cada peça e sua quantidade em estoque.

**Escopo**

**Incluído**

- Indicador permanente de alerta em Meus Produtos e estado legível por produto.
- Cálculo independente dos motivos de alerta e resultados, totais exibidos e estados vazios da aba Alertas.
- Quantidade em unidades e capacidade em ml no nome exibido das vidrarias em Meus Produtos.

**Fora de escopo**

- Mudança do prazo de 10 dias do alerta de validade.
- Novos canais de notificação, reposição automática e alteração da unidade histórica gravada para produtos.

**Requisitos funcionais**

**RF-001 — Manter visível a indicação de alerta na listagem**

A listagem de Meus Produtos deve manter uma indicação de alerta com triângulo e exclamação ainda que nenhum produto precise de atenção. Para cada produto exibido, deve ser possível reconhecer se há alerta e, quando houver, os motivos aplicáveis.

**RF-002 — Classificar estoque e validade independentemente**

**Estoque abaixo do mínimo** aplica-se somente quando a quantidade atual é estritamente menor que a mínima. **Validade** aplica-se a produtos vencidos, que vencem hoje ou nos próximos 10 dias, inclusive o décimo dia. Ausência de data de validade não gera esse motivo. Cada produto pode ter zero, um ou dois motivos.

**RF-003 — Filtrar os produtos pelos motivos de alerta**

A aba Alertas deve incluir somente produtos com pelo menos um motivo. **Todos** reúne esses produtos sem duplicá-los, **Validade** inclui quem atende à regra de validade e **Estoque** inclui quem está abaixo do mínimo. Um produto com ambos os motivos é elegível em cada filtro específico. Os cartões de totais existentes devem seguir as mesmas regras de classificação e o estado vazio deve refletir o filtro aplicado.

**RF-004 — Distinguir a quantidade e a capacidade de vidrarias**

Em Meus Produtos, a quantidade de vidrarias deve ser exibida em unidades, com singular para uma peça e plural para as demais quantidades. Quando houver uma capacidade cadastrada, a coluna Nome deve acrescentá-la em ml ao nome. Sem capacidade disponível, a coluna deve exibir o nome cadastrado. As quantidades dos demais tipos continuam com suas unidades correspondentes.

**Requisitos não funcionais**

**RNF-001 — Comunicar os motivos por texto**

O estado e os motivos de alerta precisam ser compreensíveis por texto associado ao produto e acessível a tecnologias assistivas. O triângulo evidencia a indicação visualmente.

**Critérios de aceitação**

**CA-001 — Indicação permanente (RF-001, RNF-001)**

- Dado que Meus Produtos contém somente itens sem alerta, ou que a lista está vazia
- Quando a administração abrir a listagem
- Então a indicação com o triângulo e a exclamação permanece visível e as linhas existentes podem ser reconhecidas como sem alerta

**CA-002 — Limite estrito de estoque (RF-001, RF-002, RNF-001)**

- Dados três produtos sem alerta de validade, com quantidades abaixo, igual e acima do mínimo
- Quando a administração consultar Meus Produtos e a aba Alertas
- Então apenas o primeiro exibe o motivo **Estoque abaixo do mínimo** na lista geral e aparece no filtro Estoque

**CA-003 — Janela vigente de validade (RF-002, RF-003)**

- Dado um conjunto de produtos com estoque suficiente e validade passada, no dia atual, a 10 dias ou a 11 dias, incluindo também um produto sem data de validade
- Quando a administração consultar o filtro Validade na data de referência
- Então somente os produtos com validade passada, no dia atual e a 10 dias aparecem nesse filtro

**CA-004 — Produto com dois motivos (RF-001, RF-002, RF-003, RNF-001)**

- Dado um produto com validade dentro da janela de alerta e estoque abaixo do mínimo
- Quando a administração conferir Meus Produtos e alternar entre Todos, Estoque e Validade
- Então a listagem apresenta os dois motivos e o produto aparece uma vez em cada filtro, com uma contribuição ao total geral e a cada total por motivo

**CA-005 — Inclusão exclusiva na aba Alertas (RF-002, RF-003)**

- Dado um conjunto de produtos com somente alerta de estoque, somente alerta de validade, ambos os motivos e nenhum motivo, incluindo um produto sem alerta com estoque igual ao mínimo
- Quando a administração consultar Todos e aplicar cada filtro específico
- Então Todos inclui somente os produtos com pelo menos um motivo, e cada filtro específico inclui somente os produtos com o motivo correspondente

**CA-006 — Resultado vazio (RF-003)**

- Dado que nenhum produto corresponde ao filtro de alertas ou à busca aplicada
- Quando a administração consultar a lista filtrada
- Então a aba informa que não há resultados para a consulta e não apresenta produtos de outro filtro

**CA-007 — Acesso à aba Alertas (RF-003)**

- Dado um usuário sem a permissão de consultar alertas operacionais
- Quando ele tentar consultar diretamente os dados da aba Alertas
- Então a consulta é recusada sem expor os registros de alertas da administração

**CA-008 — Singular e plural da quantidade de vidrarias (RF-004)**

- Dado um registro de vidraria com quantidade 1 e outro com quantidade 4
- Quando a administração consultar Meus Produtos
- Então as quantidades aparecem como `1 unidade` e `4 unidades`

**CA-009 — Capacidade disposta no nome (RF-004)**

- Dada uma lista com dois registros chamados Béquer com capacidades de 250 e 500 ml, e outro registro de vidraria sem capacidade disponível
- Quando a administração conferir a coluna Nome em Meus Produtos
- Então as linhas dos béqueres exibem `Béquer 250 ml` e `Béquer 500 ml`, e o terceiro registro exibe o próprio nome sem sufixo de capacidade

**CA-010 — Unidade dos demais produtos (RF-004)**

- Dado um conjunto de produtos de outros tipos com unidades de medida definidas, incluindo um produto químico medido em litros
- Quando a administração consultar suas quantidades em Meus Produtos
- Então a lista apresenta cada quantidade com a unidade correspondente ao produto

**Estratégia de validação**

Automatizar a classificação pelos limites de quantidade e de validade e o resultado dos filtros e dos cartões, com data de referência controlada e inventário sintético. Verificar no navegador o indicador permanente, seu texto acessível, os estados vazios e a apresentação de vidrarias com e sem capacidade. Registrar o resultado de cada caso de classificação e a conferência das linhas e totais.

**Dependências e riscos**

- [Cadastro de produtos](../cadastro-de-produtos/prd.md) define o preenchimento de datas e trabalha com a mesma interpretação do dia atual. O cadastro atual de vidrarias já pede capacidade em ml.
- A regra antiga relatada no manual inclui quantidade igual ao mínimo. Alinhar o manual ao comportamento do aceite de #466 quando a mudança estiver disponível.
- Referências do comportamento atual em [manual da administração](../../../../docs/manual/administrador.md#ação-consultar-alertas-operacionais), [lista de produtos](../../../../frontend/src/components/screens/SearchMaterialComponent.tsx), [painel de alertas](../../../../frontend/src/pages/FollowUp.tsx) e [consultas de produtos](../../../../backend/LabSolos-Server-DotNet8/Controllers/ProdutosController.cs).

**Decisões da validação de descoberta**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#cadastro-e-alertas).

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Grilling | Aplicar a descoberta prevista na skill `create-prd` | Dispensado pelo usuário para as issues abertas | Os comportamentos confirmados vêm das issues. |
| Dia civil da validade | Usar a mesma referência que Cadastro | Usuário aprovou `America/Sao_Paulo` como padrão no servidor | A virada do dia e o limite de dez dias usam o dia civil institucional. O produto está vencido a partir do dia seguinte à validade. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/listagem-e-alertas-de-produtos/prd.md).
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

<a id="prd-notificacoes-e-auditoria"></a>

## PRD: Notificações e auditoria

- Status: rascunho
- Responsável: não definido
- Atualizado em: 2026-11-15
- Validação de descoberta: dispensada-pelo-usuário

**Contexto e problema**

Notificações individuais e coletivas precisam respeitar o mesmo escopo de destinatários na consulta, na contagem e na atualização. Cada destinatário acompanha a própria leitura. A auditoria precisa registrar eventos com autoria verificável e preservar o histórico de alterações de classificação, de modo que a equipe autorizada consiga revisar os resultados da detecção.

O contexto das notificações está em `NotificacoesController.cs`, `NotificacaoService.cs`, `Notificacao.cs` e `Notifications.ts`. O contexto da auditoria está em `AuditoriaController.cs`, `AuditoriaService.cs`, `AuditoriaMiddleware.cs`, `LogAuditoriaRepository.cs` e `Auditoria.tsx`.

| Issue | Requisitos | Critérios |
| --- | --- | --- |
| [#475 — Destinatários e leitura individual](https://github.com/ifpebj-ti/lab-solos/issues/475) | RF-001, RF-002, RF-003, RNF-001 | CA-001, CA-002, CA-003, CA-004, CA-005 |
| [#478 — Integridade da auditoria e detecção](https://github.com/ifpebj-ti/lab-solos/issues/478) | RF-004, RF-005, RF-006, RF-007, RNF-001, RNF-002 | CA-005, CA-006, CA-007, CA-008, CA-009, CA-010 |

**Objetivo e métricas de sucesso**

Validar todos os casos da matriz aprovada de destinatários, ações e permissões. Nas evidências, uma atualização de leitura deve preservar o estado dos demais destinatários. Todos os eventos amostrados devem apresentar autoria ou ausência de ator válido conforme o caso. As mudanças de classificação precisam ter histórico próprio, e a detecção deve produzir o resultado esperado em todos os cenários sintéticos definidos na tabela de regras.

**Usuários e jornadas**

- Destinatário que consulta, conta e marca como lidas as próprias notificações.
- Administrador ou processo autorizado que emite notificações e, quando permitido, solicita exclusão.
- Administrador com acesso à auditoria que consulta, exporta e revisa classificações.
- Equipe autorizada que avalia a confiabilidade dos eventos e os casos sinalizados.

**Escopo**

**Incluído**

- Escopo de destinatários para consulta, contagem, atualização individual e em lote e estado de leitura individual.
- Emissão e exclusão de notificações conforme permissões, elegibilidade, cotas e auditoria.
- Origem e validação de eventos, trilha de reclassificação, limites de consulta e exportação e critérios do detector.

**Fora de escopo**

- Introdução de novos canais de notificação ou revisão do conteúdo das notificações do produto.
- Avisos de troca de e-mail e ciclo de sessão, que pertencem a [Segurança de contas e sessões](../seguranca-de-contas-e-sessoes/prd.md).

**Requisitos funcionais**

**RF-001 — Escopo comum de destinatários**

Listagem, filtro de não lidas, contagem e atualização de leitura, individual ou em lote, aplicam a mesma política de destinatários e usam o usuário autenticado como contexto. Resultados fora do escopo seguem o contrato de acesso sem divulgar dados da notificação.

**RF-002 — Leitura individual**

O estado de leitura de uma notificação pertence a cada destinatário. Marcar uma notificação como lida atualiza somente a lista, o filtro e a contagem do usuário que realizou a ação.

**RF-003 — Emissão e exclusão autorizadas**

Emissão manual e automática validam a autorização e a elegibilidade do destinatário ou grupo, conforme o tipo de notificação. A emissão respeita as cotas revisadas. A exclusão exige a autorização e o escopo definidos para a ação. Emissões e exclusões permitidas produzem a trilha prevista pela regra de negócio.

**RF-004 — Origem confiável dos eventos**

O servidor determina ator, ação e recurso a partir do contexto da operação auditável e valida os campos registrados. O produto representa a ausência de ator válido sem atribuir a ação a outra conta.

A trilha obrigatória cobre decisões e concessões de conta, trocas de e-mail, baixas e devoluções de empréstimos, e emissão e exclusão de notificações. O evento ou seu registro durável integra a transação da operação. Se a gravação falhar, a operação é revertida. A trilha obrigatória tem retenção de 365 dias.

Falhas de operação e tentativas sem identidade válida integram o diagnóstico operacional, com retenção de 30 dias. Se o registro secundário falhar, o sistema sinaliza a falha com identificador de correlação e mantém o resultado da operação principal. O servidor registra ação, recurso, momento, resultado e origem, distinguindo usuário autenticado, processo autorizado e ausência de identidade válida. Excluir senhas, tokens e corpos completos de requisições.

**RF-005 — Revisão de classificações com histórico**

Alterações de classificação respeitam os papéis, transições e justificativas aprovados. O evento original é preservado. Cada alteração permitida gera um evento próprio com autoria, momento, classificação anterior e resultante e motivo quando exigido.

**RF-006 — Consulta e exportação dentro do escopo**

Consulta, relatório e exportação de auditoria exigem a autorização definida e respeitam os limites que se aplicam à operação. O produto preserva filtros e escopo ao navegar em resultados ou gerar uma exportação.

**RF-007 — Detecção revisável**

O detector usa critérios documentados por categoria, com janelas, limiares e condições de avaliação. O resultado diferencia atividade normal, atividade suspeita e ausência de usuário válido. A classificação automática deve poder ser examinada pela equipe autorizada com base na regra aplicada.

**Requisitos não funcionais**

**RNF-001 — Privacidade em notificações e auditoria**

Respostas e evidências devem limitar dados ao escopo autorizado. Os eventos, exportações e evidências de validação devem omitir material de autenticação e dados pessoais sem finalidade definida. Listas vazias e falhas de acesso seguem os estados documentados da interface e da API.

**RNF-002 — Integridade e observabilidade da auditoria**

A equipe autorizada consegue relacionar um evento ao contexto auditado e, quando aplicável, às reclassificações. A validação usa resultados sanitizados e demonstra a preservação do evento original e a aplicação das regras revisadas de detecção.

**Critérios de aceitação**

**CA-001 — Consulta, contagem e leitura autorizadas (RF-001, RF-002, RNF-001)**

- Dados destinatários com notificações individuais, coletivas e um usuário elegível sem notificações
- Quando cada usuário consulta, filtra, conta e marca as próprias notificações
- Então cada consulta e atualização segue o mesmo escopo, os filtros refletem a própria leitura e a ausência de resultados é exibida como lista vazia e contador zerado

**CA-002 — Notificação fora do escopo (RF-001, RNF-001)**

- Dadas notificações fora do escopo de um usuário autenticado
- Quando esse usuário consulta ou tenta alterar sua leitura, individualmente ou em lote
- Então os itens fora do escopo não são exibidos, contabilizados ou alterados, e o resultado segue o contrato público de acesso

**CA-003 — Leitura coletiva por destinatário (RF-002)**

- Dada uma notificação coletiva não lida destinada a dois usuários sintéticos
- Quando o primeiro usuário registra a própria leitura
- Então a notificação passa a lida para o primeiro e mantém a lista, a contagem e o estado de não lida do segundo

**CA-004 — Permissões, destinatários e cotas (RF-003)**

- Dados casos de emissão manual e automática com permissões, elegibilidade e volume dentro e fora dos limites aprovados
- Quando as emissões são avaliadas
- Então somente as previstas na política são efetivadas, e os casos excedentes ou inelegíveis recebem o tratamento definido

**CA-005 — Exclusão e trilha da operação (RF-003, RF-004)**

- Dadas solicitações autorizadas e sem autorização para exclusão de notificação e uma emissão efetivada
- Quando o resultado de cada operação e seu histórico são consultados
- Então a exclusão ocorre somente no caso permitido e os eventos exigidos pela regra são vinculados à ação e ao ator ou processo que a realizou

**CA-006 — Proveniência do evento (RF-004, RNF-001, RNF-002)**

- Dados eventos sintéticos de operações auditáveis com ator válido e sem ator válido
- Quando a auditoria registra as operações
- Então ator, ação e recurso correspondem ao contexto confiável, a ausência de ator é representada conforme a regra e os registros omitem material de autenticação

**CA-007 — Classificação autorizada e histórico (RF-005, RNF-002)**

- Dados um evento e solicitações de reclassificação permitidas e proibidas pela regra
- Quando as solicitações são avaliadas
- Então somente as permitidas alteram a classificação, o evento original permanece verificável e cada alteração concluída tem evento próprio com autoria, momento, mudança e motivo quando exigido

**CA-008 — Autorização, filtros e limites de exportação (RF-006, RNF-001)**

- Dados usuários com e sem permissão e resultados que ultrapassam o teto revisado
- Quando consultam, geram relatório ou exportam auditoria
- Então apenas o perfil autorizado recebe resultados dentro dos limites, com preservação dos filtros e do escopo

**CA-009 — Detecção nas janelas e nos limiares (RF-007, RNF-002)**

- Dados eventos sintéticos normais, suspeitos e sem usuário válido, incluindo casos de fronteira das regras
- Quando o detector avalia cada conjunto
- Então o resultado coincide com a categoria esperada e pode ser relacionado à regra documentada que determinou a avaliação

**CA-010 — Evidência minimizada (RNF-001, RNF-002)**

- Dadas amostras sintéticas dos registros, do histórico e de uma exportação autorizada
- Quando a equipe revisa os campos e as evidências coletadas
- Então os campos correspondem às finalidades definidas, omitem material de autenticação e permitem verificar as relações entre evento, classificação e trilha correspondente

**Estratégia de validação**

Automatizar a matriz de destinatários, leitura individual e em lote, permissão de emissão e exclusão, cotas, autoria e reclassificação. Cobrir a exportação e os resultados de detecção com eventos e contas sintéticas, incluindo estados sem resultados e fronteiras de janelas e limiares. Anexar a matriz e a tabela de regras revisadas, acompanhadas das evidências sanitizadas das operações.

**Dependências e riscos**

- A matriz de acesso de [Segurança de contas e sessões](../seguranca-de-contas-e-sessoes/prd.md) orienta a elegibilidade. O teto de consulta e exportação segue [Proteção da API e do proxy](../protecao-de-api-e-proxy/prd.md).
- A detecção depende de eventos confiáveis e de critérios revisáveis. A equipe deve documentar como distingue a ausência de usuário válido de eventos atribuídos a uma conta.
- Notificações coletivas já emitidas podem ter histórico insuficiente para determinar o estado de cada destinatário. O tratamento desse histórico precisa de decisão explícita.

**Suposições**

- Suposição — As notificações individuais e coletivas continuam nas jornadas atuais, com isolamento de leitura para cada destinatário. Seleção de grupos e tratamento histórico aguardam revisão.

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#api-limites-e-auditoria).

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Dispensa do grilling | Usar as issues e o comportamento documentado como base | Dispensada pelo usuário | Regras de destinatários, auditoria e detecção exigem confirmação nos itens em aberto |
| Registro e retenção da auditoria (#478) | Distinguir trilha transacional obrigatória e diagnóstico operacional | Aprovada pelo usuário conforme RF-004 e a [política técnica](./techspec.md#política-aprovada-de-registro-e-retenção) | Define origens, eventos, campos mínimos, prazos e tratamento de falhas. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/notificacoes-e-auditoria/prd.md).
---

<a id="prd-observabilidade-e-carga"></a>

## PRD: Observabilidade e teste de carga

- Status: parcial — #519 concluída após validação persistente no host público e promoção a main em 2026-12-04; #520 permanece parcial, com evidência sintética limitada.
- Responsável: não definido
- Atualizado em: 2026-12-04
- Validação de descoberta: dispensada pelo usuário, que autorizou decisões e pediu que não fossem feitas perguntas.
- Issues: [#519](https://github.com/ifpebj-ti/lab-solos/issues/519), [#520](https://github.com/ifpebj-ti/lab-solos/issues/520).

**Contexto e problema**

O health check e o identificador de correlação existentes não oferecem ao operador séries de volume, duração e erros, nem uma consulta de traces. Também não há referência medida de carga e saturação. As issues solicitam diagnóstico verificável sem exposição de dados pessoais.

**Objetivo e métricas de sucesso**

O operador consegue consultar métricas e um trace de requisição correlacionado aos logs e repetir cenários de carga controlados. O relatório identifica versão, intervalo, volume, p95, erros e recursos para cada cenário. Não se estabelece SLO de negócio nem se presume a capacidade da VM sem medição.

**Usuários e jornadas**

Operador autorizado consulta sinais de uma requisição sintética e verifica recursos do ambiente; equipe de qualidade executa uma carga limitada e registra evidências e conclusões. Uma pessoa não autorizada não pode consultar os dados operacionais.

**Escopo**

**Incluído**

Métricas de requisições e recursos; trace com etapas e correlação; acesso restrito, retenção e guia operacional; cenários k6 reproduzíveis com dados sintéticos, interrupção, medições e relatório de gargalos.

**Fora de escopo**

Capacidade garantida para produção, testes destrutivos, publicação de dados pessoais, monitoramento de usuários individuais e alterar regras de negócio.

**Requisitos funcionais**

- **RF-001:** consultar volume, latência e erros por intervalo e recursos relevantes de VM e serviços.
- **RF-002:** consultar trace de requisição sintética com duração e etapas identificáveis, correlacionável com logs disponíveis.
- **RF-003:** restringir consulta operacional e documentar acesso, retenção, exclusões e diagnóstico.
- **RF-004:** executar cenários representativos reproduzíveis de carga controlada com dados sintéticos, volume, duração, pré-condições e limites de interrupção registrados.
- **RF-005:** registrar por cenário volume, p95, erro, recursos, versão e intervalo; identificar gargalos observados ou ausência no perfil testado e fundamentar sugestões.

**Requisitos não funcionais**

- **RNF-001:** a coleta e as evidências excluem segredos, credenciais, corpos de requisição e dados pessoais; consulta exige autenticação e autorização.
- **RNF-002:** a execução limita carga e é interrompível; indisponibilidade da coleta deve ser explícita, sem alterar o resultado funcional da requisição.
- **RNF-003:** uma atualização ou reversão normal da aplicação preserva a configuração OTLP do backend, não remove nem interrompe os serviços da stack de observabilidade já implantada e mantém seus volumes persistentes consultáveis.

**Critérios de aceitação**

**CA-001 — sinais (RF-001)**
- Dado cenário controlado, quando o operador compara intervalos antes e durante a carga, então vê volume, latência, erros e recursos com intervalos identificados.

**CA-002 — trace e correlação (RF-002)**
- Dado uma requisição sintética, quando o operador pesquisa seu identificador, então encontra trace com duração e etapas e a correlação com logs disponíveis.

**CA-003 — acesso e retenção (RF-003, RNF-001)**
- Dado operador não autorizado, quando tenta consultar os sinais, então o acesso é negado; o guia descreve acesso autorizado, retenção e dados excluídos.

**CA-004 — execução controlada (RF-004, RNF-002)**
- Dado ambiente identificado e dados sintéticos, quando o operador executa os comandos versionados, então os limites de volume, duração e interrupção são aplicáveis e reproduzíveis.

**CA-005 — análise (RF-005)**
- Dado uma execução concluída, quando consulta o relatório, então encontra por cenário versão, intervalo, volume, p95, erros, recursos, critérios, evidências e conclusões limitadas ao perfil testado.

**CA-006 — falha e privacidade (RNF-001, RNF-002)**
- Dado coleta indisponível, quando a aplicação atende uma requisição, então a falha de coleta é observável e não altera o contrato funcional; evidências não contêm credenciais, corpos ou dados pessoais.

**CA-007 — persistência entre releases (RNF-003)**
- Dada a stack de observabilidade ativa, quando o timer implanta uma release da aplicação ou executa seu rollback, então a configuração OTLP do backend permanece aplicada e os serviços e volumes de observabilidade permanecem intactos e consultáveis.

**Estratégia de validação**

Testes automatizados cobrem instrumentação, rejeição de acesso, sanitização e limites de cenários. Execução controlada fornece evidências sanitizadas dos sinais, trace, correlação e resumo k6. Não substituir uma observação real por resultado simulado.

**Dependências e riscos**

Acesso operacional à VM e ambiente com dados sintéticos; recursos finitos e impacto sobre usuários reais. Uma implantação ou carga só se realiza após confirmar isolamento, capacidade e interrupção segura. Repositório e release implantada podem divergir; registrar SHA e versão.

**Suposições**

Existe operador com acesso administrativo à VM e é possível criar ambiente controlado. A confirmação ocorrerá antes da execução; caso contrário, registrar bloqueio sem alegar cumprimento.

**Perguntas abertas**

Nenhuma decisão de produto pendente; capacidade, ambiente e sinais existentes devem ser constatados na execução, não presumidos.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta | Impacto |
|---|---|---|---|
| Descoberta interativa | Examinar ambiente e limites antes da implantação | Dispensada por solicitação explícita | Hipóteses e evidências reais permanecem obrigatórias. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/observabilidade-e-carga/prd.md).
---

<a id="prd-operacao-e-observabilidade-da-vm"></a>

## PRD: Gestão de contêineres, logs, alertas e carga no ambiente publicado

- Status: aprovado
- Issue: #559
- Responsável: Nathan
- Atualizado em: 2026-12-12
- Validação de descoberta: confirmada

**Contexto e problema**

O `labon.nmvr.me` (167.234.229.133) é servido pela VM `labon-recovery-20261014`, que roda a pilha de produção e o overlay de observabilidade (`infra/observability/compose.yml`: OpenTelemetry Collector, Prometheus, Tempo, Grafana e node-exporter). A VM `labon-prod`, gerida pelo Terraform, não atende o domínio.

Faltam três itens da avaliação de infraestrutura:

- **Gestão de contêineres (#558):** não há painel de gerenciamento; a operação é feita por SSH e Docker Compose.
- **Logs e alertas (#559):**
  - O Collector tem pipelines apenas de métricas e traces.
  - O backend não exporta logs por OTLP, e os logs ficam só no `json-file` do Docker.
  - O diretório de alertas do Grafana é um esboço, e os serviços de observabilidade não têm rotação de logs.
- **Carga no ambiente publicado (#560):** os cenários k6 rodaram só no runner da CI e numa pilha isolada, nunca contra o ambiente publicado.

**Objetivo e métricas de sucesso**

- Painel de gerenciamento em operação no host publicado, sem novas portas públicas.
- Logs do backend consultáveis no Grafana e correlacionados por `trace_id`.
- Regras de alerta mínimas provisionadas por arquivo e testadas.
- Um teste de carga controlado contra `labon.nmvr.me`, com p95, p99 e taxa de erro registrados e análise de gargalos.

**Usuários e jornadas**

- **Operador (equipe):** abre um túnel pelo OCI CLI, acessa o Portainer e o Grafana, consulta contêineres, logs e alertas.
- **Avaliador:** confere as evidências (capturas datadas, configuração versionada, resultados de carga) sem acesso privilegiado.

**Escopo**

**Incluído**

- Portainer CE com versão fixada no host `labon-recovery-20261014`, acessível só por túnel.
- Loki no overlay de observabilidade.
- Pipeline de logs no Collector, com sanitização.
- Exportação OTLP de logs no backend.
- Datasource Loki no Grafana, com correlação trace ↔ log.
- Regras de alerta do Grafana provisionadas por arquivo, sem notificação externa: API indisponível, taxa de 5xx, latência p95 e memória do host.
- Rotação de logs nos serviços do overlay.
- Roteiro de acesso por túnel aberto pelo OCI CLI, documentado.
- Teste k6 controlado no ambiente publicado (cenários `health` e `products`) com conta sintética, rampa de até 5 VUs e até 120 s, mais a análise.

**Fora de escopo**

- Corrigir a VM `labon-prod` ou a divergência entre o Terraform e o host publicado (registrada como risco).
- Notificação de alertas por e-mail, Discord ou outros canais.
- Coleta de logs do Caddy e do PostgreSQL por agente com acesso ao `docker.sock`.
- Testes de estresse, de capacidade máxima ou destrutivos.
- Expor Portainer ou Grafana publicamente.

**Requisitos funcionais**

**RF-001 — Plataforma de gerenciamento de contêineres**

O Portainer CE roda no host publicado, lista os contêineres do LabOn e exige login de administrador.

**RF-002 — Acesso administrativo por túnel**

Portainer e Grafana são acessados apenas por túnel: sessão SSH aberta a partir da máquina do operador (Bastion gerenciado pelo OCI CLI ou SSH direto) com encaminhamento local até o IP interno do contêiner. O roteiro está documentado.

**RF-003 — Agregação de logs do backend**

Os logs do backend são exportados por OTLP ao Collector, que os sanitiza e envia ao Loki. O Grafana permite consultá-los e filtrá-los por `trace_id`.

**RF-004 — Alertas provisionados**

Regras de alerta versionadas cobrem: health da API indisponível (verificado periodicamente, mesmo sem tráfego), taxa de respostas 5xx acima do limite, latência p95 acima do limite e memória do host acima do limite (apoio ao RNF-002). O estado delas aparece no Grafana.

**RF-005 — Teste de carga no ambiente publicado**

Os cenários `health` e `products` rodam contra `https://labon.nmvr.me` em janela combinada, com conta sintética. O resultado registra data, versão, VUs, duração, p95, p99 e taxa de erro, e a análise compara com a pilha isolada.

**Requisitos não funcionais**

**RNF-001 — Nenhuma porta pública nova**

A lista de segurança da VM e os serviços publicados continuam expondo apenas 22 (restrita), 80 e 443.

**RNF-002 — Orçamento de recursos**

Os serviços novos (Portainer e Loki) somam no máximo 512 MiB de limite de memória, e o host mantém pelo menos 15% de memória livre em operação normal.

**RNF-003 — Logs sem dados sensíveis**

Os logs agregados não contêm senhas, tokens, corpo de requisição, e-mail nem IP do cliente.

**RNF-004 — Retenção limitada**

O Loki retém logs por no máximo 7 dias, como o Prometheus e o Tempo. Todos os serviços do overlay têm rotação de logs do Docker.

**RNF-005 — Carga segura**

O teste de carga aborta automaticamente acima de 5% de erro, não passa de 5 VUs nem de 120 s por execução (limites aplicados pelo próprio script quando o alvo é remoto), e a conta sintética é removida ao final.

**RNF-006 — Deploy preserva o overlay**

Deploys e rollbacks automáticos não removem nem recriam Portainer, Loki ou seus volumes. Isso mantém o comportamento já garantido para o overlay de observabilidade (#519).

**Critérios de aceitação**

**CA-001 — Portainer em operação (RF-001, RNF-002)**

- Dado o host publicado após a implantação
- Quando o operador acessa o Portainer pelo túnel e faz login
- Então vê os contêineres `proxy`, `frontend`, `backend`, `db` e os do overlay, e o Portainer roda com limite de memória definido
- Falha observável: Portainer inacessível pelo túnel, sem login ou sem os contêineres do LabOn

**CA-002 — Sem exposição pública (RF-002, RNF-001)**

- Dado um cliente externo sem túnel
- Quando tenta acessar o Portainer e o Grafana pelo IP público ou pelo domínio
- Então a conexão é recusada ou dá 404, e a varredura das portas do host mostra apenas 22, 80 e 443
- Falha observável: qualquer painel respondendo fora do túnel

**CA-003 — Logs correlacionados (RF-003, RNF-003)**

- Dada uma requisição sintética com `trace_id` conhecido
- Quando o operador filtra o Loki por esse `trace_id` no Grafana
- Então vê a linha de log da requisição e navega até o trace no Tempo; amostras de logs não têm e-mail, token, IP nem corpo de requisição
- Falha observável: log ausente, sem `trace_id` ou com dado sensível

**CA-004 — Alertas disparam (RF-004)**

- Dadas as regras provisionadas
- Quando o health da API fica indisponível num teste controlado (backend parado por até 5 minutos em janela combinada no host publicado)
- Então o alerta correspondente muda para `Firing` no Grafana e volta a `Normal` após a recuperação
- Falha observável: alerta não provisionado ou sem mudança de estado

**CA-005 — Retenção e rotação (RNF-004)**

- Dada a configuração versionada
- Quando os testes de contrato da observabilidade rodam
- Então o Loki tem retenção ≤ 7 dias e todos os serviços do overlay têm rotação `json-file` limitada
- Falha observável: serviço sem `logging` limitado ou retenção maior

**CA-006 — Deploy preserva serviços (RNF-006)**

- Dado um deploy automático de nova versão no host
- Quando o `deploy-release.sh` conclui
- Então Portainer e Loki continuam em execução, com os mesmos volumes
- Falha observável: serviço removido ou recriado sem volume

**CA-007 — Carga controlada registrada (RF-005, RNF-005)**

- Dada a janela combinada e a conta sintética
- Quando os cenários rodam com `ALLOW_REMOTE=yes` contra `https://labon.nmvr.me`
- Então a evidência registra data, versão, VUs, duração, p95, p99 e taxa de erro de cada cenário, a análise de gargalos com métricas e traces do Grafana, e a remoção da conta sintética
- Falha observável: execução sem registro, acima dos limites ou com a conta sintética ainda ativa

**Estratégia de validação**

- Testes de contrato em Python (`.github/scripts/tests/test_observability_stack.py` e novos): imagens fixadas, ausência de portas públicas, retenção, rotação, pipeline de logs e regras de alerta.
- Teste de integração do backend para a exportação de logs sanitizados.
- Laboratório de observabilidade da CI estendido com consulta ao Loki.
- Evidências operacionais no host (capturas datadas e saídas de comando sanitizadas).
- Execução k6 registrada.

**Dependências e riscos**

- **Divergência entre Terraform e host publicado:** o host `labon-recovery-20261014` não é gerido pelo Terraform. Mudanças ficam documentadas no README de operação. A reconciliação está fora de escopo.
- **Memória:** a VM tem cerca de 4 GB. Loki e Portainer podem pressionar a memória. Mitigação: limites por serviço e medição antes/depois.
- **Acesso:** depende do OCI CLI configurado na máquina do operador (perfis `DEFAULT` e `LABON_GOAL`, região `sa-saopaulo-1`) e das chaves SSH do operador.
- O carregamento automático de serviços novos não está no `deploy-release.sh`. Os serviços são ativados manualmente, como o overlay atual.
- O teste de carga pode afetar usuários reais. Mitigação: janela combinada, limites e aborto automático.

**Suposições**

- O OCI Bastion gerenciado (sessão SSH) pode ser usado na subnet do host publicado. Se não puder, o túnel é SSH direto com a chave do operador. Em ambos os casos o encaminhamento é feito com `ssh -L`, porque Grafana e Portainer não publicam portas no host.
- O Grafana 13 suporta alert rules e política de notificação provisionadas por arquivo, com um contact point sem destino real, mostrando o estado só no painel.

**Perguntas abertas**

- Janela de horário para o teste de carga e o teste de alerta (definida na execução de T007/T008).

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Agrupamento | Um PRD para #558, #559 e #560 | Confirmado | Uma frente de operação |
| Ferramenta de gestão | Portainer CE | Confirmado | Lista todos os contêineres sem reorganizar os compose |
| Acesso aos painéis | Somente túnel | Via OCI CLI da máquina do operador | Sem portas novas; roteiro documentado |
| Host-alvo | `labon-recovery-20261014` | Confirmado | Divergência com o Terraform registrada como risco |
| Coleta de logs | OTLP do backend via Collector | Confirmado | Muda o backend e o Collector; sem `docker.sock` |
| Notificação de alertas | Só no Grafana | Confirmado | Sem credenciais novas |
| Escopo da carga | `health` + `products` com conta sintética | Confirmado | Conta criada e removida na janela |

Issues relacionadas: #558, #560.

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/operacao-e-observabilidade-da-vm/prd.md).
---

<a id="prd-planilhas-materiais"></a>

## PRD — Importação e exportação de planilhas de materiais

- Status: aprovado para especificação
- Responsável: Nathan Maciel
- Atualizado em: 2026-12-03
- Validação de descoberta: confirmada
- Issue: [#532](https://github.com/ifpebj-ti/lab-solos/issues/532)

**Contexto e problema**

O LabOn cadastra químicos, vidrarias e outros materiais em abas próprias. Quem mantém os dados em planilhas precisa digitá-los novamente, item por item. A lista de materiais precisa disponibilizar um arquivo único para a consulta do catálogo com os campos de cada categoria.

**Objetivo e métricas de sucesso**

Permitir que um administrador cadastre vários materiais da mesma categoria em uma operação. Disponibilizar a quem consulta o catálogo um arquivo com as três categorias. Os seis critérios da issue serão medidos pelo conteúdo dos arquivos, pelos registros gravados e pelas mensagens apresentadas ao usuário.

**Usuários e jornadas**

- Administrador baixa o modelo da aba, preenche o arquivo e importa pela mesma aba de Adicionar Bens.
- Usuário autenticado que pode consultar o catálogo baixa a planilha na lista de materiais, independentemente dos filtros em uso.

**Escopo**

**Incluído**

Modelos preenchíveis em XLSX, importação integral por categoria e exportação do catálogo ativo em um único XLSX.

**Fora de escopo**

Edição ou deduplicação de materiais por planilha, importação simultânea de várias categorias, importação de CSV ou XLS, exportação de histórico de empréstimos e de materiais desativados.

**Requisitos funcionais**

- RF-001 — Cada aba de Adicionar Bens oferece **Baixar planilha modelo**, com as colunas, a ordem e formatos do respectivo cadastro.
- RF-002 — Cada aba oferece **Importar planilha**. Um modelo válido cadastra todos os materiais na categoria correspondente e respeita as regras do cadastro, inclusive a confirmação de validade vencida de químicos.
- RF-003 — Uma planilha incompatível ou uma linha inválida impede a gravação do lote inteiro. Erros de dados identificam a linha e a coluna a corrigir.
- RF-004 — **Exportar para planilha** baixa o catálogo ativo em um XLSX com as abas Químicos, Vidrarias e Outros, nessa ordem. Todas as abas mantêm os cabeçalhos, a ordem das colunas e os formatos dos modelos, inclusive quando vazias.

**Requisitos não funcionais**

- RNF-001 — A importação exige a mesma permissão administrativa do cadastro. A exportação exige acesso à lista de materiais.
- RNF-002 — A importação apresenta o resultado na tela e informa quando o arquivo ou o lote excede o limite aceito.

**Critérios de aceitação**

**CA-001 — Modelo por categoria (RF-001)**

- Dado o cadastro aberto em uma das três abas
- Quando a pessoa baixa o modelo
- Então recebe um XLSX preenchível com o nome da categoria, cabeçalhos e formatos próprios do cadastro.

**CA-002 — Importação válida (RF-002, RNF-002)**

- Dado um modelo preenchido com materiais válidos
- Quando um administrador o importa na aba correspondente
- Então a tela confirma o total criado e todos os materiais aparecem no catálogo na categoria correta.

**CA-003 — Rejeição integral com diagnóstico (RF-002, RF-003, RNF-002)**

- Dado um arquivo incompatível, um modelo de outra categoria, um lote acima do limite ou um modelo com dados inválidos
- Quando o administrador o importa
- Então a tela explica o problema, informa linha e campo para cada erro de dados e o catálogo permanece sem itens desse lote.
- Dado um químico vencido
- Quando a data registrada ainda precisa de confirmação
- Então a tela identifica a linha e a data, solicita confirmação explícita e grava o lote inteiro somente se a validação final passar.

**CA-004 — Exportação consolidada (RF-004)**

- Dado um catálogo com materiais em várias categorias
- Quando a pessoa escolhe **Exportar para planilha**, com ou sem filtro ativo
- Então baixa um único XLSX com exatamente as abas Químicos, Vidrarias e Outros, nessa ordem, com os registros das categorias correspondentes.

**CA-005 — Equivalência dos formatos e abas vazias (RF-001, RF-004)**

- Dado que uma categoria do catálogo está vazia
- Quando a planilha é exportada
- Então a aba continua no arquivo com os cabeçalhos, a ordem e os formatos do respectivo modelo. Nas categorias preenchidas, números e datas são gravados como valores do Excel e campos de texto preservam o conteúdo.

**CA-006 — Permissões (RNF-001)**

- Dado um visitante ou uma pessoa sem permissão de cadastro
- Quando tenta importar
- Então o sistema recusa a operação. O usuário autenticado com acesso ao catálogo pode exportar.

**Estratégia de validação**

Testar a leitura dos três modelos, valores inválidos, incompatibilidade de categoria, importação atômica, confirmação de validade, autorização e a estrutura da exportação por reabertura do XLSX. Testar também os botões e as mensagens nas telas do fluxo.

**Dependências e riscos**

A importação depende das regras vigentes do cadastro. Arquivos corrompidos e colunas reordenadas podem gerar erros de leitura. A interface orienta o uso do modelo correspondente.

**Suposições**

A exportação tem o mesmo escopo do catálogo ativo e inclui todas as páginas de cada categoria. Um arquivo de exportação fornece a mesma estrutura de colunas que o modelo. A reimportação continua sujeita às regras atuais do cadastro.

**Perguntas abertas**

Nenhuma.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Tratamento de lote com linha inválida | Rejeitar o lote inteiro e indicar linha e campo | Rejeitar o lote inteiro e indicar linha e campo | A pessoa corrige o arquivo e repete a operação sem precisar reconciliar registros já inseridos. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/planilhas-materiais/prd.md).
---

<a id="prd-privacidade-e-lgpd"></a>

## PRD: Privacidade e tratamento de dados pessoais conforme a LGPD

- Status: aprovado
- Issue: #555
- Responsável: Nathan
- Atualizado em: 2026-12-13
- Validação de descoberta: confirmada

**Contexto e problema**

O LabOn trata dados pessoais de Administradores, Mentores e Mentorados: nome, e-mail, telefone opcional, instituição, curso, cidade, vínculo com o responsável, sessões, histórico de empréstimos, notificações e trilha de auditoria com IP e user agent. O inventário técnico e uma minuta interna existem desde a #524 (`docs/privacidade/aviso-rascunho.md` e `.codex/docs/specs/validacao-unidade-dois/evidencias/privacidade.md`), mas a minuta está marcada como "não publicar".

Hoje:

- nenhuma página de conteúdo da wiki menciona LGPD;
- o cadastro (`CreateAccount.tsx`) diz "conforme nossa [Política de Privacidade]" em texto puro, sem link;
- não existe rota pública de privacidade;
- não existe procedimento documentado para solicitações de titulares;
- a #524 foi fechada com esses itens pendentes, conforme o próprio comentário de encerramento.

**Objetivo e métricas de sucesso**

Dar transparência verificável ao tratamento de dados pessoais. Sucesso significa:

- aviso aprovado pelo responsável do projeto e publicado, acessível sem login a partir do cadastro e do login;
- página de privacidade e LGPD na wiki, ligada à Home e às páginas de segurança;
- procedimento de atendimento a titulares documentado e ensaiado com um caso fictício.

**Usuários e jornadas**

- **Visitante**: antes de criar a conta, lê o aviso a partir do cadastro ou do login.
- **Usuário autenticado**: consulta o aviso a qualquer momento pelo mesmo endereço público.
- **Titular**: identifica o canal oficial para exercer direitos.
- **Equipe e avaliador**: verificam na wiki como os dados são tratados.

**Escopo**

**Incluído**

- Revisão da minuta com o IFPE como controlador e o canal da Controladoria (`controladoria@reitoria.ifpe.edu.br` e Fala.BR, assunto "Dados Pessoais – LGPD").
- Registro da aprovação pelo responsável do projeto LabOn: nome e cargo de quem aprova, data, versão e prazos adotados. A Controladoria do IFPE não aprova o aviso (decisão de 2026-12-13); o aviso diz que é mantido pela equipe do projeto e que ainda não teve manifestação da Controladoria.
- Página pública `/privacidade` no frontend, com links no cadastro e no login.
- Página da wiki sobre privacidade e LGPD, com links a partir da Home, de Requisitos de Segurança e do Guia de Boas Práticas.
- Procedimento operacional de atendimento a solicitações de titulares.
- Correção das afirmações não verificadas sobre dados pessoais na wiki (ex.: RS-05, "todos os dados sensíveis criptografados").

**Fora de escopo**

- Parecer jurídico formal.
- Mudanças no modelo de dados ou nos prazos de retenção já implementados.
- Fluxo automatizado de solicitação de titular dentro do sistema.
- Registro de consentimento por usuário.

**Requisitos funcionais**

**RF-001 — Aviso de privacidade aprovado**

O aviso identifica o controlador (IFPE), o canal oficial de atendimento do IFPE, as finalidades, as categorias de dados, os critérios de retenção e descarte, o compartilhamento com operadores e os direitos do titular. Ele traz versão, data e o registro de aprovação pelo responsável do projeto, e diz de forma clara que é mantido pela equipe do projeto e que ainda não teve manifestação da Controladoria do IFPE.

**RF-002 — Publicação pública do aviso**

O aviso fica disponível em `/privacidade`, sem login, inclusive por acesso direto ao endereço ou ao recarregar a página.

**RF-003 — Acesso a partir do cadastro e do login**

O cadastro e o login trazem um link para `/privacidade`, que funciona com teclado. O texto "[Política de Privacidade]" sem link deixa de existir.

**RF-004 — Página de LGPD na wiki**

A wiki tem uma página sobre privacidade e LGPD, consistente com o aviso publicado e alcançável a partir da Home e das páginas de segurança.

**RF-005 — Procedimento para solicitações de titulares**

Um documento descreve recebimento, identificação proporcional do titular, encaminhamento, prazos de resposta, registro de acompanhamento e encerramento, com responsáveis e cuidados para não expor dados.

**Requisitos não funcionais**

**RNF-001 — Acessibilidade**

A página `/privacidade` e os links atendem ao padrão de acessibilidade já validado no projeto: Axe sem violações sérias ou críticas, navegação por teclado e foco visível.

**RNF-002 — Publicação condicionada à aprovação**

Nenhuma versão do aviso é publicada ou linkada sem registro de aprovação pelo responsável do projeto LabOn (`docs/privacidade/aprovacao.md`), com a versão igual à do aviso. A aprovação não depende da Controladoria do IFPE, mas o aviso e a página deixam explícito que ela ainda não se manifestou. Até a aprovação, a minuta continua interna.

**RNF-003 — Sem dados pessoais reais**

Exemplos, evidências e o ensaio do procedimento usam apenas dados fictícios.

**RNF-004 — Superfície pública controlada**

A nova rota pública entra na allowlist do proxy do frontend sem abrir outras rotas e sem enfraquecer CSP ou cabeçalhos de segurança.

**Critérios de aceitação**

**CA-001 — Conteúdo do aviso (RF-001, RNF-002)**

- Dado o aviso aprovado
- Quando um revisor o compara com o inventário de privacidade
- Então todas as categorias, finalidades, critérios de retenção, operadores e direitos listados no inventário aparecem no aviso, que mostra versão, data e responsável pela aprovação
- Falha observável: categoria do inventário ausente do aviso, ou aviso sem registro de aprovação

**CA-002 — Acesso anônimo à página (RF-002, RNF-004)**

- Dado um visitante sem sessão
- Quando acessa `https://labon.nmvr.me/privacidade` diretamente ou recarrega a página
- Então recebe HTTP 200 com o aviso, e os cabeçalhos de segurança são os mesmos das demais rotas públicas
- Falha observável: 404, redirecionamento para o login ou cabeçalhos de segurança ausentes

**CA-003 — Link no cadastro e no login (RF-003, RNF-001)**

- Dado o cadastro ou o login
- Quando a pessoa navega com Tab até o link de privacidade e pressiona Enter
- Então a página `/privacidade` abre com foco no título; no login, na mesma aba; no cadastro, em nova aba anunciada no nome do link, sem perder o formulário em andamento
- Falha observável: o link não recebe foco, não abre o aviso ou o texto "[Política de Privacidade]" continua sem link

**CA-004 — Acessibilidade da página (RNF-001)**

- Dada a página `/privacidade` em desktop e celular
- Quando a verificação Axe e o teste de teclado rodam
- Então não há violações sérias ou críticas, e todo o conteúdo é alcançável
- Falha observável: violação Axe sem exceção registrada

**CA-005 — Wiki de LGPD (RF-004)**

- Dada a wiki
- Quando o avaliador parte da Home
- Então chega à página de privacidade e LGPD em até um clique, a página aponta para `/privacidade` e o RS-05 deixa de afirmar criptografia não verificada
- Falha observável: página inexistente, sem link na Home ou com conteúdo divergente do aviso

**CA-006 — Procedimento de titular (RF-005, RNF-003)**

- Dado o procedimento documentado
- Quando a equipe ensaia uma solicitação fictícia de acesso e outra de correção
- Então o registro mostra recebimento, identificação proporcional, encaminhamento, resposta dentro do prazo definido no procedimento para aquele tipo de pedido e encerramento, sem dados reais
- Falha observável: etapa sem responsável ou ensaio com dado pessoal real

**CA-007 — Bloqueio sem aprovação (RNF-002)**

- Dada a minuta ainda sem aprovação registrada pelo responsável do projeto
- Quando alguém tenta publicar o aviso ou linkar o cadastro
- Então a tarefa de publicação fica `bloqueada` e a minuta continua com o aviso "não publicar"
- Falha observável: publicação ou link sem registro de aprovação

**Estratégia de validação**

- Testes de componente (Vitest + Testing Library) para os links e a página.
- Teste de rotas públicas (`routes.test.tsx`) e validador de cobertura de design (`check_design_coverage.py`).
- Teste de contrato do nginx (`test_browser_security_policy.py`).
- E2E Playwright do acesso anônimo e da navegação por teclado, com Axe.
- Revisão documental do aviso contra o inventário.
- Ensaio registrado do procedimento de titular.

**Dependências e riscos**

- **Risco de legitimidade:** o IFPE é o controlador, mas o aviso é aprovado pelo responsável do projeto, sem manifestação da Controladoria. Mitigação: o aviso e a página declaram essa condição, o canal oficial do IFPE segue indicado e, se a Controladoria se manifestar, o aviso e o procedimento ganham nova versão. A aprovação não atesta conformidade jurídica (fora de escopo: parecer jurídico).
- Mudar a allowlist do nginx afeta a política de segurança do navegador; os testes de contrato existentes cobrem isso.
- A wiki é editada à mão em repositório separado (`lab-solos.wiki`), fora do fluxo de PR do código.

**Suposições**

- O IFPE é o controlador e o canal da Controladoria aceita solicitações sobre o LabOn, conforme a página de Proteção de Dados do IFPE. A Controladoria não revisou o aviso nem confirmou esse fluxo para o LabOn; o aviso informa isso.
- Prazos de resposta: a LGPD (Art. 19) prevê confirmação e acesso em formato simplificado imediatamente, ou declaração completa em até 15 dias do requerimento; para os demais direitos, o Art. 18, §5º, remete os prazos a regulamento, ainda sem prazo geral fixado. Como o IFPE é órgão público, o Art. 23, §3º, determina que prazos e procedimentos observem a legislação específica (Habeas Data, Lei 9.784/1999 e Lei de Acesso à Informação, usada pelo Fala.BR), que pode prevalecer sobre os 15 dias do Art. 19. O procedimento define um prazo por tipo de pedido (correção em 15 dias; exclusão e anonimização em 30 dias), adotado pelo responsável do projeto na aprovação e sujeito a ajuste se a Controladoria se manifestar.
- Os prazos de retenção atuais no código (auditoria 365 dias, diagnóstico 30 dias, logs 10 MB × 3) serão aceitos como critérios iniciais e revistos pelo controlador.

**Perguntas abertas**

- Nenhuma. Decisão de 2026-12-13: o aprovador é o responsável pelo projeto LabOn, e não há aprovação da Controladoria do IFPE.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Agrupamento | PRD próprio para privacidade | Confirmado (3 PRDs) | Bloqueio institucional isolado das outras frentes |
| Controlador e canal | IFPE + canal da Controladoria | Confirmado | Aviso usa o canal oficial; publicação depende de aprovação registrada |
| Aprovador do aviso | Controladoria do IFPE | Alterado em 2026-12-13: responsável pelo projeto LabOn, com ressalva de que a Controladoria não se manifestou | Aviso e página declaram a condição; T002 passa a registrar a aprovação do responsável |
| Local do aviso | Rota pública `/privacidade` no app | Confirmado | Exige rota, allowlist no nginx e testes; a wiki aponta para ela |
| Alcance do fluxo | Até tasks e análise, sem execução | Confirmado | Nenhum código alterado neste ciclo |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/privacidade-e-lgpd/prd.md).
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

<a id="prd-protecao-de-api-e-proxy"></a>

## PRD: Proteção da API e do proxy

- Status: rascunho
- Responsável: não definido
- Atualizado em: 2026-11-15
- Validação de descoberta: dispensada-pelo-usuário

**Contexto e problema**

Cadastro, empréstimos, listagens e exportações precisam de limites proporcionais ao custo da operação. Na superfície publicada, as jornadas públicas precisam permanecer acessíveis e as ações internas precisam respeitar a política de acesso. Os resultados de sucesso e de erro devem seguir contratos previsíveis de cache, cabeçalhos e resposta ao cliente.

O contexto local está em `Program.cs`, `Caddyfile`, `infra/proxy/security-headers.caddy`, `UsuariosController.cs`, `EmprestimosController.cs`, `EmailController.cs`, `AuditoriaController.cs` e nas páginas `Home.tsx`. O tratamento da interface é contextualizado no [PRD de experiência de erros no frontend](../experiencia-erros-frontend/prd.md).

| Issue | Requisitos | Critérios |
| --- | --- | --- |
| [#473 — Limites, cotas e paginação](https://github.com/ifpebj-ti/lab-solos/issues/473) | RF-001, RF-002, RF-003, RNF-001 | CA-001, CA-002, CA-003, CA-004 |
| [#480 — Superfície pública](https://github.com/ifpebj-ti/lab-solos/issues/480) | RF-004, RF-005, RNF-002 | CA-005, CA-006, CA-007, CA-008 |
| [#481 — Cache e cabeçalhos](https://github.com/ifpebj-ti/lab-solos/issues/481) | RF-006, RF-007, RNF-002 | CA-007, CA-008, CA-009 |
| [#483 — Erros e validação da API](https://github.com/ifpebj-ti/lab-solos/issues/483) | RF-008, RF-009, RNF-003 | CA-010, CA-011, CA-012 |

**Objetivo e métricas de sucesso**

Conferir todas as operações do inventário revisado em perfis e ambientes aplicáveis. Os testes devem demonstrar que solicitações legítimas sob os limites seguem disponíveis, que resultados não excedem o teto da operação e que respostas representativas de sucesso, erro e ausência de sessão cumprem o contrato publicado.

**Usuários e jornadas**

- Visitante que acessa a página inicial, solicita cadastro ou usa a recuperação aprovada.
- Usuário autenticado que cadastra solicitações de empréstimo ou navega pelas listagens autorizadas.
- Administrador que consulta auditoria, exporta resultados e opera ferramentas reservadas.
- Responsável pela operação que consulta o estado de saúde do serviço e usa registros autorizados para diagnóstico.

**Escopo**

**Incluído**

- Frequência, volume, tamanho e paginação das operações previstas, com contrato público documentado.
- Inventário da API e do proxy, métricas e ações internas, dados iniciais públicos, recuperação legada, health e documentação interativa.
- Respostas para navegação SPA, recursos inexistentes, metadados, CORS, cache e cabeçalhos de segurança.
- Contrato de validação e falhas de domínio, incluindo datas, fuso, JSON inválido e codificação textual.

**Fora de escopo**

- Definição de papéis ou mudanças no limite de quantidade de itens por regra de estoque e empréstimos.
- Reformulação da política de recuperação vigente ou do conteúdo funcional das métricas existentes.

**Requisitos funcionais**

**RF-001 — Frequência e volume de operações**

Cadastro e criação de empréstimos devem respeitar limites documentados de frequência e volume, de acordo com o contexto da operação e o usuário quando identificado. O contrato indica o resultado no limite e quando a operação é recusada, sem criação parcial de registros atribuída à recusa.

**RF-002 — Paginação e teto de resultados**

Listagens, consultas de auditoria e exportações devem respeitar o teto de página documentado para cada operação e apresentar continuação ou tratamento da solicitação excedente conforme o contrato. As respostas preservam filtros e escopo de autorização nas páginas subsequentes.

**RF-003 — Validação de tamanho**

Campos textuais abrangidos e solicitações devem respeitar limites documentados. Entradas acima do tamanho aceito recebem status de erro de cliente e código público coerente com a causa.

**RF-004 — Recursos públicos e ações reservadas**

A superfície publicada só permite acesso anônimo às exceções revisadas. Métricas operacionais e envio genérico de e-mail exigem a autorização definida. A página inicial usa apenas os dados públicos aprovados. O inventário explicita o destino das rotas de recuperação legada e preserva a jornada vigente aprovada.

**RF-005 — Saúde, documentação e caminhos inexistentes**

A verificação de saúde retorna somente o estado mínimo necessário. A documentação técnica interativa está disponível em desenvolvimento. Na superfície publicada, o fallback mantém a navegação SPA legítima e caminhos inexistentes seguem o contrato por categoria, incluindo o erro de API em formato próprio.

**RF-006 — Cache no contrato da API**

Respostas da API apresentam `Cache-Control: no-store`, incluindo erros e chamadas sem sessão. Quando representações variam por propriedade da solicitação, `Vary` identifica os componentes previstos no contrato, incluindo origem onde a política CORS admite diferenciação.

**RF-007 — Cabeçalhos de segurança por superfície**

API e proxy aplicam os cabeçalhos exigidos no inventário, inclusive CSP e `Permissions-Policy` na superfície da API, e preservam os controles existentes nas respostas de sucesso e erro. Metadados públicos ficam limitados ao necessário ao contrato.

**RF-008 — Respostas públicas consistentes**

Falhas de entrada e de domínio, incluindo recurso ausente e conflito, retornam status `4xx` e código público conforme sua categoria. A resposta apresenta orientação utilizável pelo cliente. Os registros internos fornecem contexto autorizado de diagnóstico, com proteção dos dados tratados.

**RF-009 — Datas, formato e codificação**

Filtros respeitam a semântica documentada de datas civis e de instantes com fuso. JSON inválido segue o contrato de validação. Mensagens públicas com acentuação são legíveis na API e no frontend.

**Requisitos não funcionais**

**RNF-001 — Previsibilidade dos limites**

O contrato registra valores, unidades, janelas aplicáveis, tamanho de página e resposta de excesso. Para entradas na faixa permitida, a autorização, a conclusão da operação e as regras de negócio aplicáveis continuam testáveis de ponta a ponta.

**RNF-002 — Compatibilidade com as jornadas do navegador**

CORS e as proteções de navegador seguem a política existente por ambiente. A evidência cobre as respostas públicas da API e do proxy e as jornadas suportadas de navegação, autenticação e recuperação.

**RNF-003 — Privacidade e diagnóstico**

Respostas públicas omitem detalhes internos e dados de terceiros. A equipe autorizada consegue correlacionar o resultado público e a classe da falha com registros internos que protegem dados sensíveis. O frontend mostra o estado de erro em texto conforme o fluxo.

**Critérios de aceitação**

**CA-001 — Frequência e volume de cadastro e empréstimos (RF-001, RNF-001)**

- Dadas solicitações válidas de cadastro e empréstimo abaixo, no limite e acima dos valores aprovados
- Quando cada caso é avaliado na janela aplicável
- Então os casos permitidos seguem as validações de negócio e os excedentes recebem a resposta documentada, sem criação parcial causada pela recusa

**CA-002 — Página inicial, continuação e conjunto vazio (RF-002, RNF-001)**

- Dadas consultas e exportações autorizadas com mais resultados que o teto, e um filtro sem resultados
- Quando o usuário navega ou exporta os resultados segundo o contrato
- Então cada página respeita o teto, a continuação preserva filtros e autorização, e a busca sem resultados retorna estado vazio válido

**CA-003 — Página acima do teto (RF-002, RNF-001)**

- Dada a solicitação de uma página acima do teto da operação
- Quando a listagem ou a exportação é avaliada
- Então a resposta segue o tratamento documentado e nenhum resultado entregue excede o teto

**CA-004 — Tamanho de campo e de solicitação (RF-003, RNF-001)**

- Dadas entradas sintéticas válidas no limite e entradas acima do limite para campo textual e tamanho total
- Quando a API valida cada solicitação
- Então as entradas no limite seguem a jornada e as excedentes recebem erro de cliente com código público coerente

**CA-005 — Matriz de publicação (RF-004)**

- Dado o inventário de recursos públicos, métricas, envio de e-mail e recuperação vigente e legada
- Quando perfis anônimo, autorizado e sem permissão acessam as operações pelo ambiente de teste publicado
- Então apenas as exceções definidas permitem acesso anônimo, as ações reservadas seguem a autorização e a página inicial exibe somente os dados aprovados

**CA-006 — Saúde, documentação e fallback (RF-005)**

- Dados os ambientes de teste correspondentes a desenvolvimento e publicação, um endereço válido da SPA e caminhos inexistentes
- Quando os recursos são consultados
- Então health comunica o estado mínimo, a documentação interativa só aparece no contexto de desenvolvimento, a navegação válida abre a aplicação e cada caminho inexistente recebe a resposta do contrato de sua categoria

**CA-007 — Metadados e cabeçalhos na API e no proxy (RF-005, RF-007, RNF-002)**

- Dadas respostas representativas de sucesso e erro na API e na superfície do proxy
- Quando a equipe confere os cabeçalhos e metadados de resposta
- Então as respostas incluem as proteções previstas para cada superfície e os metadados ficam dentro do inventário público aprovado

**CA-008 — Jornadas de navegador e CORS (RF-004, RF-006, RF-007, RNF-002)**

- Dados os perfis de configuração de teste de desenvolvimento e publicação e as jornadas legítimas de navegador
- Quando a suíte valida navegação, autenticação, recuperação e origens permitidas ou vedadas
- Então cada jornada legítima segue disponível e cada caso de origem segue o contrato CORS existente, com `Vary` nas respostas que dependem da origem

**CA-009 — Cache em sucesso, erro e ausência de sessão (RF-006, RF-007)**

- Dadas respostas de API de sucesso, falha e acesso sem sessão
- Quando seus cabeçalhos são analisados
- Então cada resposta apresenta `Cache-Control: no-store` e o `Vary` previsto para as variações aplicáveis

**CA-010 — Validação e falhas de domínio (RF-008, RNF-003)**

- Dados casos sintéticos de entrada inválida, recurso ausente e conflito
- Quando as falhas chegam ao frontend
- Então cada caso apresenta o status `4xx`, o código público e a orientação definidos, sem detalhes internos

**CA-011 — Datas, JSON e caracteres (RF-009)**

- Dados filtros com datas civis, instantes equivalentes com fusos distintos, um caso de JSON inválido e mensagens acentuadas
- Quando a API processa as solicitações e a interface apresenta os resultados
- Então os filtros respeitam a semântica documentada, JSON inválido recebe o erro previsto e as mensagens mantêm a acentuação

**CA-012 — Evidência de diagnóstico (RF-008, RNF-003)**

- Dada uma falha sintética com resultado público
- Quando uma pessoa autorizada consulta os registros internos correspondentes
- Então consegue identificar a classe da falha e relacioná-la à operação, com omissão de detalhes sensíveis na resposta pública e de material de autenticação nos registros

**Estratégia de validação**

Automatizar testes de contrato e integração em ambiente controlado, com casos no limite e acima do limite, perfis autorizados e não autorizados, respostas da API e do proxy e jornadas de navegador. Registrar a matriz de publicação e os contratos de limites, paginação, cabeçalhos e erros revisados. As evidências usam registros e contas sintéticas.

**Dependências e riscos**

- A matriz de acesso vem de [Segurança de contas e sessões](../seguranca-de-contas-e-sessoes/prd.md). [Proteção de acesso, autenticação e frontend](../protecao-acesso-autenticacao/prd.md) embasa a política CORS, CSP e recuperação vigente.
- Os limites de transporte complementam as regras de quantidade em [Decisões e devoluções de empréstimos](../decisoes-e-devolucoes-de-emprestimos/prd.md). O teto de auditoria também se aplica a [Notificações e auditoria](../notificacoes-e-auditoria/prd.md).
- Mudanças de página, erros e cabeçalhos podem afetar consumidores legítimos, como a página inicial, as jornadas de recuperação e os relatórios. A revisão precisa identificar esses consumidores e suas dependências.

**Suposições**

- Suposição — O inventário pode partir dos consumidores e das rotas existentes no repositório. Exceções públicas e compatibilidade de consumidores legados ainda exigem revisão.

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#api-limites-e-auditoria).

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Dispensa do grilling | Consolidar os contratos solicitados pelas issues e as referências existentes | Dispensada pelo usuário | O inventário e os parâmetros ainda dependem de confirmação |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/protecao-de-api-e-proxy/prd.md).
---

<a id="prd-qualidade-critica-e-acessibilidade"></a>

## PRD: Cobertura crítica e acessibilidade

- Status: planejado
- Responsável: não definido
- Atualizado em: 2026-11-30
- Validação de descoberta: dispensada-pelo-usuário, que aprovou decisões e pediu para não receber perguntas.
- Fontes: [issue #518](https://github.com/ifpebj-ti/lab-solos/issues/518), [issue #522](https://github.com/ifpebj-ti/lab-solos/issues/522).

**Contexto e problema**

Os percentuais agregados de branches não demonstram o exercício dos fluxos críticos. Achados históricos Axe de contraste e nome acessível também não reprovam a suíte de design atual. Isso prejudica a avaliação de qualidade e a utilização das jornadas por pessoas com deficiência.

**Objetivo e métricas de sucesso**

Documentar e medir os componentes das seis jornadas principais, com pelo menos 90% de branches cobertos no recorte crítico de cada módulo, e demonstrar a situação dos achados históricos de acessibilidade nas jornadas avaliadas. Publicar contagens, origem da execução e resultados por componente; relatar separadamente o gate agregado já existente.

**Usuários e jornadas**

Equipe e avaliadores precisam acompanhar resultados reproduzíveis; pessoas nos perfis Administrador, Mentor e Mentorado utilizam acesso e cadastro, empréstimo e devolução, materiais e estoque, consulta e acompanhamento, equipe e turma, e conta e credenciais.

**Escopo**

**Incluído**

Inventariar arquivos de produção e testes relevantes aos seis fluxos, medir linha de base e resultado final, ampliar testes de comportamento, automatizar a detecção de regressões de contraste e nome acessível e documentar execução assistiva em móvel e desktop.

**Fora de escopo**

Garantir acessibilidade universal ou 90% em todo o repositório; substituir testes assistivos por verificação automatizada; alterar políticas de acesso ou dados de produção.

**Requisitos funcionais**

**RF-001 — Inventário rastreável**

Cada fluxo deve ligar componentes de frontend e backend, arquivos, testes e justificativa de inclusão ao relatório.

**RF-002 — Medição verificável**

Apresentar cobertura de branches e contagens por componente e módulo, com identidade da execução e linha de base, sem misturar o indicador com o gate agregado.

**RF-003 — Tratamento dos achados históricos**

Reproduzir os diagnósticos históricos de contraste e nome, registrar resultados, corrigir os problemas confirmados e detectar regressões automaticamente.

**RF-004 — Navegação assistiva**

Registrar telas, perfis, larguras, ordem de foco, diálogos e navegação por teclado e leitor de tela, distinguindo execução real de lacunas.

**Requisitos não funcionais**

**RNF-001 — Meta e integridade**

O recorte crítico de cada módulo deve alcançar 90% de branches, calculados pelas contagens exatas; medição ausente, vazia ou sem identidade não comprova a meta.

**RNF-002 — Segurança e transparência**

As evidências usam dados sintéticos e registram achados pendentes e sua gravidade, sem afirmar que passaram verificações não executadas.

**Critérios de aceitação**

**CA-001 — Inventário (RF-001)**

- Dado um dos seis fluxos, quando o avaliador consultar o inventário, então encontrará componentes, arquivos, testes e justificativas para ambos os módulos ou uma ausência justificada.

**CA-002 — Relatório (RF-002, RNF-001)**

- Dado um relatório de execução completa identificado por revisão e execução, quando consultar os componentes críticos, então verá branches cobertos e totais, resultado por componente e módulo, linha de base e resultado mínimo de 90% por módulo, além do gate agregado separado.

**CA-003 — Medição incompleta (RF-002, RNF-001)**

- Dado que falta uma medição, contagem válida ou identidade, quando o relatório for avaliado, então a meta não será declarada comprovada.

**CA-004 — Achados (RF-003, RNF-002)**

- Dado cada achado histórico de contraste ou nome, quando a superfície e estado correspondentes forem auditados em móvel e desktop, então haverá resultado reproduzível e correção ou evidência de resolução anterior; a regressão dos casos corrigidos falhará automaticamente.

**CA-005 — Acesso assistivo e limitações (RF-004, RNF-002)**

- Dado o relatório de jornadas, quando examinado, então identificará perfil, tela, tamanho, testes reais de teclado e leitor de tela, resultados e achados com gravidade; qualquer execução ausente aparecerá como pendente, não como aprovada.

**Estratégia de validação**

Testes automatizados de medição cobrem arquivos faltantes, contagens inválidas e resultados abaixo do limite; testes de comportamento cobrem decisões, falhas e permissões. Auditorias Axe e regressões executam nos estados e tamanhos documentados. Leitor de tela e teclado requerem observação real, com evidências sanitizadas.

**Dependências e riscos**

Dependência de navegador, ambiente de testes e leitor de tela funcional. Percentuais isolados não demonstram qualidade dos testes. Uma execução remota de CI e verificação humana não podem ser presumidas.

**Suposições**

Os seis fluxos indicados na issue #521 são referência inicial; o inventário deve justificar arquivos de responsabilidade compartilhada e exclusões. Os 90% aplicam-se separadamente a cada módulo, com contagens agregadas dos arquivos críticos distintos; esta interpretação evita que um módulo compense o outro.

**Perguntas abertas**

Nenhuma decisão de produto bloqueante identificada. A disponibilidade efetiva de leitor de tela e da CI será verificada durante a execução.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Descoberta interativa | Perguntar antes da especificação | Dispensada pelo pedido explícito de não perguntar; decisões aprovadas | Registrar hipóteses e evidências verificáveis. |
| Métrica | Branches por módulo, sem compensação | Autonomia delegada | Os totais críticos são reportados separados do gate de 70%. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/qualidade-critica-e-acessibilidade/prd.md).
---

<a id="prd-qualidade-e-releases-unidade-2"></a>

## PRD: Qualidade verificável, cobertura de 90% e higiene de releases

- Status: aprovado
- Issue: #557
- Responsável: Nathan
- Atualizado em: 2026-12-10
- Validação de descoberta: confirmada

**Contexto e problema**

Quatro pendências da Unidade 2 têm o mesmo domínio: a qualidade e a rastreabilidade que o repositório comprova a quem avalia.

- **Code Quality sem nota publicada (#556).** O workflow dinâmico de Code Quality e o CodeQL passam, e há 0 alertas abertos de code scanning e de Dependabot. Mesmo assim, não há evidência da nota "Good" ou superior. A API de métricas responde 404, e o README não tem badge de qualidade nem de vulnerabilidades.
- **Cobertura geral abaixo da meta (#557).** O gate geral exige 70% de branches por módulo (`check_coverage.py`, `MINIMUM_PERCENT = 70`). A medição de 04/12 (run 47318031126) é de 81,45% no backend (3121/3832) e 82,55% no frontend (3070/3719). Os componentes críticos já têm gate de 90%. A wiki (`Plano-de-Testes.md`) fala em meta de 80% e não menciona o gate de críticos.
- **Artefatos de build versionados (#561).** 159 arquivos de `backend/Tests/bin` e `obj` continuam versionados em `develop` e `main`. A remoção da #495 foi validada só localmente e nunca entrou em commit, e não há verificação na CI.
- **Releases históricas inconsistentes (#562).** A tag `1.0.1` não tem release, `v1.0.0` é um rascunho e há imagens órfãs no GHCR. A matriz de exceções da #491 existe apenas em `.codex/docs/specs/rastreabilidade-de-releases/evidencias/T004.md`, sem visibilidade pública.

**Objetivo e métricas de sucesso**

- Cobertura de branches de no mínimo 90% no frontend e no backend, com gate de 90% na CI ao fim do PRD.
- Nota de Code Quality igual ou superior a "Good", com evidência datada, e badges de qualidade e de vulnerabilidades no README.
- Zero arquivos de `bin/` ou `obj/` versionados, com uma verificação na CI que impede o retorno.
- Toda tag com release publicada ou exceção pública documentada, e nenhum rascunho de release antigo.

**Usuários e jornadas**

- **Avaliador:** abre o README e a wiki e confere qualidade, cobertura e releases sem precisar de acesso privilegiado.
- **Pessoa contribuidora:** recebe na CI o bloqueio quando a cobertura cai abaixo do gate ou quando versiona um artefato de build.
- **Equipe de release:** publica versões sem herdar inconsistências históricas sem explicação.

**Escopo**

**Incluído**

- Testes de comportamento novos nos módulos com menos cobertura de branches, até 90% nos dois módulos.
- Gate geral elevado em etapas até 90%, com o badge e a wiki alinhados.
- Evidência da nota de Code Quality e badges de qualidade e de vulnerabilidades.
- Remoção dos artefatos `bin` e `obj` do índice, regra de ignore na raiz e verificação na CI.
- Release histórica para a tag `1.0.1`, remoção do rascunho `v1.0.0` e publicação da matriz de exceções no CHANGELOG e na wiki.

**Fora de escopo**

- Apagar ou republicar imagens no GHCR (irreversível; apenas documentar).
- Excluir arquivos do cálculo de cobertura para inflar o número.
- Mudar o gate de 90% dos componentes críticos.
- Reescrever o histórico do Git.

**Requisitos funcionais**

**RF-001 — Cobertura geral de 90%**

A cobertura de branches medida na CI chega a pelo menos 90% em cada módulo (frontend e backend), com testes que verificam comportamento.

**RF-002 — Gate geral de 90%**

O gate geral da CI exige 90% de branches por módulo. O badge muda de cor com base no mesmo limiar, e a wiki documenta meta, gate e números.

**RF-003 — Evidência da nota de Code Quality**

Uma evidência versionada mostra a nota de Code Quality por categoria, com data, commit e origem, e fica referenciada no índice de evidências da Unidade 2.

**RF-004 — Badges de qualidade e vulnerabilidades**

O README exibe um badge de qualidade e um de vulnerabilidades, ambos ligados a uma fonte verificável.

**RF-005 — Sem artefatos de build versionados**

Nenhum arquivo em diretórios `bin/` ou `obj/` de projetos .NET está versionado, e a CI falha se algum for adicionado.

**RF-006 — Releases históricas consistentes**

Toda tag tem uma release publicada ou uma exceção pública. A tag `1.0.1` tem release histórica, o rascunho `v1.0.0` deixa de existir e a matriz de exceções aparece no CHANGELOG e na wiki.

**Requisitos não funcionais**

**RNF-001 — Integridade da medição**

Nenhum arquivo de código de produção é excluído do cálculo de cobertura, e nenhum teste é pulado, removido ou enfraquecido para atingir a meta.

**RNF-002 — Tempo de CI**

A CI não fica mais de 20% mais lenta, comparando a mediana de duração do `container-ci.yml` antes e depois.

**RNF-003 — Operações externas reversíveis**

Mudanças no GitHub (releases e rascunhos) só acontecem com autorização explícita na execução e são registradas com o estado anterior, para permitir restauração.

**Critérios de aceitação**

**CA-001 — Cobertura atingida (RF-001, RNF-001)**

- Dada a CI de um PR para `develop` ao fim do PRD
- Quando o job Coverage policy roda
- Então frontend e backend medem cada um ≥ 90% de branches, sem nova exclusão no `vite.config.ts` ou no `collect_backend_coverage.py`
- Falha observável: algum módulo abaixo de 90%, ou diff com exclusão nova de arquivo de produção

**CA-002 — Gate bloqueia regressão (RF-002)**

- Dado um relatório de cobertura com 89,99% de branches em um módulo
- Quando `check_coverage.py` roda
- Então o script sai com código 1 e indica o módulo abaixo do gate
- Falha observável: saída 0 com 89,99%

**CA-003 — Badge e wiki alinhados (RF-002)**

- Dado o push em `develop` com os dois módulos ≥ 90%
- Quando os badges são publicados e a wiki é consultada
- Então o badge fica verde só a partir de 90%, e o Plano de Testes informa gate e meta de 90% e o gate de críticos
- Falha observável: badge verde abaixo de 90%, ou wiki citando 70%/80%

**CA-004 — Evidência de Code Quality (RF-003)**

- Dado o painel de Code Quality do repositório
- Quando a evidência é registrada em `docs/entregas/unidade-2/`
- Então ela mostra nota ≥ "Good" por categoria, data e commit, e é citada em `validacao.md`
- Falha observável: evidência sem data ou commit, ou nota abaixo de "Good" sem issue de correção aberta

**CA-005 — Badges no README (RF-004)**

- Dado o README em `develop`
- Quando o avaliador clica nos badges de qualidade e de vulnerabilidades
- Então cada um abre a fonte correspondente (painel de qualidade e alertas de segurança)
- Falha observável: badge ausente, quebrado ou estático sem fonte

**CA-006 — Artefatos removidos (RF-005)**

- Dado `develop` após a entrega
- Quando se executa `git ls-files | grep -E '(^|/)(bin|obj)/'`
- Então não sai nenhuma linha, e build e testes do backend passam em checkout limpo
- Falha observável: qualquer arquivo listado

**CA-007 — CI impede retorno (RF-005)**

- Dado um PR que versiona um arquivo em `backend/Tests/bin/`
- Quando a CI roda
- Então a verificação de artefatos falha e cita o caminho
- Falha observável: CI verde com o artefato versionado

**CA-008 — Releases reconciliadas (RF-006, RNF-003)**

- Dada a lista de tags e releases do repositório
- Quando a reconciliação termina
- Então toda tag tem release publicada ou aparece na matriz de exceções pública, não há release em rascunho e o estado anterior está registrado em evidência
- Falha observável: tag sem release e fora da matriz, ou rascunho `v1.0.0` ainda presente

**CA-009 — Duração da CI preservada (RNF-002)**

- Dada a mediana de duração do `container-ci.yml` nos 10 últimos runs de PR antes do PRD
- Quando ela é comparada com os 10 primeiros runs após a entrega
- Então o aumento é de no máximo 20%
- Falha observável: mediana mais de 20% maior sem justificativa aprovada

**Estratégia de validação**

- Testes unitários dos scripts Python de gate e verificação (`.github/scripts/tests`).
- Testes novos de comportamento em xUnit e Vitest para subir a cobertura.
- Execução da CI em PR com os relatórios de cobertura.
- Verificação manual registrada do painel de Code Quality.
- Comandos `gh release list` e `gh api .../tags` antes e depois da reconciliação.

**Dependências e riscos**

- **Risco alto de esforço:** são cerca de 330 branches a cobrir no backend e 280 no frontend. Mitigação: um ranking por arquivo a partir do relatório HTML orienta tarefas por módulo, e o gate sobe em etapas (80% → 85% → 90%).
- A nota de Code Quality só é visível na interface do GitHub. A captura é manual, feita por alguém com acesso ao painel.
- Gate de 90% pode travar PRs de outras frentes durante a transição. Por isso, o gate final só sobe depois que a medição em `develop` já passou de 90%.
- A tarefa de releases depende de autorização explícita para mutações no GitHub.

**Suposições**

- O painel de Code Quality do GitHub mostra uma nota por categoria acessível aos mantenedores.
- Shields.io consegue gerar um badge de vulnerabilidades a partir de uma fonte pública, ou é gerado um badge estático no ramo `coverage` com o valor atualizado pela CI.

**Perguntas abertas**

Nenhuma bloqueante.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Agrupamento | Um PRD para #556, #557, #561 e #562 | Confirmado | Uma frente de qualidade e higiene |
| Meta e gate de cobertura | Gate 80% já, meta 90% | Gate de 90% ao fim do PRD | Gate sobe em etapas e chega a 90%; mais testes necessários |
| Legado de releases | Corrigir o que é reversível | Confirmado | Release 1.0.1, remoção do rascunho, exceções públicas; GHCR só documentado |
| Issue principal | #557 (maior esforço) | Registrado | Demais issues em Dependências; tarefas citam a issue específica |

Issues relacionadas: #556, #561, #562.

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/qualidade-e-releases-unidade-2/prd.md).
---

<a id="prd-rastreabilidade-de-releases"></a>

## PRD — Rastreabilidade de releases

- **Status** rascunho
- **Responsável** a definir
- **Atualizado em** 2026-11-15
- **Validação de descoberta** dispensada pelo usuário

**Contexto e problema**

As releases 2.7.3, 2.7.4 e 2.7.5 foram publicadas, mas o changelog consultado termina em 2.7.2 e inclui entregas já publicadas sob “Não publicado”. A auditoria também apontou divergências históricas entre tags Git, GitHub Releases e imagens do frontend e do backend no GHCR. A esteira atual já resolve a versão e confere manifestos das duas imagens, oferecendo uma base para verificar a consistência de cada entrega. [Changelog #488](https://github.com/ifpebj-ti/lab-solos/issues/488) · [Inventário histórico #491](https://github.com/ifpebj-ti/lab-solos/issues/491)

| Release oficial | Data de publicação em UTC |
| --- | --- |
| [2.7.3](https://github.com/ifpebj-ti/lab-solos/releases/tag/2.7.3) | 2026-09-29 |
| [2.7.4](https://github.com/ifpebj-ti/lab-solos/releases/tag/2.7.4) | 2026-10-14 |
| [2.7.5](https://github.com/ifpebj-ti/lab-solos/releases/tag/2.7.5) | 2026-11-10 |

**Objetivo e métricas de sucesso**

- Documentar as três versões recentes no changelog com data oficial e referência às entregas efetivamente publicadas.
- Dar tratamento verificável a cada lacuna identificada nas versões históricas em escopo.
- Fazer a esteira detectar entrada de changelog faltante e inconsistências entre tag, release e imagens de novas versões.

**Usuários e jornadas**

- A pessoa mantenedora prepara uma publicação, confirma a entrada da versão no changelog e usa o resultado da esteira para corrigir divergências.
- A equipe de operação parte do número de versão e confirma a tag, a release e as referências de imagem de cada módulo.
- O avaliador relaciona uma entrega aos PRs e issues correspondentes e consulta a justificativa das exceções históricas.

**Escopo**

**Incluído**

- Reconciliar o `CHANGELOG.md` para 2.7.3, 2.7.4 e 2.7.5 com as datas, notas e links oficiais e com os PRs e issues relacionados.
- Inventariar, no mínimo, `v1.0.0`, `1.0.1`, `2.0.0` a `2.0.3` e `2.1.0` nos canais de publicação, registrando prefixos, ausências, evidências e tratamento.
- Verificar, nas novas publicações, a entrada do changelog e a correspondência de tag Git, GitHub Release e imagens dos dois módulos no GHCR.

**Fora de escopo**

- Alterar o esquema atual de versionamento ou reescrever tags e imagens históricas em massa.
- Reconstituir artefatos históricos sem origem verificável.
- Mudar o processo de implantação ou o versionamento funcional do produto.

**Requisitos funcionais**

**RF-001 — Atualizar o histórico recente do changelog**

O changelog deve conter uma entrada para cada versão 2.7.3, 2.7.4 e 2.7.5 com data, link oficial e descrição rastreável às notas, diferenças entre versões, PRs ou issues relevantes. Deve mover de “Não publicado” os itens atribuídos a essas versões e conservar ali as mudanças cuja publicação ainda não foi comprovada. As referências para a conferência incluem os PRs #443 e #458. [#488](https://github.com/ifpebj-ti/lab-solos/issues/488) · [PR #443](https://github.com/ifpebj-ti/lab-solos/pull/443) · [PR #458](https://github.com/ifpebj-ti/lab-solos/pull/458)

**RF-002 — Inventariar publicações históricas**

A equipe deve poder consultar, por versão em escopo, a tag Git, a GitHub Release e a imagem publicada de cada módulo no GHCR, com a referência original de cada canal e o digest das imagens quando disponível. O inventário deve informar a regra de associação de versões com e sem o prefixo `v` e tornar ambiguidades visíveis. [#491](https://github.com/ifpebj-ti/lab-solos/issues/491)

**RF-003 — Tratar cada lacuna histórica**

Cada divergência ou lacuna deve resultar em correção validada com evidências ou em exceção documentada com justificativa. O registro deve discriminar ausência confirmada, divergência de referência e informação que não pôde ser verificada. [#491](https://github.com/ifpebj-ti/lab-solos/issues/491)

**RF-004 — Detectar entrada de changelog faltante**

Para uma nova publicação, a esteira deve verificar se a versão selecionada tem uma entrada própria no changelog da revisão que será publicada. Se a entrada estiver ausente, o resultado deve identificar a versão em falta e impedir a conclusão da publicação. [#488](https://github.com/ifpebj-ti/lab-solos/issues/488)

**RF-005 — Conferir os canais de cada nova publicação**

A esteira deve verificar se a tag Git, a GitHub Release e as imagens de frontend e backend correspondem à versão publicada, inclusive em reexecuções. Se houver lacuna ou conflito, o resultado deve identificar a versão e o artefato afetado e impedir a confirmação de publicação consistente. [#491](https://github.com/ifpebj-ti/lab-solos/issues/491)

**Requisitos não funcionais**

**RNF-001 — Permitir a conferência independente**

O inventário deve registrar a data de consulta e referências que permitam repetir a conferência nos canais de publicação. Quando disponível, o digest deve acompanhar o nome ou a tag da imagem para identificar o conteúdo consultado. [#491](https://github.com/ifpebj-ti/lab-solos/issues/491)

**RNF-002 — Preservar a integridade das publicações existentes**

Reexecutar a publicação deve manter as referências de uma versão já publicada de forma consistente. Uma divergência de versão, origem ou digest deve ser diagnosticada sem sobrescrever uma referência publicada. [#488](https://github.com/ifpebj-ti/lab-solos/issues/488) · [#491](https://github.com/ifpebj-ti/lab-solos/issues/491)

**Critérios de aceitação**

**CA-001 — Histórico recente conciliado (RF-001)**

- **Dado** que as três releases e o conteúdo de “Não publicado” estão disponíveis para comparação
- **Quando** a pessoa revisora confere as entradas resultantes com as fontes oficiais e os PRs de origem
- **Então** encontra uma seção por versão, com a data e o link oficial, e verifica que cada entrega comprovadamente publicada consta na sua versão e saiu de “Não publicado”.

**CA-002 — Matriz histórica navegável (RF-002, RNF-001)**

- **Dado** que as versões históricas em escopo incluem referências com e sem o prefixo `v`
- **Quando** a pessoa revisora consulta a matriz e repete uma amostra das consultas
- **Então** encontra data, tag Git, release e referência de cada imagem por versão, com digest quando disponível, prefixos originais e indicação das associações ambíguas.

**CA-003 — Divergência histórica registrada (RF-003, RNF-001)**

- **Dado** que uma versão apresenta artefato ausente, conflito ou referência não verificável
- **Quando** a pessoa mantenedora revisa a situação registrada
- **Então** encontra a correção já validada ou a exceção justificada, com evidência da condição disponível e a distinção entre ausência e impossibilidade de verificação.

**CA-004 — Verificação da entrada antes da publicação (RF-004)**

- **Dado** que uma simulação de publicação tem a entrada da versão selecionada e outra tem apenas a seção “Não publicado” ou uma entrada de versão diferente
- **Quando** a esteira avalia o changelog da revisão selecionada
- **Então** a primeira simulação passa nessa verificação e a segunda falha informando a versão para a qual falta uma entrada.

**CA-005 — Consistência dos quatro artefatos (RF-005, RNF-002)**

- **Dado** que uma versão de teste tem tag, release e as duas imagens correspondentes, e outra simulação tem uma imagem ausente ou que aponta para o conteúdo incorreto
- **Quando** a esteira valida os artefatos da publicação
- **Então** confirma a versão completa e sinaliza a inconsistência da outra simulação com referência ao artefato afetado, mantendo as referências já publicadas.

**CA-006 — Reexecução de versão publicada (RF-005, RNF-002)**

- **Dado** que uma versão de teste já foi publicada com referências válidas
- **Quando** a esteira é reexecutada para a mesma revisão e, em outro caso, para uma revisão conflitante
- **Então** confirma a consistência no primeiro caso, aponta o conflito no segundo e preserva as referências publicadas.

**Estratégia de validação**

- Comparar manualmente as três entradas do changelog com as notas oficiais, as diferenças entre tags e os PRs correspondentes. Conferir também os itens preservados em “Não publicado”.
- Consultar Git, GitHub Releases e manifestos do GHCR e registrar as evidências da matriz. Revisar todas as lacunas identificadas antes do aceite.
- Automatizar ensaios em ambiente de teste para entrada ausente, referência inconsistente e reexecução. Guardar resultados identificando versão, revisão e condição conferida.

**Dependências e riscos**

- A consulta histórica depende de acesso às referências Git, GitHub Releases e GHCR. Uma falha de permissão pode deixar a disponibilidade de um artefato inconclusiva.
- O workflow `.github/workflows/container-release.yml` resolve uma versão a partir do fluxo de promoção ou de uma publicação manual. A entrada do changelog deve corresponder à versão que ele efetivamente verifica.
- Referências com e sem `v` podem identificar publicações diferentes. A associação precisa de evidência do canal de origem.

**Suposições**

- Suposição — As versões enumeradas em #491 compõem o recorte histórico mínimo. Divergências adicionais encontradas durante o inventário podem ser apontadas para triagem.

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#cobertura-análise-defensiva-e-releases). A conferência histórica depende de fontes remotas, autoridade efetiva de release e destino do inventário.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Validação de descoberta | Usar as issues e as fontes oficiais de publicação como referência | Grilling dispensado pelo usuário | O tratamento específico das lacunas permanece aberto |
| Histórico recente e lacunas antigas | Conferir as publicações recentes e registrar evidências e tratamento das lacunas antigas | Escopo registrado em #488 e #491 | Cada frente tem critérios de aceite próprios e compartilha a validação das novas publicações |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/rastreabilidade-de-releases/prd.md).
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

<a id="prd-retomada-de-release"></a>

## PRD: Preparação e retomada de releases

- Status: pronto para planejamento
- Responsável: não definido
- Atualizado em: 2026-11-30
- Validação de descoberta: dispensada pelo usuário, que autorizou decisões e pediu que não fossem feitas perguntas.
- Origem: [issue #523](https://github.com/ifpebj-ti/lab-solos/issues/523)

**Contexto e problema**

A release 2.8.1 e sua tag estão publicadas, mas a execução [46497768142](https://github.com/ifpebj-ti/lab-solos/actions/runs/46497768142) falhou na finalização e sua retomada não encontrou a intenção esperada. Preparar manualmente a seção versionada pode provocar divergências e deixa a recuperação sem comprovação.

**Objetivo e métricas de sucesso**

Comprovar uma publicação completa em que changelog, tag, release e imagens pertençam à mesma revisão e demonstrar uma retomada após falha sem duplicação ou regravação de tags. Sucesso exige evidência de uma execução de publicação e de uma retomada controlada, além dos testes de contrato verdes. Não se presume uma execução bem-sucedida antes de observá-la.

**Usuários e jornadas**

A pessoa responsável pela release prepara conteúdo revisável, executa a publicação e consulta seu resultado; em falha, consulta a causa e retoma somente com identidade e evidências consistentes.

**Escopo**

**Incluído**

Diagnóstico das duas tentativas, preparação automatizada e revisável da seção de changelog, retomada segura, testes e instruções operacionais. Comprovação de identidade entre os canais e registro das evidências.

**Fora de escopo**

Reescrever histórico, movimentar tags existentes, reconstruir releases históricas ou mudar as regras de versionamento. Criar conteúdo de negócio ou declarar revisão humana sem que tenha ocorrido.

**Requisitos funcionais**

**RF-001 — Preparar conteúdo**

Preparar a seção da versão a partir do conteúdo não publicado, preservando texto e ligações para issues e PRs e permitindo revisão humana antes de integrar a revisão destinada à publicação.

**RF-002 — Publicar coerentemente**

A publicação só pode concluir quando versão e revisão do changelog, tag, release e imagens forem verificáveis e coerentes.

**RF-003 — Retomar com segurança**

Após interrupção, recuperar a intenção e provas correspondentes; reutilizar o que já estiver consistente e interromper diante de ausência, conflito ou identidade não verificável, sem regravar tags.

**RF-004 — Diagnóstico e operação**

Registrar causas observáveis, passos de primeira execução e retomada, e evidências sanitizadas para que a pessoa operadora possa identificar e resolver falhas.

**Requisitos não funcionais**

**RNF-001 — Integridade e autorização**

Não publicar quando identidade, prova ou autorização necessárias não forem verificáveis; não divulgar segredos nos registros.

**RNF-002 — Reprodutibilidade**

Os contratos relevantes devem ter testes automatizados executáveis antes do merge e documentação dos comandos e cenários.

**Critérios de aceitação**

**CA-001 — Preparação revisável (RF-001)**

- Dado conteúdo não publicado com referências a issues e PRs, quando a seção de uma versão válida é preparada, então o conteúdo e suas referências são preservados, a versão e data ficam identificadas e o resultado pode ser revisado antes da integração.

**CA-002 — Entrada inválida (RF-001, RNF-001)**

- Dado conteúdo ausente, versão inválida ou seção conflitante, quando a preparação é solicitada, então ela falha com diagnóstico e sem sobrescrever conteúdo.

**CA-003 — Publicação rastreável (RF-002, RNF-001)**

- Dada uma revisão aprovada e autorização válida, quando a publicação termina, então a evidência identifica versão, revisão, changelog, tag, release e imagens coerentes.

**CA-004 — Retomada idempotente (RF-003, RNF-001)**

- Dada falha após publicação parcial, quando a execução é retomada com prova correspondente, então apenas operações faltantes e seguras são realizadas e nenhuma tag existente é regravada.

**CA-005 — Retomada insegura (RF-003, RNF-001)**

- Dada prova ausente, conflitante, expirada ou autorização insuficiente, quando há tentativa de retomada, então ela termina com diagnóstico, sem publicação não verificável.

**CA-006 — Diagnóstico reproduzível (RF-004, RNF-002)**

- Dadas as tentativas de 2.8.1 e os cenários controlados, quando a pessoa operadora consulta o registro, então encontra os resultados observados, suas limitações e instruções testáveis para primeira execução e retomada sem segredos.

**CA-007 — Proteção pré-merge (RNF-002)**

- Dada uma alteração nos contratos de release, quando a CI de PR executa, então os testes de preparação e recuperação são executados e reportados.

**Estratégia de validação**

Testes automatizados verificam entradas inválidas, preservação, conflitos, retomada parcial e repetida. Uma execução controlada em ambiente autorizado fornece identificadores, versão, SHA, digests e resultado de retomada. Evidência simulada é identificada como tal e não substitui a execução real.

**Dependências e riscos**

GitHub Actions, permissões de publicação, GHCR e conteúdo revisado são necessários. Estados externos podem mudar entre observação e escrita; provas e verificações devem ser mantidas até o encerramento. Dados de produção não são necessários.

**Suposições**

A seção “Não publicado” contém entradas preparadas por contribuidores e sua revisão ocorre no PR de preparação; a seção de versão deve fazer parte do commit efetivamente publicado. A release real de validação depende de uma versão apropriada e do fluxo de integração para main.

**Perguntas abertas**

Nenhuma decisão de produto bloqueante. Disponibilidade de ambiente isolado e execução real devem ser verificadas; sua ausência bloqueia somente o aceite que exige evidência real.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Consulta interativa | Registrar alternativas e hipóteses | Dispensada pelo usuário | Decisões práticas tomadas autonomamente, sem atribuir validação humana inexistente. |
| Conteúdo | Preparar em PR revisável antes do commit publicado | Autorização geral do usuário | Sem alterar o SHA após publicação ou simular revisão. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/retomada-de-release/prd.md).
---

<a id="prd-seguranca-de-contas-e-sessoes"></a>

## PRD: Segurança de contas e sessões

- Status: rascunho
- Responsável: não definido
- Atualizado em: 2026-11-15
- Validação de descoberta: dispensada-pelo-usuário

**Contexto e problema**

Cadastro, filas de aprovação e decisões precisam aplicar a mesma política de tipo de conta, papel, estado e vínculo. As respostas públicas de cadastro precisam orientar a correção sem divulgar informações de terceiros. No navegador, o produto precisa demonstrar quando uma sessão perde acesso. A troca de e-mail afeta a identificação e a recuperação da conta, com impacto para o titular e para o administrador que atua sobre outro perfil.

O cadastro, as filas e as decisões estão representados em `UsuariosController.cs`, `UsuarioService.cs`, `Register.tsx` e `RegistrationRequests.tsx`. O acesso, a sessão e a edição de perfil têm contexto em `Program.cs`, `AuthController.cs`, `UserProfileUpdateService.cs` e `ProfileContactForm.tsx`.

| Issue | Requisitos | Critérios |
| --- | --- | --- |
| [#469 — Papéis e aprovação de contas](https://github.com/ifpebj-ti/lab-solos/issues/469) | RF-001, RF-002, RF-003 | CA-001, CA-002, CA-003, CA-004 |
| [#479 — Respostas públicas de cadastro](https://github.com/ifpebj-ti/lab-solos/issues/479) | RF-004, RNF-001 | CA-001, CA-005 |
| [#482 — Encerramento e proteção de sessão](https://github.com/ifpebj-ti/lab-solos/issues/482) | RF-005, RF-006, RNF-001 | CA-006, CA-007, CA-008 |
| [#484 — Autorização por padrão](https://github.com/ifpebj-ti/lab-solos/issues/484) | RF-007, RNF-002 | CA-009, CA-010 |
| [#485 — Proteção de alterações de e-mail](https://github.com/ifpebj-ti/lab-solos/issues/485) | RF-008, RF-009, RNF-001 | CA-011, CA-012, CA-013 |

**Objetivo e métricas de sucesso**

Validar todos os casos da matriz aprovada de tipo, papel, vínculo, estado, ação e perfil. As evidências devem demonstrar consistência entre fila e decisão, recusa de sessões encerradas ou expiradas e, para cada troca de e-mail concluída na suíte, a trilha da mudança e os avisos nos dois endereços de teste.

**Usuários e jornadas**

- Pessoa que solicita cadastro público e acompanha o estado inicial da conta.
- Mentor ou administrador que analisa solicitações dentro da própria autoridade.
- Titular que inicia ou encerra uma sessão, altera a senha ou confirma a troca do próprio e-mail.
- Administrador autorizado a conceder privilégios ou gerir endereços de terceiros, com registro auditável.

**Escopo**

**Incluído**

- Política de cadastro, elegibilidade da fila e decisão, coerência dos dados da conta e concessão administrativa auditada.
- Contrato neutro para vínculo e unicidade no cadastro público.
- Logout com revogação no servidor, expiração, renovação, proteção do navegador e limites na troca de senha.
- Matriz de rotas, exceções públicas, revisão das políticas efetivas e compatibilidade da autenticação com .NET 8.
- Alteração própria e administrativa de e-mail, avisos, auditoria e carência do endereço substituído.

**Fora de escopo**

- MFA, SSO, painel geral de sessões e reformulação da recuperação de senha.
- Conciliação de contas já existentes, tratada no [PRD de conciliação operacional](../conciliacao-operacional/prd.md).

**Requisitos funcionais**

**RF-001 — Cadastro conforme a política de contas**

O cadastro público aceita os papéis Mentor e Mentorado, ambos do tipo Acadêmico e com estado inicial Pendente. Mentor dispensa responsável. Mentorado precisa indicar um Mentor ou Administrador habilitado como responsável. O servidor deriva o papel e o estado inicial segundo essa política, valida o vínculo exigido e preserva a coerência do registro.

**RF-002 — Elegibilidade comum à fila e à decisão**

Listagem, aprovação e rejeição devem aplicar a mesma regra de elegibilidade para o papel, a autoridade do aprovador, o vínculo e o estado atual da solicitação. A fila apresenta tipo e papel efetivo de cada solicitação disponível para decisão. Se a elegibilidade mudar antes da decisão, a decisão deve ser recusada e o estado atual, preservado.

Administrador habilitado pode decidir solicitações de Mentor e Mentorado. Mentor habilitado pode decidir solicitações de seus mentorados vinculados. Aprovar habilita a conta. Rejeitar desabilita a conta.

**RF-003 — Concessão administrativa com autoria**

A concessão de privilégio administrativo deve ocorrer em fluxo autenticado e auditado por outro Administrador habilitado. O evento de auditoria deve permitir identificar ator, conta afetada e privilégio concedido.

**RF-004 — Resposta pública neutra**

Falhas equivalentes na verificação do responsável retornam o mesmo status, código e mensagem pública. Conflitos de unicidade retornam orientação genérica, de acordo com o contrato público. Falhas de vínculo ou unicidade preservam os registros existentes, e cadastros válidos seguem a jornada prevista.

O cadastro mantém os campos atuais e a resposta de sucesso `201`. Se o formulário anterior enviar um responsável no cadastro de Mentor, o servidor aceita o campo e descarta o valor. Preservar contas existentes e encaminhar divergências de tipo, papel ou vínculo para revisão administrativa na conciliação.

**RF-005 — Ciclo de sessão verificável**

O logout encerra a sessão no servidor e na interface. A sessão encerrada ou expirada perde acesso a operações autenticadas e à renovação. O produto documenta as condições de duração e renovação e informa a necessidade de nova autenticação quando aplicável. Troca ou redefinição de senha segue a revogação global já prevista.

**RF-006 — Proteção das operações no navegador**

A autenticação do navegador usa cookie com `HttpOnly`, `Secure` e política `SameSite` explícita. Operações autenticadas que alteram estado exigem a proteção contra CSRF definida para a jornada. A alteração de senha respeita o limite de tentativas documentado e apresenta resposta de limitação compreensível.

**RF-007 — Autorização por padrão**

Rotas são protegidas por padrão. A matriz revisada indica exceções públicas, requisitos por perfil e restrições de sessão. Toda política declarada deve ter seu uso efetivo ou a decisão sobre política sem uso registrada. A matriz de acesso é referência para a publicação por meio do proxy.

**RF-008 — Autorização da troca de e-mail**

A alteração pelo titular exige a confirmação da senha atual já prevista. A alteração administrativa exige permissão e a confirmação definida para esse fluxo. O endereço de recuperação acompanha a alteração efetivada. Falha de autorização, confirmação ou validação preserva o endereço anterior.

**RF-009 — Avisos, auditoria e carência do endereço anterior**

Uma troca efetivada gera avisos para os endereços anterior e novo e um evento de auditoria da alteração. O endereço substituído obedece à regra de carência documentada, inclusive quando se torna novamente elegível conforme a política aprovada.

**Requisitos não funcionais**

**RNF-001 — Privacidade e comunicação de estados**

Respostas públicas e evidências sanitizadas devem omitir informações de terceiros e material de autenticação. A interface identifica falha de validação, limitação ou necessidade de reautenticação com mensagem textual utilizável.

**RNF-002 — Compatibilidade da autenticação**

O conjunto de dependências de autenticação deve ser compatível com .NET 8. Emissão e validação de sessão devem usar uma configuração coerente, inclusive quanto à codificação da chave. A CI deve cobrir os contratos de autenticação e autorização previstos na matriz.

**Critérios de aceitação**

**CA-001 — Cadastro público válido (RF-001, RF-004)**

- Dado um tipo de conta público e um vínculo válido quando exigido
- Quando a pessoa conclui o cadastro
- Então a conta é criada com tipo, papel e estado inicial coerentes com a matriz aprovada

**CA-002 — Cadastro fora da política (RF-001, RF-003)**

- Dada uma solicitação de cadastro incompatível com a política pública de tipo, vínculo ou papel
- Quando o servidor avalia a solicitação
- Então o cadastro é recusado conforme o contrato e nenhuma conta ou concessão incompatível é criada

**CA-003 — Fila e decisão coerentes (RF-002)**

- Dados um aprovador, solicitações elegíveis, inelegíveis e uma solicitação cuja elegibilidade muda antes da decisão
- Quando a fila é aberta e as decisões são avaliadas
- Então a fila mostra tipo e papel efetivo apenas das elegíveis, um aprovador sem elegíveis recebe lista vazia, e cada decisão só altera o estado se a solicitação permanecer elegível para aquele aprovador

**CA-004 — Privilégio administrativo auditável (RF-003)**

- Dadas uma operação administrativa permitida e uma operação equivalente sem autoridade
- Quando as duas concessões são avaliadas
- Então apenas a permitida altera o papel e produz evento de concessão com ator, conta afetada e privilégio

**CA-005 — Falhas públicas equivalentes (RF-004, RNF-001)**

- Dados casos sintéticos equivalentes de vínculo inválido e de conflito de unicidade
- Quando cada solicitação é validada
- Então os resultados de cada classe têm o mesmo status, código e mensagem pública, sem dados de terceiros ou alteração de registros

**CA-006 — Encerramento, expiração e renovação (RF-005)**

- Dadas sessões ativa, elegível para renovação, encerrada e expirada
- Quando cada sessão acessa uma operação autenticada ou solicita renovação
- Então o resultado segue a regra publicada, sessões encerradas ou expiradas são recusadas pelo servidor e a interface pede nova autenticação quando necessário

**CA-007 — Sessão e alteração de estado no navegador (RF-006, RNF-001)**

- Dado um navegador autenticado no ambiente de teste
- Quando a sessão é estabelecida e são exercitados os cenários com e sem a proteção CSRF exigida
- Então o cookie apresenta as proteções especificadas e somente o cenário que satisfaz as verificações pode alterar o estado

**CA-008 — Limite de tentativas de alteração de senha (RF-005, RF-006, RNF-001)**

- Dadas tentativas sintéticas abaixo e acima do limite e uma alteração autorizada na janela permitida
- Quando a troca de senha é avaliada
- Então a limitação é comunicada sem modificação de senha e a troca concluída exige nova autenticação das sessões anteriores

**CA-009 — Matriz de rotas e papéis (RF-007)**

- Dadas as rotas inventariadas, incluindo uma rota protegida e uma exceção pública
- Quando a matriz aplica perfis anônimo, autorizado, sem permissão e com sessão restrita quando pertinente
- Então os resultados correspondem à matriz e a revisão documenta o uso ou a decisão sobre cada política declarada

**CA-010 — Compatibilidade de autenticação (RNF-002)**

- Dado o conjunto de dependências e a configuração de autenticação para .NET 8
- Quando a CI valida autenticação e autorização
- Então a sessão emitida no ambiente de teste é reconhecida pela validação e os casos de sessão inválida ou de acesso indevido são recusados

**CA-011 — Troca própria e administrativa de e-mail (RF-008, RNF-001)**

- Dados casos de troca própria e administrativa com e sem as autorizações e confirmações exigidas
- Quando as solicitações são avaliadas
- Então somente os casos válidos alteram o endereço de recuperação e as falhas informam o estado sem expor material de reautenticação

**CA-012 — Comunicação ao titular (RF-009, RNF-001)**

- Dada uma alteração de endereço efetivada com caixas de e-mail de teste
- Quando o resultado da troca e o histórico são conferidos
- Então os dois endereços recebem aviso e o evento identifica a alteração e sua autoria sem material de autenticação

**CA-013 — Carência de endereço (RF-009)**

- Dado um endereço substituído e os limites documentados de carência
- Quando se avalia seu novo uso durante e após o período
- Então cada resultado segue a elegibilidade aprovada, preservando as demais validações de unicidade e vínculo

**Estratégia de validação**

Automatizar as matrizes de cadastro, decisão e autorização, as transições de sessão, as respostas equivalentes e os limites. Validar o comportamento de navegador e o fluxo de e-mail em ambiente controlado com contas, sessões e caixas de teste. Registrar a matriz executada, os resultados sanitizados e as políticas aprovadas de sessão, de e-mail e de exceções públicas.

**Dependências e riscos**

- [Proteção de acesso, autenticação e frontend](../protecao-acesso-autenticacao/prd.md) é referência para autorização por recurso, recuperação vigente, limitação de login, CORS e reautenticação do titular na troca de e-mail.
- [Ciclo de vida de autenticação e credenciais](../ciclo-vida-autenticacao-credenciais/prd.md) define troca obrigatória, política de senha e revogação global após troca ou redefinição. [Cadastro e contratos de dados de usuário](../contratos-dados-usuario/prd.md) orienta a compatibilidade do cadastro.
- Alinhar as exceções com [Proteção da API e do proxy](../protecao-de-api-e-proxy/prd.md) e a autoria dos eventos com [Notificações e auditoria](../notificacoes-e-auditoria/prd.md).
- A revisão de papéis deve observar a regra de manter ao menos um administrador habilitado, especificada em [Integridade de produtos, lotes e histórico de saída](../integridade-de-produtos-e-lotes/prd.md).
- Divergências em contas existentes podem afetar a aprovação e a continuidade administrativa. A definição de tratamento de sessões anteriores e falhas de entrega afeta a transição para o novo ciclo.

**Decisões complementares**

As escolhas desta etapa constam no [registro local de decisões](../decisoes-de-planejamento.md#contas-e-publicação).

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
| --- | --- | --- | --- |
| Dispensa do grilling | Usar as issues e o contexto versionado como base | Dispensada pelo usuário | Matrizes e parâmetros pendentes de confirmação constam nas perguntas abertas |
| Cadastro, aprovação e concessão (#469) | Usar a matriz de papéis, vínculo e autoridade de RF-001 a RF-003 | Aprovada pelo usuário | O cadastro de Mentor passa a dispensar responsável. |
| Contrato público de cadastro (#469, #479) | Preservar compatibilidade e contas existentes, com respostas públicas uniformes por classe | Aprovado pelo usuário conforme RF-004 e o [contrato técnico](./techspec.md#contrato-público-de-cadastro-aprovado) | Libera a implementação da matriz e das respostas públicas. |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/seguranca-de-contas-e-sessoes/prd.md).
---

<a id="prd-selecao-datas-site"></a>

## PRD: Padronizar a seleção de datas civis no site

- Status: rascunho
- Responsável: a definir
- Atualizado em: 2026-11-25
- Validação de descoberta: dispensada-pelo-usuário

**Contexto e problema**

A issue [#508 — Padronizar todos os campos de seleção de data do site conforme Químicos](https://github.com/ifpebj-ti/lab-solos/issues/508) registra que **Adicionar > Químicos** já oferece digitação em `dd/mm/aaaa` e um calendário com acesso direto a ano e mês. Em **Adicionar > Outros**, a data é escolhida pelo botão “Selecione uma data”. A edição de produtos e os filtros de auditoria usam campos de data cuja apresentação varia com o navegador.

Essas diferenças dificultam o preenchimento, especialmente para anos distantes, e podem apresentar o formato de modo inconsistente. A necessidade abrange os campos ativos de data civil de todo o site, não apenas o cadastro de produtos.

Evidências de contexto no frontend: `FormQuimicos.tsx`, `FormOutros.tsx`, `ProductEditModal.tsx` e `Auditoria.tsx`. O componente antigo de Vidrarias não tem consumidor ativo identificado na interface atual.

**Objetivo e métricas de sucesso**

- Tornar previsível a seleção e a digitação de datas civis em todas as telas do site, seguindo o padrão já disponível em **Adicionar > Químicos**.
- Considerar a entrega bem-sucedida quando todo campo ativo de data civil apresentar `dd/mm/aaaa`, aceitar digitação e oferecer calendário com acesso direto a ano e mês, sem depender da localidade do navegador.
- Não há telemetria de uso prevista; o sucesso será demonstrado pela conferência funcional dos campos ativos inventariados e pelos cenários de aceitação deste PRD.

**Usuários e jornadas**

- **Administrador que cadastra produtos** — preenche fabricação e validade em **Outros** por digitação ou calendário.
- **Administrador que edita produtos** — corrige ou remove as datas de fabricação e validade com a mesma apresentação do cadastro.
- **Administrador que consulta auditoria** — define as datas inicial e final dos filtros sem depender do formato regional do navegador.
- **Pessoa que usa uma nova tela com data civil** — encontra o mesmo padrão já conhecido nos químicos.

**Escopo**

**Incluído**

- Padronização de todos os campos ativos de seleção de data civil, incluindo cadastro de **Outros**, edição de produtos e filtros de auditoria.
- Digitação explícita no padrão `dd/mm/aaaa` e seleção em calendário com acesso direto a ano, mês e dia.
- Consistência do padrão em campos obrigatórios e opcionais, datas simples e filtros por intervalo.
- Aplicação do mesmo requisito a novos campos de data civil adicionados à interface.
- Preservação das regras atuais de negócio e da data civil selecionada ao enviar, salvar e reabrir o registro.

**Fora de escopo**

- Alterar regras de validade, permitir ou bloquear datas passadas, ou mudar confirmações de cadastro vencido.
- Alterar a apresentação das datas já gravadas em listagens e detalhes; essa necessidade está separada na issue [#507](https://github.com/ifpebj-ti/lab-solos/issues/507).
- Mudar a semântica de datas que incluem horário, como registro de eventos.
- Alterar os campos que atualmente não possuem seleção de data civil, incluindo a inclusão de datas no cadastro de Vidrarias.

**Requisitos funcionais**

**RF-001 — Usar um padrão visível único para datas civis**

Todo campo ativo que permite selecionar uma data civil deve indicar e apresentar o padrão `dd/mm/aaaa`, independentemente da tela, categoria de produto ou localidade configurada no navegador.

**RF-002 — Permitir digitação de datas**

A pessoa usuária deve conseguir digitar uma data civil no padrão `dd/mm/aaaa`. Datas incompletas ou impossíveis devem receber validação compreensível e não podem ser aceitas como uma data válida.

**RF-003 — Oferecer calendário com navegação direta**

Todo campo ativo deve oferecer um calendário em português no qual seja possível acessar diretamente o ano e o mês e selecionar o dia, sem depender de avançar mês a mês desde o ano atual.

**RF-004 — Preservar regras de cada campo**

A mudança de interação deve manter a obrigatoriedade, opcionalidade, limites e demais regras de negócio que cada campo já possui. Campos de início e fim de período devem manter sua função e significado no filtro correspondente.

**RF-005 — Preservar o dia civil selecionado**

A data civil digitada ou selecionada deve continuar representando o mesmo dia após envio, persistência e reabertura, sem deslocamento causado por fuso horário ou por conversão de formato.

**RF-006 — Aplicar o padrão a novas telas**

Novos campos de seleção de data civil devem seguir o padrão definido neste PRD para que a interface continue consistente.

**Requisitos não funcionais**

**RNF-001 — Independência da localidade do navegador**

A indicação visual, digitação e seleção de datas civis devem permanecer no padrão brasileiro quando o navegador estiver configurado para outra localidade.

**RNF-002 — Acessibilidade de interação**

Os campos devem manter rótulos associados, mensagens de erro identificáveis e operação por teclado; os controles do calendário devem comunicar sua finalidade às tecnologias assistivas.

**RNF-003 — Adaptação de tela**

O campo e o calendário devem permanecer utilizáveis em telas estreitas, sem cortar o conteúdo ou impedir a escolha do ano, mês e dia.

**Critérios de aceitação**

**CA-001 — Digitação em Outros (RF-001, RF-002, RF-005)**

- **Dado** que a administração abriu o cadastro de **Outros**
- **Quando** digitar `13/11/2026` em um campo de data e concluir o cadastro conforme as regras existentes
- **Então** a data é aceita no padrão informado e representa o mesmo dia quando o registro é consultado

**CA-002 — Ano distante pelo calendário (RF-001, RF-003)**

- **Dado** que uma pessoa abriu um calendário de data civil
- **Quando** informar diretamente um ano diferente do atual, selecionar um mês e um dia
- **Então** o campo recebe a data escolhida sem exigir navegação repetida entre meses

**CA-003 — Data digitada impossível ou incompleta (RF-002)**

- **Dado** que a pessoa digitou uma data incompleta ou impossível, como `31/02/2026`
- **Quando** o campo for validado no fluxo de edição ou envio correspondente
- **Então** o sistema identifica a data como inválida, apresenta uma mensagem compreensível e não a trata como válida

**CA-004 — Respeito às regras atuais dos campos (RF-004)**

- **Dado** um conjunto de campos de data obrigatórios e opcionais, incluindo datas passadas, presentes e futuras conforme permitido hoje
- **Quando** a pessoa preencher, deixar vazio ou tentar selecionar datas em cada campo
- **Então** cada campo mantém suas regras atuais de obrigatoriedade e negócio, sem alteração de política causada pela padronização visual

**CA-005 — Edição de produtos (RF-001, RF-002, RF-003, RF-005)**

- **Dado** que a administração está editando datas de fabricação ou validade de um produto
- **Quando** digitar ou escolher uma data pelo calendário
- **Então** o campo segue `dd/mm/aaaa`, oferece navegação direta por ano e mês e preserva o dia civil após salvar e reabrir

**CA-006 — Filtros inicial e final da auditoria (RF-001, RF-002, RF-003, RF-004)**

- **Dado** que a administração abriu os filtros de auditoria
- **Quando** preencher a data inicial e a data final por digitação ou calendário
- **Então** ambos os campos seguem o padrão brasileiro e o período filtrado conserva os limites selecionados

**CA-007 — Navegador em localidade diferente (RF-001, RNF-001)**

- **Dado** o mesmo campo de data civil aberto em navegadores configurados para `pt-BR` e para outra localidade
- **Quando** a pessoa consulta o formato ou digita uma data
- **Então** o formato visível e esperado continua sendo `dd/mm/aaaa` nos dois casos

**CA-008 — Operação por teclado e tecnologia assistiva (RF-003, RNF-002)**

- **Dado** que a pessoa navega pelo formulário usando teclado ou leitor de tela
- **Quando** alcança o campo, abre o calendário, muda ano e mês e escolhe um dia
- **Então** consegue identificar a finalidade dos controles, operar as opções disponíveis e perceber mensagens de validação

**CA-009 — Uso em tela estreita (RNF-003)**

- **Dado** que o formulário está aberto em uma tela estreita
- **Quando** a pessoa abre o calendário e seleciona ano, mês e dia
- **Então** os controles permanecem visíveis e operáveis sem corte que impeça a tarefa

**CA-010 — Novo campo de data civil (RF-006)**

- **Dado** que uma nova tela do site passa a oferecer seleção de uma data civil
- **Quando** a pessoa abre o campo para preencher a data
- **Então** encontra o mesmo formato `dd/mm/aaaa`, digitação e calendário com acesso direto a ano e mês definidos para os demais campos

**Estratégia de validação**

- Automatizar os comportamentos de digitação, calendário, validação de datas impossíveis, preservação das regras de campo e retenção do dia civil após salvar e reabrir.
- Exercitar os campos ativos de cadastro de **Outros**, edição de produtos e filtros de auditoria, incluindo campos obrigatórios, opcionais e limites de período.
- Conferir que o formato visual permaneça `dd/mm/aaaa` com localidade de navegador diferente de `pt-BR`.
- Registrar evidência visual e funcional em tela larga e estreita, incluindo operação por teclado dos campos e do calendário.
- Conferir o inventário de campos de data civil ativos para demonstrar que não há seletores com apresentação divergente.

**Dependências e riscos**

- A issue [#507](https://github.com/ifpebj-ti/lab-solos/issues/507) trata da apresentação das datas de produto após a consulta; esta issue trata da seleção e entrada de datas.
- Datas civis e instantes com horário têm semânticas diferentes. Tratar um instante como data civil pode deslocar o dia e alterar a leitura do usuário.
- Alterar o controle de entrada pode afetar validações ou restrições existentes, especialmente no cadastro de **Outros** e nos filtros por período. A implementação deve preservá-las.
- Os critérios deste PRD são comportamentais; a especificação técnica definirá como compartilhar o padrão sem duplicar lógica entre telas.

**Suposições**

- **Suposição** — A seleção de datas futuras ou passadas deve continuar obedecendo às regras existentes em cada campo; a padronização não cria nem remove permissões.
- A auditoria de código identificou `DateInputVidraria` sem consumidor ativo na interface atual; o requisito RF-006 se aplica se uma tela passar a oferecer esse campo no futuro.

**Perguntas abertas**

Nenhuma decisão de produto bloqueante identificada. Contratos de validação, compartilhamento dos controles e detalhes de interação serão definidos na especificação técnica.

**Decisões da validação de descoberta**

| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Validação por grilling das issues existentes | Aplicar a etapa de descoberta da skill | Usuário dispensou grilling para as issues existentes e orientou seguir os requisitos registrados | A descoberta foi dispensada para este PRD; o escopo se baseia na issue #508 e na orientação explícita de padronização em todo o site |
| Abrangência do padrão | Atualizar apenas o formulário **Outros** | Usuário confirmou que a seleção de data deve seguir o padrão de **Adicionar > Químicos** em todo o site | Todos os campos ativos de data civil e novas telas devem seguir o mesmo comportamento |
| Regras de negócio de datas | Reavaliar permissões de datas passadas e futuras em cada fluxo | Preservar as regras atuais dos campos | A entrega padroniza interação e formato sem alterar regras de validade ou filtros |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/selecao-datas-site/prd.md).
---

<a id="prd-validacao-unidade-dois"></a>

## PRD: Evidências e operação da Unidade 2

- Status: planejado
- Responsável: não definido
- Atualizado em: 2026-11-30
- Validação de descoberta: dispensada-pelo-usuário (instrução expressa de decidir sem perguntas)
- Issues: #521, #524, #525, #526, #527

**Contexto e problema**
As evidências estão dispersas; a versão do manual e a operação precisam de conferência. O cadastro menciona política de privacidade sem acesso identificado. A avaliação precisa navegar de critérios a resultados verificáveis.

**Objetivo e métricas de sucesso**
Rastrear seis fluxos, onze jornadas e itens da checklist, com versão e resultados explícitos; comprovar operação e publicar aviso institucional aprovado. Contar resultados e pendências, sem declarar sucesso por ausência de evidência.

**Usuários e jornadas**
Avaliador percorre índice e demos; operador ensaia procedimentos; usuários consultam manual e aviso; responsável institucional aprova informações de tratamento.

**Escopo**
Inclui issues enumeradas e validações sanitizadas. Exclui inventar aprovação institucional, realização de sessões humanas ou promover alterações de produção sem ensaio adequado.

**Requisitos funcionais**
- RF-001 (#521): rastrear seis fluxos de seus requisitos a testes, pipeline e demos integradas, e registrar review da semana de 25/11 ou lacuna e recuperação.
- RF-002 (#524): apresentar aviso público aprovado sobre tratamento, retenção, responsáveis e canal; descrever atendimento protegido.
- RF-003 (#525): revisar onze jornadas e três perfis contra versão identificada, sincronizar Wiki e registrar sessões humanas ou dispensa aplicável.
- RF-004 (#526): oferecer roteiro reproduzível e evidenciar ensaio, versão, serviços, health, logs e ferramenta de gerenciamento.
- RF-005 (#527): fornecer índice datado da checklist, acesso do avaliador e estado de bugs e vulnerabilidades críticas com CI da versão.

**Requisitos não funcionais**
- RNF-001: evidências e exemplos devem usar dados sintéticos e omitir segredos e dados pessoais.
- RNF-002: aviso deve ser público, acessível por teclado e independente de autenticação.
- RNF-003: registrar versão, data, fonte e limitações; não transformar pendência em aceite.

**Critérios de aceitação**

**CA-001 — Rastreabilidade dos fluxos (RF-001, RNF-003)**

- Dado cada fluxo principal
- Quando o avaliador percorrer a matriz
- Então encontra requisito, resultado, issue, PR, teste, pipeline e demo integrada identificada; review ausente é sinalizada com recuperação datada.

**CA-002 — Aviso acessível (RF-002, RNF-001, RNF-002)**

- Dado acesso anônimo ao cadastro
- Quando navegar por teclado ao aviso aprovado
- Então abre conteúdo com categorias, finalidades, retenção, responsável e canal; o procedimento protege solicitações.

**CA-003 — Revisão do manual (RF-003, RNF-001, RNF-003)**

- Dado o produto versionado
- Quando as onze jornadas forem revisadas
- Então o resultado por jornada, a sincronização da Wiki e as sessões ou dispensa aplicável são registrados com dados sintéticos.

**CA-004 — Ensaio de operação (RF-004, RNF-001, RNF-003)**

- Dado um ambiente preparado
- Quando o operador executar o roteiro
- Então registra versão, serviços, health, demo e acesso sanitizado aos logs e gerenciamento.

**CA-005 — Checklist avaliável (RF-005, RNF-003)**

- Dado o perfil de avaliação
- Quando percorrer o índice
- Então encontra cada critério, evidência ou pendência, resultado de acesso e estado datado de problemas críticos e CI.

**Estratégia de validação**
Validadores documentais e checagens de links; testes de comportamento do link público por teclado; ensaios integrados com dados sintéticos e comprovação humana quando exigida.

**Dependências e riscos**
Revisão institucional de privacidade e canal oficial não podem ser inferidos. Acesso de avaliador, demonstração integrada e sessões humanas dependem de ambiente e perfis reais. A aplicação da dispensa anterior à Unidade 2 não está comprovada.

**Suposições**
A autorização ampla do usuário cobre decisões técnicas e dispensa descoberta interativa, mas não substitui confirmação factual de terceiro nem evidências de execução.

**Perguntas abertas**
Qual canal e responsável institucional estão aprovados? Qual critério de painel e dispensa de autonomia se aplica? Até encontrar fonte autoritativa, registrar bloqueio e não afirmar aprovação.

**Decisões da validação de descoberta**
| Decisão | Recomendação | Resposta confirmada | Impacto |
|---|---|---|---|
| Descoberta interativa | Perguntar decisões | Dispensada pelo usuário | Registrar hipóteses e lacunas verificáveis |

> Fonte: [PRD versionado no repositório principal](https://github.com/ifpebj-ti/lab-solos/blob/develop/.codex/docs/specs/validacao-unidade-dois/prd.md).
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
