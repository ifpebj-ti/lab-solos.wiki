# Análise de concorrência do LabOn

Atualizado em: 2026-09-22
Responsavel: equipe LabOn
Commit da aplicacao: 790ee6bd8a1a32ff7e5519d591b73931f537657b

> **Revisão editorial:** 2026-09-22
> **Responsável pela revisão:** execução da T006
> **Referência do LabOn:** [`790ee6bd8a1a32ff7e5519d591b73931f537657b`](https://github.com/ifpebj-ti/lab-solos/tree/790ee6bd8a1a32ff7e5519d591b73931f537657b)
> **Método:** leitura do código da referência e consulta de páginas oficiais dos fornecedores em 2026-09-22

Esta comparação descreve somente o que as fontes citadas permitem afirmar. A presença de uma capacidade na página oficial de um fornecedor não é uma validação independente de sua operação; a ausência de uma capacidade na fonte consultada também não é prova de que o produto não a possua.

## Produtos e identidade visual

Logos consultados em 29/09/2026, preservados sem alteração para identificar os produtos comparados. As marcas pertencem aos respectivos titulares. A identificação visual não altera a comparação de capacidades de 22/09/2026.

| Produto | Logo | Origem |
|---|---|---|
| LabWare | <img src="https://raw.githubusercontent.com/wiki/ifpebj-ti/lab-solos/imagens/concorrencia/labware.png" alt="Logo do LabWare" width="180"> | [Fonte oficial](https://www.labware.com/lims) |
| LabCollector | <img src="https://raw.githubusercontent.com/wiki/ifpebj-ti/lab-solos/imagens/concorrencia/labcollector.png" alt="Logo do LabCollector" width="180"> | [Fonte oficial](https://labcollector.statuspage.io/) |
| Quartzy | <img src="https://raw.githubusercontent.com/wiki/ifpebj-ti/lab-solos/imagens/concorrencia/quartzy.svg" alt="Logo do Quartzy" width="180"> | [Fonte oficial](https://www.quartzy.com/) |

## 1. Escopo do LabOn usado na comparação

O LabOn foi comparado como a referência de aplicação indicada no cabeçalho, não como uma promessa de produto futuro. O código confirma:

- produtos, lotes, quantidades, validade e alertas administrativos;
- solicitação, aprovação, rejeição e devolução de empréstimos;
- usuários com estados e políticas de autorização;
- notificações internas, histórico de saída, auditoria e fluxos de credenciais.

As evidências são [`ProdutosController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/ProdutosController.cs#L72-L238), [`EmprestimosController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/EmprestimosController.cs#L135-L454), [`NotificacoesController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/NotificacoesController.cs#L30-L151), [`AuditoriaController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuditoriaController.cs#L14-L145) e [`AuthController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/AuthController.cs#L31-L103).

## 2. Matriz comparativa sustentada

**Legenda dos estados:** `Atual` significa confirmado no commit do LabOn; `Fonte oficial` significa que a página do fornecedor declara a capacidade; `Não localizado` significa que a capacidade não apareceu na fonte consultada, sem provar inexistência; `Não comparado` significa que não há base segura para uma comparação factual.

| Capacidade observada | LabOn na referência | LabWare | LabCollector | Quartzy |
|---|---|---|---|---|
| Inventário com quantidade, localização ou validade | **Atual:** produtos, lotes, quantidade, validade e endpoint de alerta estão no código. | **Fonte oficial:** o Inventory Manager informa quantidade, localização, validade e fornecedor. | **Fonte oficial:** o módulo Reagents & Supplies informa repositório de reagentes/consumíveis, busca, lotes e FEFO/FIFO. | **Fonte oficial:** inventário informa quantidade, localização e datas de validade; o suporte também documenta lote, localização e validade por instância. |
| Solicitação e decisão sobre itens | **Atual:** empréstimos podem ser solicitados, aprovados ou rejeitados por políticas administrativas. | **Fonte consultada:** descreve alocação de inventário para atender solicitações, mas não foi usada para afirmar o mesmo fluxo de aprovação do LabOn. | **Não localizado na fonte consultada:** não comparar como ausência. | **Fonte oficial:** membros solicitam suprimentos e gestores aprovam/respondem em um fluxo central. |
| Devolução e rastreio de empréstimo | **Atual:** devolução restaura quantidade e atualiza o empréstimo; há histórico de saída. | **Não localizado na fonte consultada:** não comparar. | **Não localizado na fonte consultada:** não comparar. | **Não localizado na fonte consultada:** não comparar. |
| Alertas e notificações | **Atual:** alerta de estoque/validade e geração/verificação de notificações estão no código. | A página consultada informa rastreio de validade, mas não foi usada para afirmar alerta equivalente. | A página consultada informa alertas de manutenção de equipamentos e FEFO/FIFO, não uma política de alerta de validade equivalente. | A página consultada informa notificações de status de pedidos e inventário; não foi usada para afirmar a mesma regra de validade do LabOn. |
| Auditoria ou rastreabilidade | **Atual:** endpoints administrativos de auditoria, relatório e atividade suspeita; empréstimos mantêm solicitante/aprovador. | **Fonte oficial:** apresenta registro central auditável, cadeia de custódia e rastreio do ciclo da amostra. | **Fonte oficial:** associa processos e amostras ao operador; isso não foi tratado como equivalente à auditoria administrativa do LabOn. | **Não localizado na fonte consultada:** não comparar. |
| Compras, catálogo comercial e integrações | **Não confirmado no código desta referência:** não apresentar como capacidade atual. | A página consultada menciona interfaces com instrumentos, relatórios e fluxos de LIMS; não inferir compras. | A página consultada menciona integração de fornecedores; não inferir um catálogo de compras. | A página oficial apresenta Shop, pedidos e integrações; são capacidades do Quartzy, não do LabOn atual. |
| Preço, gratuidade, desempenho e escala | **Não comparado:** o repositório não fornece base para afirmar gratuidade, preço, desempenho ou escala. | Não comparado: nenhuma métrica de preço foi usada. | Não comparado: nenhuma métrica de preço foi usada. | Não comparado: números de marketing e planos podem mudar e não são métrica do LabOn. |

## 3. Fontes oficiais e afirmações sustentadas

| Produto | Fonte oficial consultada | Afirmações que a fonte sustenta | Data de consulta |
|---|---|---|---|
| LabWare | [LabWare LIMS](https://www.labware.com/lims) | LIMS para fluxo operacional, rastreio de amostras, agendamento de testes, resultados, lotes, conformidade e registro auditável; a própria página posiciona o produto para laboratórios empresariais. | 2026-09-22 |
| LabWare | [LabWare SaaS LIMS para QA/QC](https://www.labware.com/lims/saas/qaqc) | Gestão de inventário com quantidade, localização, validade e fornecedor; criação, alocação e ajustes de itens; cadeia de custódia, lotes, dashboards e códigos de barras são descritos nessa página. | 2026-09-22 |
| LabCollector | [Módulos do LabCollector LIMS](https://labcollector.com/labcollector-lims/features/modules/) | Reagents & Supplies, busca, gerenciamento de lotes, FEFO/FIFO, integração de fornecedores, segurança e módulos customizáveis; também descreve equipamentos, manutenção e reservas. | 2026-09-22 |
| Quartzy | [Quartzy — plataforma](https://www.quartzy.com/) | Inventário com quantidade, localização, validade e dados customizáveis; solicitações com aprovação de gestores; loja, integrações e acesso móvel são apresentados pelo fornecedor. | 2026-09-22 |
| Quartzy | [Quartzy Support — adicionar itens ao inventário](https://support.quartzy.com/hc/en-us/articles/234440408-Add-items-to-the-Inventory) | Inventário de químicos e vidraria; instâncias com localização, lote, validade e quantidade; entrada manual ou por busca e anexos de documentos são descritos no suporte. | 2026-09-22 |

## 4. Diferenciação, sem afirmações não sustentadas

É possível observar uma diferença de escopo: a referência do LabOn combina catálogo de produtos/lotes, empréstimos com decisão e devolução e perfis de usuários; as páginas oficiais consultadas descrevem, conforme o produto, LIMS completo, módulos de reagentes, compras ou solicitações. Isso é uma comparação de capacidades documentadas, não uma conclusão de superioridade.

Não são mantidas como fatos as afirmações antigas de que o LabOn seria “único”, “gratuito”, necessariamente “mais acessível”, “mais simples”, voltado a múltiplas instituições ou dotado de colaboração entre instituições. O código e as fontes consultadas não sustentam essas conclusões.

As seguintes ideias ficam explicitamente como propostas do produto, caso sejam priorizadas:

- ampliar relatórios e análises de consumo;
- atender outros domínios laboratoriais ou colaboração entre instituições;
- incorporar indicadores ambientais e de sustentabilidade;
- definir política de preço/licença e métricas de adoção, se isso fizer parte de uma decisão de produto.

## 5. Limites e manutenção

- Fontes de fornecedores são páginas comerciais e podem mudar; a data de consulta deve ser atualizada em uma nova revisão.
