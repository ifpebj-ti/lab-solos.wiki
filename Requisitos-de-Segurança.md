# Documento de Requisitos de Segurança para o Sistema de Gerenciamento de Insumos e Reagentes de Laboratório

## Introdução

Este documento tem como objetivo definir os requisitos de segurança necessários para o desenvolvimento e operação do sistema de gerenciamento de insumos e reagentes de laboratório, garantindo a integridade, confidencialidade e disponibilidade dos dados e ativos do sistema.

## Objetivos de Segurança

1. **Confidencialidade**: Garantir que apenas usuários autorizados possam acessar e visualizar dados sensíveis, como informações pessoais, estoque de insumos e histórico de empréstimos.
2. **Integridade**: Assegurar que os dados do sistema, incluindo informações sobre estoque, validade de insumos e perfis de usuários, não sejam alterados indevidamente ou comprometidos.
3. **Disponibilidade**: Garantir que o sistema esteja disponível para uso quando necessário, evitando interrupções ou falhas de serviço.
4. **Autenticidade**: Garantir que apenas usuários devidamente autenticados possam realizar ações críticas, como aprovações, edições de estoque e cadastramento de novos usuários.

## Requisitos de Segurança

### 1. Controle de Acesso

- **RS-01**: O sistema deve implementar um mecanismo de autenticação seguro para todos os usuários, com suporte a autenticação multifator (MFA) para administradores e mentores.
- **RS-02**: Deve ser utilizado um controle de acesso baseado em função (RBAC), onde as permissões dos usuários (administrador, mentor, mentorado) são definidas claramente e limitam o acesso às funcionalidades e dados críticos.
- **RS-03**: Somente administradores podem aprovar ou rejeitar cadastros de novos usuários (mentores e mentorados) no sistema.
- **RS-04**: O acesso a insumos críticos deve ser restrito a usuários qualificados (administradores e mentores), com base nas permissões definidas no RBAC.

### 2. Proteção de Dados

- **RS-05**: Credenciais e conteúdos de recuperação de acesso devem ser protegidos no armazenamento: senhas e identificadores de sessão guardados somente como hash, e conteúdo de recuperação de acesso e aviso de troca de e-mail cifrados. Os demais dados pessoais (nome, e-mail, telefone, empréstimos, notificações) não são cifrados por campo no banco; sua proteção vem do controle de acesso por função, da rede privada do banco e da auditoria. A cifragem de todo o banco em repouso não foi verificada e não é afirmada. Ver [Privacidade e LGPD](https://github.com/ifpebj-ti/lab-solos/wiki/Privacidade-e-LGPD).
- **RS-06**: A comunicação entre o cliente (navegador) e o servidor deve ser protegida por SSL/TLS para garantir a integridade e confidencialidade dos dados transmitidos.
- **RS-07**: O sistema deve criptografar todas as senhas de usuários usando algoritmos seguros (ex: bcrypt ou Argon2).
- **RS-08**: Logs de auditoria devem ser mantidos para rastrear alterações em dados críticos, como ajustes no estoque, cadastro e exclusão de usuários, empréstimos e devoluções de insumos.

### 3. Prevenção de Ameaças e Vulnerabilidades

- **RS-09**: O sistema deve validar e sanitizar todas as entradas fornecidas pelos usuários, para evitar ataques de injeção de SQL, cross-site scripting (XSS), e outros tipos de injeção de código.
- **RS-10**: O sistema deve utilizar bibliotecas de segurança e frameworks que oferecem proteção contra vulnerabilidades conhecidas, como injeção de código e falhas de autenticação.
- **RS-11**: Ferramentas automáticas de análise de segurança (como SAST e DAST) devem ser integradas no pipeline de CI/CD para identificar vulnerabilidades no código durante o desenvolvimento.
- **RS-12**: O sistema deve monitorar continuamente as dependências externas e bibliotecas para garantir que versões desatualizadas ou vulneráveis sejam corrigidas ou substituídas rapidamente.

### 4. Monitoramento e Registro

- **RS-13**: O sistema deve registrar todas as ações críticas, como logins, alterações de dados de insumos, empréstimos e devoluções, edições de perfil e aprovações de usuários.
- **RS-14**: Logs de acesso e atividades devem ser armazenados de forma segura e analisados periodicamente para detectar atividades suspeitas ou tentativas de intrusão.
- **RS-15**: O sistema deve emitir alertas para administradores quando atividades incomuns forem detectadas, como várias tentativas de login falhadas ou acessos não autorizados a insumos críticos.

### 5. Gerenciamento de Credenciais e Sessões

- **RS-16**: As senhas dos usuários devem ter políticas de segurança rigorosas, exigindo comprimento mínimo, uso de caracteres especiais e alteração periódica.
- **RS-17**: O sistema deve encerrar automaticamente as sessões de usuários após um período de inatividade para evitar acessos indevidos.
- **RS-18**: As credenciais dos usuários nunca devem ser expostas em logs, respostas de API ou em qualquer outra parte do sistema.

### 6. Disponibilidade e Resiliência

- **RS-19**: O sistema deve ser projetado para alta disponibilidade, com redundância e backup regular dos dados, para garantir que falhas ou ataques não interrompam o funcionamento do laboratório.
- **RS-20**: O sistema deve realizar verificações automáticas de disponibilidade e saúde dos serviços, e emitir alertas para administradores em caso de falhas.
- **RS-21**: Deve haver um plano de recuperação de desastres (DRP) que defina como restaurar o sistema em caso de falhas catastróficas ou ataques de negação de serviço (DDoS).

### 7. Segurança no Desenvolvimento e Entrega

- **RS-22**: O pipeline de CI/CD deve ser protegido com autenticação rigorosa e acesso restrito, garantindo que apenas usuários autorizados possam realizar deploys ou alterações no código.
- **RS-23**: O código-fonte do sistema deve ser armazenado em um repositório seguro, com acesso limitado a membros autorizados da equipe de desenvolvimento e administradores.
- **RS-24**: Ferramentas de análise estática e dinâmica de segurança devem ser utilizadas no processo de desenvolvimento para identificar e corrigir vulnerabilidades antes da implantação.

