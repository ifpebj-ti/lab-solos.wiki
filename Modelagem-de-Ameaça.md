# Modelagem de Ameaças para o Labon

## 1. Identificação de Ativos
Os principais ativos do **Labon** incluem:
- **Dados de Insumos:** Informações sobre reagentes e materiais disponíveis no laboratório.
- **Registros de Usuários:** Dados dos administradores e pesquisadores.
- **Histórico de Retiradas:** Rastreamento de quem retirou insumos e quando.
- **Infraestrutura de Hospedagem:** Servidores hospedados em alguma Cloud.

## 2. Identificação de Atores
- **Usuários Autorizados:** Administradores e pesquisadores cadastrados.
- **Usuários Mal-intencionados (Internos):** Funcionários com acesso legítimo, mas com intenção de explorar o sistema indevidamente.
- **Atores Externos:** Hackers tentando explorar vulnerabilidades remotamente.

## 3. Identificação de Ameaças
### 3.1 Ameaças à Confidencialidade
- Vazamento de dados de insumos ou usuários.
- Exposição de credenciais devido a armazenamento inadequado (texto claro ou hashes inseguros).

### 3.2 Ameaças à Integridade
- Alterações não autorizadas no inventário de reagentes.
- Injeção de SQL para manipulação de dados.

### 3.3 Ameaças à Disponibilidade
- Ataques DDoS para interromper o acesso ao sistema.
- Falhas no gerenciamento de sessões, resultando em travamentos.

### 3.4 Ameaças à Autenticidade
- Ataques de phishing direcionados a usuários para roubar credenciais.
- Sequestro de sessões devido à transmissão insegura de cookies.

## 4. Avaliação de Riscos
- **Alta Prioridade:** Proteção de credenciais e dados sensíveis (confidencialidade).
- **Média Prioridade:** Prevenção de injeções de SQL e Cross-Site Scripting (integridade).
- **Baixa Prioridade:** Melhorias na resiliência contra ataques de negação de serviço (disponibilidade).

## 5. Medidas Mitigatórias
- **Confidencialidade:**
  - Implementar criptografia de dados em repouso e em trânsito (TLS).
  - Armazenar senhas com hashes salteados, como bcrypt.
- **Integridade:**
  - Validar todas as entradas de usuários no back-end.
  - Aplicar codificação de saída em contextos HTML, SQL e XML.
- **Disponibilidade:**
  - Utilizar balanceadores de carga e monitoramento de tráfego na Oracle Cloud.
  - Implementar políticas de recuperação em caso de ataques.
- **Autenticidade:**
  - Usar autenticação multifator (MFA).
  - Adotar regeneração de IDs de sessão em eventos críticos.
