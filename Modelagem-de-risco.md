# Modelagem de Ameaças para o Sistema de Gerenciamento de Insumos e Reagentes de Laboratório

## Cenário

Este documento de modelagem de ameaças identifica as principais vulnerabilidades no sistema de gerenciamento de insumos e reagentes de laboratório. Ao focar nas ameaças mais críticas, como comprometimento do código-fonte e vazamento de credenciais, e implementando as devidas medidas de mitigação, é possível garantir maior segurança e confiabilidade no sistema, protegendo o estoque e os dados dos usuários. A segurança deve ser revisada continuamente à medida que o sistema evolui.

### Ativos

- Código-fonte do sistema de gerenciamento de insumos e reagentes.
- Ambiente de desenvolvimento e testes.
- Servidores de hospedagem e banco de dados.
- Usuários: administradores, mentores, mentorados.
- Estoque de insumos e reagentes.
- Histórico de empréstimos e devoluções.

## Ameaças

1. **Comprometimento do Código-Fonte do Sistema**

   - *Vulnerabilidades:* Código malicioso ou alterações não autorizadas no repositório.
   - *Riscos:* Injeção de vulnerabilidades que comprometam o sistema ou insumos.
   - *Mitigação:* Revisões de código rigorosas, controle de versionamento adequado (ex: trunk-based), análise de segurança do código.

2. **Vazamento de Credenciais de Administradores e Mentores**

   - *Vulnerabilidades:* Armazenamento ou transmissão insegura de credenciais de acesso.
   - *Riscos:* Acesso não autorizado ao sistema por terceiros, podendo alterar informações críticas como estoque ou aprovações de usuários.
   - *Mitigação:* Uso de autenticação multifator (MFA), criptografia de senhas, gestão segura de credenciais com variáveis de ambiente protegidas.

3. **Injeção de Código Malicioso no Sistema**

   - *Vulnerabilidades:* Falhas em validações de entrada de dados dos usuários.
   - *Riscos:* Ataques como injeção de SQL ou scripts maliciosos, podendo comprometer dados de usuários e insumos.
   - *Mitigação:* Validação rigorosa dos dados inseridos no sistema, uso de frameworks de segurança para proteção contra injeção.

4. **Falha de Controle de Acesso para Produtos Críticos**

   - *Vulnerabilidades:* Permissões inadequadas para uso de insumos críticos ou perigosos.
   - *Riscos:* Uso indevido ou não autorizado de reagentes críticos, causando risco ao laboratório e à integridade de experimentos.
   - *Mitigação:* Implementação de permissões granulares, onde apenas usuários qualificados (ex: mentores e administradores) têm acesso a insumos críticos.

5. **Exposição de Dados Sensíveis no Histórico de Empréstimos**

   - *Vulnerabilidades:* Falta de proteção para dados pessoais e de empréstimo armazenados.
   - *Riscos:* Exposição de informações de usuários e rastreamento inadequado de insumos.
   - *Mitigação:* Controle de acesso baseado em funções para visualização de dados, auditoria e proteção de credenciais (hash de senha, hash de identificadores de sessão e conteúdo de recuperação de acesso cifrado). Dados pessoais comuns não são cifrados por campo no banco. Ver [Privacidade e LGPD](https://github.com/ifpebj-ti/lab-solos/wiki/Privacidade-e-LGPD).

6. **Falta de Monitoramento de Vulnerabilidades no Sistema**

   - *Vulnerabilidades:* Dependências desatualizadas ou com falhas de segurança conhecidas no sistema.
   - *Riscos:* Ameaças externas explorando vulnerabilidades conhecidas para comprometer o sistema.
   - *Mitigação:* Monitoramento contínuo de vulnerabilidades em dependências do sistema, ferramentas de análise de segurança automatizadas.

7. **Falhas na Gestão de Estoque e Validade de Reagentes**

   - *Vulnerabilidades:* Dados incorretos sobre validade ou quantidade disponível de reagentes.
   - *Riscos:* Uso de produtos vencidos, comprometer experimentos, ou risco à segurança dos usuários.
   - *Mitigação:* Implementação de alertas automáticos para reagentes próximos ao vencimento, validação constante de inventário.

8. **Acesso Indevido ao Sistema por Usuários Não Autorizados**

   - *Vulnerabilidades:* Falhas na verificação de identidade dos usuários ao se cadastrarem no sistema.
   - *Riscos:* Cadastro de usuários mal-intencionados que podem solicitar insumos de forma irregular ou alterar informações do laboratório.
   - *Mitigação:* Processo de aprovação manual para novos usuários, com verificação rigorosa de identidade e aprovação por administradores.

## Avaliação de Riscos

As ameaças identificadas foram avaliadas com base em sua gravidade e probabilidade de ocorrência. As ameaças mais críticas, como o vazamento de credenciais e o comprometimento do código-fonte, foram priorizadas para aplicação de medidas de mitigação.

## Mitigação

### Comprometimento do Código-Fonte

- Implementação de revisões de código frequentes.
- Utilização de controle de versão com trunk-based e acesso restrito aos repositórios.
- Automação de análises de segurança no pipeline de CI/CD.

### Vazamento de Credenciais

- Adoção de autenticação multifator (MFA) para todos os usuários críticos (administradores e mentores).
- Criptografia das senhas e gerenciamento de credenciais com ferramentas seguras.
- Monitoramento de acessos não autorizados e log de atividades.

### Injeção de Código Malicioso

- Utilização de bibliotecas e frameworks com validação de entrada de dados.
- Implementação de firewalls de aplicação web (WAF) para proteger o sistema contra injeções de código.
- Validação automática das entradas do usuário e auditoria dos logs do sistema.

### Falha de Controle de Acesso

- Revisão constante das permissões de usuários.
- Uso de um sistema de controle de acesso baseado em função (RBAC) para garantir que apenas usuários autorizados tenham acesso a insumos críticos.

### Exposição de Dados Sensíveis

- Proteção em trânsito por TLS, hash de senha e de identificadores de sessão e conteúdo de recuperação de acesso cifrado. A cifragem de todos os dados em repouso não foi verificada e não é afirmada.
- Controle rigoroso de quem pode visualizar os históricos de empréstimos e informações sensíveis no sistema.
- Implementação de logs de auditoria para monitorar o acesso a dados sensíveis.

### Falta de Monitoramento de Vulnerabilidades

- Ferramentas de análise de dependências para monitoramento contínuo de bibliotecas usadas no sistema.
- Revisão periódica das dependências do sistema e suas versões.
- Implementação de patches de segurança para corrigir vulnerabilidades conhecidas.

### Gestão de Estoque e Validade

- Implementação de alertas automáticos para produtos próximos ao vencimento.
- Revisão periódica do inventário para garantir a precisão dos dados.
- Uso de relatórios gerenciais para identificar problemas no controle de validade e quantidade.

### Acesso Indevido ao Sistema

- Processos de aprovação manual para cadastros de novos usuários.
- Verificação de identidade e aprovação por parte dos administradores.
- Registro detalhado de atividades e notificações para os administradores em caso de tentativas de acesso suspeitas.


