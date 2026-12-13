# Olá mundo!👋 Bem-vindo(a) à Wiki do projeto LabOn

Data da revisão: 2026-09-22
Responsável pela revisão: execução documental da T010
Referência da aplicação: `790ee6bd8a1a32ff7e5519d591b73931f537657b`

**Slide Sprint Report:** [Sprint Report - LabOn](https://www.canva.com/design/DAGyi40E9Z8/mU7bbyc8Bc9V3NEjWKIYBQ/view?utm_content=DAGyi40E9Z8&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h53ced86992)

## 👀 Visão Geral
**LabOn é uma solução moderna e integrada para gerenciar e analisar o estoque de insumos e reagentes em laboratórios. Com um foco especial na sustentabilidade e no controle ambiental, o sistema foi desenvolvido para otimizar o uso dos recursos em laboratórios.**

### 🎯 Funcionalidades Principais:
- Gerenciar o Estoque de Insumos e Reagentes: Manter um inventário atualizado e centralizado, com todos os itens necessários para as atividades laboratoriais.
- Controle de Retiradas: Registrar as retiradas de insumos por usuários previamente cadastrados, evitando o uso não autorizado de materiais.
- Gestão de Usuários e Níveis de Acesso: Garantir que apenas usuários autorizados, como alunos, professores e técnicos, possam acessar e retirar insumos, enquanto os administradores mantêm o controle das permissões e de novas adições ao inventário.
- Facilidade de Adição e Atualização de Materiais: Permitir que o administrador registre rapidamente novos insumos recebidos e atualize o status dos itens existentes.
- Histórico de Uso e Relatórios: Prover um histórico detalhado do uso de insumos e reagentes, possibilitando que o laboratório monitore a frequência de consumo e tome decisões informadas sobre a reposição de materiais.

## 👥 Equipe do Projeto

#### Equipe original do LabOn:
| Nome             | Função        | Responsabilidades  |
|----------------|--------------|------------------------------------------------|
| **Jéssica Santos** | DevSecOps | Implementação de segurança no desenvolvimento, gerenciamento de infraestrutura e implementação de CI/CD. |
| **Tomás Abdias** | Dev Backend| Desenvolvimento e manutenção da API, integração com o banco de dados. |
| **Ricardo Espindola** | UI/UX e Dev Frontend | Desenvolvimento da interface do usuário, design responsivo, aprimoramento da experiência do usuário e Desenvolvimento frontend. |

#### Equipe Colaboradora (2025.2):
| Nome             | Função        | Responsabilidades  |
|----------------|--------------|------------------------------------------------|
| **David Almeida** | PO (Product Owner), Dev Backend e DevSecOps | Desenvolvimento e manutenção da API, integração com o banco de dados, implementação de segurança no desenvolvimento e implementação de CI/CD. |
| **Eduardo Duarte** | UI/UX e Dev Frontend | Desenvolvimento da interface do usuário, design responsivo, aprimoramento da experiência do usuário e desenvolvimento frontend. |

#### Equipe Colaboradora (2026.2):
| Nome             | Função        | Responsabilidades  |
|----------------|--------------|------------------------------------------------|
| **Nathan Maciel** | PO (Product Owner), DevSecOps, UI/UX e Dev Fullstack | Desenvolvimento e manutenção da API, integração com o banco de dados, implementação de segurança no desenvolvimento, implementação de CI/CD, desenvolvimento da interface do usuário, design responsivo, aprimoramento da experiência do usuário e desenvolvimento frontend. |

## 📚 Documentação
Aqui você encontrará informações detalhadas sobre a estrutura do projeto, guias de uso e outras documentações relevantes:
- [Termo de Abertura do Projeto (TAP)](https://github.com/ifpebj-ti/lab-solos/wiki/Termo-de-Abertura-do-Projeto-(TAP))
- [Análise de Concorrência](https://github.com/ifpebj-ti/lab-solos/wiki/An%C3%A1lise-de-concorr%C3%AAncia)
- [Documento de Visão e Requisitos](https://github.com/ifpebj-ti/lab-solos/wiki/Documento-de-vis%C3%A3o-e-Requisitos)
- [Product Requirements Document (PRD)](https://github.com/ifpebj-ti/lab-solos/wiki/Product-Requirements-Document-(PRD))
- [Modelagem de Risco](https://github.com/ifpebj-ti/lab-solos/wiki/Modelagem-de-risco)
- [Modelagem de Ameaça](https://github.com/ifpebj-ti/lab-solos/wiki/Modelagem-de-Amea%C3%A7a)
- [Modelo de Ameaças no Threat Dragon](https://github.com/ifpebj-ti/lab-solos/wiki/Modelo-de-Ameacas-Threat-Dragon)
- [Requisitos de Segurança](https://github.com/ifpebj-ti/lab-solos/wiki/Requisitos-de-Seguran%C3%A7a)
- [Guia de Boas Práticas de Desenvolvimento Seguro](https://github.com/ifpebj-ti/lab-solos/wiki/Guia-de-Boas-Pr%C3%A1ticas-de-Desenvolvimento-Seguro)
- [Privacidade e LGPD](https://github.com/ifpebj-ti/lab-solos/wiki/Privacidade-e-LGPD)
- [Arquitetura e Modelagem de Dados](https://github.com/ifpebj-ti/lab-solos/wiki/Arquitetura-e-Modelagem-de-Dados)
- [Plano de Testes](https://github.com/ifpebj-ti/lab-solos/wiki/Plano-de-Testes)
- [Guia de Execução e Configuração com Docker e Docker Compose](https://github.com/ifpebj-ti/lab-solos/wiki/Guia-de-Execu%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-com-Docker-e-Docker-Compose)
- [Guia de Testes de Usuário](https://github.com/ifpebj-ti/lab-solos/wiki/Guia-de-Testes-de-Usu%C3%A1rio)
- [Releases e Exceções Históricas](https://github.com/ifpebj-ti/lab-solos/wiki/Releases-e-Exce%C3%A7%C3%B5es-Hist%C3%B3ricas)

### Procedimentos operacionais da primeira entrega

Os procedimentos canônicos de infraestrutura e migração permanecem no repositório da aplicação e são referenciados pelo guia:

- [Operação OCI e atualização por release](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/README.md)
- [Migrações e recuperação do banco](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Data/Migrations/README.md)

A referência da aplicação acima identifica a revisão analisada. A revisão documental da primeira entrega foi concluída; a verificação complementar de 29/09/2026 está rastreada na issue #425.

## LICENSE
Apache License 2.0: [acesse aqui](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/LICENSE).
