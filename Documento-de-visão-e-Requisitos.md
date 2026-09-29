# Documento de Visão e Requisitos — LabOn

Atualizado em: 2026-09-22
Responsavel: equipe LabOn
Commit da aplicacao: 790ee6bd8a1a32ff7e5519d591b73931f537657b

> **Revisão editorial:** 2026-09-22
> **Responsável pela revisão:** execução da T006
> **Referência da aplicação:** [`790ee6bd8a1a32ff7e5519d591b73931f537657b`](https://github.com/ifpebj-ti/lab-solos/tree/790ee6bd8a1a32ff7e5519d591b73931f537657b)
> **Fonte da equipe registrada na Wiki:** [`Home.md`](https://github.com/ifpebj-ti/lab-solos.wiki/blob/e0f8ba291ea0d0ee74e33a1c9ce23a6c53d658f4/Home.md)

Este documento separa três camadas que antes apareciam misturadas: o contexto histórico do produto, o que foi conferido no código da referência indicada e a visão de evolução. Uma intenção ou uma user story histórica não é apresentada como funcionalidade implementada.

## 1. Contexto e propósito

O LabOn foi concebido para apoiar o controle de materiais usados no Laboratório de Solos e Sustentabilidade Ambiental do IFPE — Campus Belo Jardim. O propósito desta visão é orientar o gerenciamento de usuários, produtos, lotes e empréstimos em um laboratório de ensino. A referência institucional e o contexto do laboratório são parte da visão do produto; este arquivo não constitui prova de uma implantação ativa no IFPE.

Na referência de aplicação analisada, o backend expõe recursos para usuários, produtos, lotes, empréstimos, notificações, auditoria, e-mail e verificação de saúde. A matriz da seção 4 identifica as afirmações que foram conferidas nas fontes de código.

## 2. Equipe e histórico da revisão

### 2.1 Equipe atual registrada

A seção **Equipe Colaboradora (2026.2)** do índice local da Wiki registra a seguinte pessoa:

| Nome | Função registrada | Responsabilidades registradas |
|---|---|---|
| Nathan Maciel | PO (Product Owner), DevSecOps, UI/UX e Dev Fullstack | API e banco, segurança, CI/CD, interface, design responsivo e desenvolvimento frontend |

Essa tabela reproduz o registro atual encontrado em `Home.md` na referência local da Wiki. Ela não afirma que não existam outras contribuições fora desse registro.

### 2.2 Histórico preservado

O documento anterior tinha a data **22 de outubro de 2024** e registrava, como equipe original, **Jéssica Roberta** (DevOps / PO / Documentação), **Ricardo Espíndola** (UX/UI / Frontend / Documentação / PO) e **Tomás Abdias** (Backend / Documentação / PO). A grafia e as funções são mantidas aqui como registro histórico do documento anterior, não como a composição atual.

O índice da Wiki também preserva a equipe colaboradora de **2025.2**, formada por **David Almeida** e **Eduardo Duarte**, com as funções e responsabilidades descritas naquele índice. Nenhum desses registros históricos é substituído pela equipe de 2026.2.

### 2.3 Histórico do produto

O documento de 2024 descrevia 31 user stories sobre login, perfil, produtos, lotes, empréstimos, usuários, mentores e mentorados. Esse conjunto continua sendo referência histórica de descoberta. A implementação atual é delimitada pela matriz de código abaixo; a existência de uma user story antiga não prova que seu fluxo esteja completo ou publicado.

## 3. Visão do produto

### 3.1 Usuários e responsabilidades observadas

| Contexto | Responsabilidade documentada | Estado da referência |
|---|---|---|
| Usuário autenticado | Consultar seus dados, empréstimos e notificações; marcar notificações como lidas; trocar a própria senha | Atual, confirmado por endpoints protegidos e pelo fluxo de credenciais |
| Mentor ou responsável | Administrar dependentes e decidir solicitações de dependentes, conforme as políticas do backend | Atual, confirmado por `ApenasResponsaveis` |
| Administrador | Administrar usuários, produtos, empréstimos, notificações automáticas e auditoria | Atual, confirmado por políticas `ApenasAdministradores` |

Os nomes de perfis, níveis e tipos são os contratos da aplicação. A nomenclatura histórica “mentor” e “mentorado” não autoriza afirmar que todos os cenários descritos em documentos antigos estejam disponíveis em todas as combinações de perfil.

### 3.2 Escopo atual confirmado no código

| Área | O que a referência implementa | Evidência rastreável |
|---|---|---|
| Autenticação e credenciais | Login; troca de senha autenticada; solicitação e redefinição de senha por e-mail/token | [`AuthController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuthController.cs#L31-L103), [`EmailController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/EmailController.cs#L54-L160) |
| Usuários | Cadastro pendente, consulta, aprovação/rejeição por administrador ou responsável, atualização e remoção administrativa | [`UsuariosController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/UsuariosController.cs#L56-L92), [aprovação e rejeição](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/UsuariosController.cs#L188-L511) |
| Produtos e lotes | Consulta por tipo, cadastro/edição/remoção administrativa, lotes e histórico de saída | [`ProdutosController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/ProdutosController.cs#L45-L238), [`LotesController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/LotesController.cs#L28-L80) |
| Empréstimos | Solicitação, consulta por usuário, consulta administrativa, aprovação, rejeição e devolução | [`EmprestimosController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/EmprestimosController.cs#L40-L188), [decisões e devolução](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/EmprestimosController.cs#L215-L454) |
| Alertas e notificações | Produtos em alerta por quantidade mínima ou validade próxima; notificações próprias, geração automática e verificação de empréstimos vencidos | [`ProdutosController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/ProdutosController.cs#L80-L86), [`NotificacoesController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/NotificacoesController.cs#L30-L151) |
| Auditoria | Registro, consulta, relatório e marcação de atividade suspeita para administradores | [`AuditoriaController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuditoriaController.cs#L14-L145) |

O endpoint `/api/System/health` retorna um status literal da aplicação. Isso comprova a existência do endpoint, não disponibilidade, integridade do banco, entrega de e-mail ou sucesso de uma implantação operacional. Esses pontos ficam fora da conclusão desta página.

### 3.3 Propostas e limites

As ideias abaixo permanecem como evolução ou posicionamento, não como capacidades atuais comprovadas:

- ampliar relatórios de consumo e análises além dos relatórios de auditoria existentes;
- adaptar o produto a outros tipos de laboratório e a cenários entre instituições;
- incorporar indicadores ambientais ou de sustentabilidade;
- comprovar implantação, satisfação, desempenho, custo, gratuidade ou cobertura de todos os ambientes do IFPE.

Não há, nesta revisão, métrica de desempenho, contagem de usuários, economia, preço ou disponibilidade que autorize uma afirmação quantitativa. A análise de concorrência registra o mesmo limite para as empresas comparadas.

## 4. Requisitos rastreáveis

### Requisitos atuais da referência

- **RV-001 — Acesso:** usuários habilitados autenticam-se e podem usar os fluxos protegidos por autorização; recuperação e troca de senha são fluxos distintos.
- **RV-002 — Catálogo:** administradores mantêm produtos e lotes; usuários autenticados consultam materiais segundo as regras da API.
- **RV-003 — Rastreabilidade de uso:** empréstimos têm solicitante, itens, status, aprovação/rejeição e devolução; o produto possui histórico de saída e a aplicação possui auditoria administrativa.
- **RV-004 — Comunicação operacional:** a aplicação possui notificações internas e integração de e-mail para recuperação de credenciais.

### Requisitos de evolução

- **RV-P-001:** definir, implementar e validar relatórios de consumo que não sejam apenas o relatório de auditoria atual.
- **RV-P-002:** decidir se haverá suporte explícito a múltiplas instituições, outros domínios laboratoriais ou indicadores ambientais.
- **RV-P-003:** comprovar implantação e operação em ambiente escolhido antes de apresentá-las como resultado entregue.

## Stakeholders, objetivos e restrições

Os stakeholders são os responsáveis pelo Laboratório de Solos e Sustentabilidade Ambiental do IFPE — Campus Belo Jardim, administradores, mentores e mentorados que participam dos fluxos do sistema. O [TAP](Termo-de-Abertura-do-Projeto-%28TAP%29.md) preserva as partes interessadas e o contexto da descoberta original. A composição nominal atual do cliente e sua aprovação precisam ser confirmadas em review.

Os objetivos são centralizar o inventário, restringir operações por perfil, registrar decisões e devoluções e permitir rastrear o uso dos materiais. O escopo atual e as propostas permanecem delimitados nas seções 3 e 4.

Restrições da entrega: prazo de 30/09/2026 para o marco da primeira unidade; documentação e backlog no GitHub; frontend, API e banco conteinerizados; imagens amd64/arm64; exemplos sem segredos; evidência de testes e segurança na pipeline. Integrações de e-mail dependem de SMTP configurado e a implantação depende de domínio, infraestrutura e configuração pelo operador.

## Riscos iniciais e critérios de sucesso

| Risco | Tratamento previsto |
|---|---|
| Não aceitação pelo cliente ou mudança de prioridade | Registrar review e critérios de aceite antes de ampliar o escopo. |
| Mudanças de requisitos e de escopo | Priorizar no Project e preservar vínculo entre requisitos, issues e PRs. |
| Bugs, instabilidade e perda de dados | Executar testes, scans e verificação de release; validar backup e recuperação pelo operador. |
| Dependência de configuração SMTP, DNS ou infraestrutura | Documentar pré-requisitos e verificar a operação antes da demonstração. |

O [TAP](Termo-de-Abertura-do-Projeto-%28TAP%29.md) registra os riscos iniciais históricos e a intenção de implantação no IFPE. Para a entrega atual, o sucesso será verificado por: fluxos principais demonstráveis conforme o perfil; critérios de aceite vinculados a issues e PRs; pipeline aprovada com relatórios de segurança; configuração reproduzível pelo guia; e validação registrada pelo representante do cliente. A existência de código ou de um endpoint de saúde não comprova que todos esses critérios tenham sido atingidos.

Revisão complementar: 29/09/2026 · [issue #425](https://github.com/ifpebj-ti/lab-solos/issues/425).

## 5. Critérios de leitura

1. A referência de commit acima deve ser usada ao conferir afirmações sobre implementação.
