# DOCUMENTO DE VISÃO - Laboratório de Solos e Sustentabilidade Ambiental - IFPE BJ

### Responsáveis:
- Jéssica Roberta (@discente.ifpe.edu.br)
- José Ricardo Espíndola Macena (jrem1@discente.ifpe.edu.br)
- Tomás Abdias dos Anjos Lima (taal@discente.ifpe.edu.br)

**Belo Jardim, 22 de Outubro de 2024**

## Índice
1. [Introdução](#1-introdução) - 3  
2. [Descrição](#2-descrição) - 4  
3. [Justificativa](#3-justificativa) - 4  
4. [Partes Interessadas (Stakeholders)](#4-partes-interessadas-stakeholders) - 4  
5. [Equipe do Projeto](#5-equipe-do-projeto) - 4  
6. [Marcos do Projeto](#6-marcos-do-projeto) - 5  
7. [Cronograma](#7-cronograma) - 6  
8. [User Storie](#8-User-Storie) - 7  
9. [Critérios de Aceitação/Sucesso](#9-critérios-de-aceitação-sucesso) - 9  


---

## 1. Introdução
Este documento de visão descreve de forma clara e detalhada os objetivos, funcionalidades e o valor que o projeto pretende entregar para a organização e seus usuários. Ele serve como um guia para alinhar expectativas entre todas as partes envolvidas, fornecendo uma visão abrangente do que será desenvolvido e do impacto esperado. Além disso, o documento define o escopo, os principais requisitos e as necessidades das partes interessadas, ajudando a garantir que o produto final atenda às expectativas e resolva os problemas identificados.

## 2. Descrição
Desenvolvimento e implantação de um sistema para gerenciamento e análise de estoque e uso do laboratório, direcionado ao Laboratório de Solos e Sustentabilidade Ambiental do Instituto Federal de Pernambuco - Campus Belo Jardim. O objetivo é simplificar o uso do sistema, facilitar o acompanhamento e a verificação do estoque de produtos, além de melhorar a rastreabilidade das atividades realizadas pelos usuários.

## 3. Justificativa
A problemática identificada no Laboratório de Solos e Sustentabilidade Ambiental do Instituto Federal de Pernambuco – Campus Belo Jardim, gerido pelo Professor Rosemberg Vasconcelos, idealizador do projeto, reflete o grande desafio enfrentado no gerenciamento de estoque e uso de produtos.

## 4. Partes Interessadas (Stakeholders)

| ID  | Parte Interessada | Interesse   | Grau de Importância |
|-----|-------------------|-------------|---------------------|
| 01  | Rosemberg Bezerra  | Cliente     | Alto                |
| 02  | João Almeida / Guilherme Carvalho / Elton Torres | Mentor / Orientador / Patrocinador | Alto |
| 03  | Equipe do projeto  | Entrega de valor | Alto |

## 5. Equipe do Projeto

| ID  | Nome               | Responsabilidade                             |
|-----|--------------------|----------------------------------------------|
| 01  | Jéssica Roberta     | DevOps / PO / Documentação                   |
| 02  | Ricardo Espíndola   | UX/UI / Frontend / Documentação / PO         |
| 03  | Tomás Abdias        | Backend / Documentação / PO                  |

## 6. Usuários do Sistema

| ID  | Usuário        | Descrição                                                                 |
|-----|----------------|--------------------------------------------------------------------------|
| 01  | Administrador  | Inserção, atualização e monitoramento de produtos; Gerir usuários do sistema |
| 02  | Mentor         | Realizar cadastro; Gerir turma; Realizar empréstimo e visualizar histórico |
| 03  | Mentorado      | Realizar cadastro; Visualizar disponibilidade de produto e histórico       |

## 7. Escopo

### 7.1 Todos os Usuários
| Nº  | Requisito                  |
|-----|----------------------------|
| 1   | Realizar login             |
| 2   | Realizar logout            |
| 3   | Recuperar senha            |
| 4   | Visualizar perfil          |

### 7.2 Usuário Admin
| Nº  | Requisito                                           |
|-----|-----------------------------------------------------|
| 1   | Cadastrar produto                                   |
| 2   | Realizar lançamento de produto                      |
| 3   | Atualizar produto                                   |
| 4   | Privar produto de uso a usuários externos           |
| 5   | Acompanhar histórico de empréstimo de produto       |
| 6   | Visualizar dados de produto                         |
| 7   | Realizar pesquisa de produto                        |
| 8   | Aceitar/rejeitar ingresso de mentor na plataforma   |
| 9   | Acompanhar turmas de mentores                       |
| 10  | Visualizar notificações do sistema                  |
| 11  | Tornar mentor à admin                               |
| 12  | Excluir mentor                                      |
| 13  | Receber notificações sobre estoque/validade de produto |
| 14  | Receber notificação de produto não devolvido        |
| 15  | Realizar pesquisa de mentor/turma                   |

### 7.3 Usuário Mentor
| Nº  | Requisito                                           |
|-----|-----------------------------------------------------|
| 1   | Realizar cadastro                                   |
| 2   | Realizar solicitação de cadastro                    |
| 3   | Verificar disponibilidade de produto                |
| 4   | Realizar empréstimo                                 |
| 5   | Verificar histórico de realização de empréstimo     |
| 6   | Aprovar solicitação de cadastro de mentorado        |
| 7   | Excluir mentorado                                   |
| 8   | Realizar devolução/aviso de produto                 |

### 7.4 Usuário Mentorado
| Nº  | Requisito                                           |
|-----|-----------------------------------------------------|
| 1   | Realizar cadastro                                   |
| 2   | Realizar solicitação de cadastro                    |
| 3   | Verificar disponibilidade de produto                |
| 4   | Verificar histórico de realização de empréstimo individual |

## 8. User Stories

| ID  | User Storie |
|-----|-------------|
| 01  | Como usuário, eu quero fazer login no sistema para acessar minhas funcionalidades e dados. |
| 02  | Como usuário, eu quero fazer logout para encerrar minha sessão de forma segura. |
| 03  | Como usuário, eu quero poder recuperar minha senha para recuperar o acesso caso eu a esqueça. |
| 04  | Como usuário, eu quero visualizar meu perfil para ver e editar minhas informações pessoais. |
| 05  | Como administrador, eu quero cadastrar novos produtos no sistema para gerenciar o inventário de materiais do laboratório. |
| 06  | Como administrador, eu quero lançar novos lotes de produtos no estoque para manter o controle de quantidade disponível. |
| 07  | Como administrador, eu quero atualizar as informações dos produtos para refletir alterações em suas características. |
| 08  | Como administrador, eu quero restringir o uso de certos produtos para usuários externos para garantir que materiais críticos ou em falta sejam geridos. |
| 09  | Como administrador, eu quero acompanhar o histórico de empréstimos de cada produto para saber seu uso, devoluções, e eventuais problemas. |
| 10  | Como administrador, eu quero visualizar os detalhes dos produtos para monitorar o estoque, validade, e outras informações. |
| 11  | Como administrador, eu quero pesquisar produtos no sistema para encontrar rapidamente itens no inventário. |
| 12  | Como administrador, eu quero aprovar ou rejeitar a solicitação de cadastro de mentores para controlar quem tem acesso às funcionalidades de mentor. |
| 13  | Como administrador, eu quero acompanhar as turmas dos mentores e seus mentorandos para ter visibilidade sobre quem está usando o laboratório. |
| 14  | Como administrador, eu quero visualizar notificações sobre o status de produtos ou pedidos de cadastro para tomar ações rápidas e adequadas. |
| 15  | Como administrador, eu quero promover um mentor a administrador para delegar responsabilidades de gerenciamento do laboratório. |
| 16  | Como administrador, eu quero excluir mentores do sistema para revogar seus acessos e ações, removendo também suas turmas e mentorandos associados. |
| 17  | Como administrador, eu quero ser notificado quando um produto estiver perto da validade/estoque para garantir que ele seja utilizado ou descartado adequadamente. |
| 18  | Como administrador, eu quero receber notificações de equipamentos não devolvidos ou dados como quebrados para tomar providências e manter o controle de perdas. |
| 19  | Como administrador, eu quero pesquisar mentor/turma no sistema para encontrar rapidamente e ter maior acompanhamento dos usuários do mesmo. |
| 20  | Como mentor, eu quero me cadastrar no sistema para poder solicitar acesso ao laboratório. |
| 21  | Como mentor, eu quero submeter minha solicitação de cadastro para aprovação do administrador para obter permissão de uso do sistema. |
| 22  | Como mentor, eu quero verificar a disponibilidade de produtos no laboratório para garantir que posso usá-los ou emprestá-los. |
| 23  | Como mentor, eu quero realizar o empréstimo de produtos para usá-los em experimentos e, se necessário, vincular a um mentorado. |
| 24  | Como mentor, eu quero verificar o histórico de empréstimos realizados para acompanhar o uso dos produtos e devoluções. |
| 25  | Como mentor, eu quero aprovar solicitações de cadastro de mentorados para adicioná-los à minha turma e permitir que usem o laboratório. |
| 26  | Como mentor, eu quero excluir mentorandos da minha turma para remover a responsabilidade sobre suas ações no laboratório. |
| 27  | Como mentor, eu quero realizar devolução ou aviso de quebra de produtos do sistema para ter maior transparência e controle de estoque. |
| 28  | Como mentorado, eu quero me cadastrar no sistema para solicitar acesso ao laboratório. |
| 29  | Como mentorado, eu quero enviar minha solicitação de cadastro para aprovação do meu mentor para poder usar o laboratório. |
| 30  | Como mentorado, eu quero verificar a disponibilidade de produtos no laboratório para confirmar se os materiais estão disponíveis para o meu uso. |
| 31  | Como mentorado, eu quero visualizar o histórico dos empréstimos que foram vinculados a mim para acompanhar os produtos que utilizei. |


## 9. Critérios de Aceitação/Sucesso
Critérios de aceitação incluem:
- Implantação do projeto nos ambientes IFPE.
- Satisfação dos requisitos funcionais e não funcionais.
- Validação e verificação dos requisitos.
- Cobertura de testes no projeto.
- Entrega no prazo estipulado.

