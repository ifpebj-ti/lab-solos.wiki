# Guia de Testes de Usuário - Sistema Labon

## Introdução

Este guia tem como objetivo fornecer cenários de teste para validar as funcionalidades do **Labon** - Sistema de Controle de Insumos de Laboratório de Solos e Sustentabilidade Ambiental do IFPE Campus Belo Jardim. Os testes estão escritos utilizando a metodologia **Gherkin**, que facilita a compreensão dos requisitos através de uma linguagem natural e estruturada. **Esse guia é um modelo, foi criado automaticamente a partir das users stories e manual do sistema. São necessários ajustes para funcionalidades e cenários que façam sentido.**

## Sobre o Método Gherkin

Gherkin é uma linguagem de domínio específico que permite descrever comportamentos de software de forma compreensível tanto para técnicos quanto para não-técnicos. A estrutura básica segue o padrão:

- **Funcionalidade (Feature)**: Descrição de alto nível da funcionalidade
- **Cenário (Scenario)**: Situação específica a ser testada
- **Dado (Given)**: Contexto inicial
- **Quando (When)**: Ação executada
- **Então (Then)**: Resultado esperado
- **E (And)**: Continuação de qualquer uma das cláusulas anteriores

---

## 1. Autenticação e Controle de Acesso

### Funcionalidade: Login no Sistema

**Como** um usuário do laboratório  
**Eu quero** fazer login no sistema  
**Para** acessar as funcionalidades de gerenciamento de insumos

#### Cenário 1.1: Login bem-sucedido como técnico de laboratório

```gherkin
Dado que estou na página de login do Labon
E possuo credenciais válidas de técnico de laboratório
Quando eu insiro meu nome de usuário
E insiro minha senha
E clico no botão "Entrar"
Então devo ser redirecionado para o dashboard do sistema
E devo visualizar meu nome e função no cabeçalho
E devo ter acesso às funcionalidades de gestão de estoque
```

#### Cenário 1.2: Login bem-sucedido como administrador

```gherkin
Dado que estou na página de login do Labon
E possuo credenciais de administrador
Quando faço login com minhas credenciais
E clico no botão "Entrar"
Então devo ser redirecionado para o painel administrativo
E devo ter acesso a todas as funcionalidades do sistema
E devo poder gerenciar usuários e configurações
```

#### Cenário 1.3: Login com credenciais inválidas

```gherkin
Dado que estou na página de login
Quando insiro um usuário ou senha incorretos
E clico em "Entrar"
Então devo ver uma mensagem de erro "Credenciais inválidas"
E devo permanecer na página de login
E não devo ter acesso ao sistema
```

#### Cenário 1.4: Logout do sistema

```gherkin
Dado que estou autenticado no sistema
E estou em qualquer página interna
Quando clico no botão "Sair" ou no meu perfil
E seleciono "Logout"
Então devo ser desconectado do sistema
E devo ser redirecionado para a página de login
E não devo conseguir acessar páginas internas sem fazer login novamente
```

---

## 2. Cadastro de Insumos e Reagentes

### Funcionalidade: Gestão de Insumos

**Como** um técnico de laboratório  
**Eu quero** cadastrar novos insumos e reagentes  
**Para** manter o controle atualizado do estoque

#### Cenário 2.1: Cadastro de novo reagente químico

```gherkin
Dado que estou autenticado como técnico de laboratório
E estou na página "Cadastro de Insumos"
Quando clico em "Novo Insumo"
E seleciono o tipo "Reagente Químico"
E preencho o nome "Ácido Clorídrico"
E preencho a fórmula química "HCl"
E seleciono a pureza "P.A. (Para Análise)"
E preencho o CAS Number "7647-01-0"
E seleciono a classe de risco "Corrosivo"
E adiciono informações de segurança
E faço upload da FISPQ (Ficha de Informações de Segurança)
E clico em "Salvar"
Então o reagente deve ser cadastrado com sucesso
E devo ver uma mensagem "Reagente cadastrado com sucesso"
E o reagente deve aparecer na lista de insumos
```

#### Cenário 2.2: Cadastro de vidraria

```gherkin
Dado que estou autenticado como técnico de laboratório
E estou no formulário de cadastro de insumos
Quando seleciono o tipo "Vidraria"
E preencho o nome "Béquer"
E informo a capacidade "250 mL"
E seleciono o material "Vidro borossilicato"
E informo a quantidade inicial "15 unidades"
E clico em "Salvar"
Então a vidraria deve ser cadastrada
E deve aparecer no inventário de vidrarias
```

#### Cenário 2.3: Cadastro de equipamento

```gherkin
Dado que estou cadastrando um novo item
Quando seleciono o tipo "Equipamento"
E preencho o nome "Balança Analítica"
E informo o modelo "AB204-S"
E informo o fabricante "Mettler Toledo"
E adiciono o número de série "12345678"
E informo a data de aquisição "15/03/2024"
E adiciono informações de calibração
E clico em "Salvar"
Então o equipamento deve ser registrado
E deve ficar disponível para controle de manutenção
```

#### Cenário 2.4: Tentativa de cadastro com campos obrigatórios vazios

```gherkin
Dado que estou no formulário de cadastro de insumos
Quando deixo campos obrigatórios em branco
E tento salvar o cadastro
Então devo ver mensagens de validação nos campos vazios
E o cadastro não deve ser concluído
E devo permanecer no formulário
```

---

## 3. Controle de Estoque

### Funcionalidade: Gestão de Movimentações de Estoque

**Como** um técnico de laboratório  
**Eu quero** registrar entradas e saídas de insumos  
**Para** manter o estoque atualizado

#### Cenário 3.1: Registro de entrada de reagente no estoque

```gherkin
Dado que estou autenticado como técnico de laboratório
E estou na página "Movimentação de Estoque"
Quando clico em "Nova Entrada"
E seleciono o reagente "Ácido Clorídrico"
E informo a quantidade recebida "5 litros"
E informo o lote "LOT2024-001"
E informo a data de fabricação "01/10/2024"
E informo a data de validade "01/10/2026"
E informo o fornecedor "Química Moderna Ltda"
E adiciono o número da nota fiscal "NF-12345"
E faço upload da nota fiscal (PDF)
E clico em "Registrar Entrada"
Então a entrada deve ser registrada
E o estoque deve ser atualizado
E devo ver uma mensagem "Entrada registrada com sucesso"
```

#### Cenário 3.2: Registro de saída de reagente

```gherkin
Dado que estou na página de movimentações
E existe estoque disponível do reagente
Quando clico em "Nova Saída"
E seleciono o reagente "Ácido Clorídrico"
E seleciono o lote "LOT2024-001"
E informo a quantidade utilizada "500 mL"
E seleciono o responsável pela utilização "Prof. João Silva"
E informo a finalidade "Aula Prática - Titulação"
E informo a data de utilização "15/11/2025"
E clico em "Registrar Saída"
Então a saída deve ser registrada
E o estoque deve ser decrementado
E deve ser gerado um histórico da movimentação
```

#### Cenário 3.3: Tentativa de saída com quantidade maior que o estoque

```gherkin
Dado que estou registrando uma saída
E o estoque disponível é de 1 litro
Quando informo uma quantidade de saída de 2 litros
E clico em "Registrar Saída"
Então devo ver uma mensagem de erro "Quantidade insuficiente em estoque"
E a saída não deve ser registrada
E devo poder ajustar a quantidade
```

#### Cenário 3.4: Transferência entre locais de armazenamento

```gherkin
Dado que estou na página de movimentações
Quando clico em "Transferência"
E seleciono o reagente "Ácido Sulfúrico"
E seleciono o local de origem "Almoxarifado Principal"
E seleciono o local de destino "Laboratório de Análises"
E informo a quantidade "2 litros"
E adiciono observações sobre a transferência
E clico em "Registrar Transferência"
Então a transferência deve ser registrada
E o estoque deve ser atualizado em ambos os locais
```

---

## 4. Consulta e Rastreabilidade

### Funcionalidade: Consulta de Estoque e Histórico

**Como** um usuário do sistema  
**Eu quero** consultar o estoque e histórico de movimentações  
**Para** ter visibilidade sobre os insumos disponíveis

#### Cenário 4.1: Consulta de estoque atual

```gherkin
Dado que estou autenticado no sistema
E estou na página "Estoque"
Quando acesso a lista de insumos
Então devo visualizar todos os itens cadastrados com:
  | Nome do Insumo |
  | Quantidade em Estoque |
  | Unidade de Medida |
  | Localização |
  | Data de Validade |
  | Status (Disponível/Vencido/Vencendo) |
```

#### Cenário 4.2: Busca de reagente específico

```gherkin
Dado que estou na página de estoque
Quando digito "Ácido" no campo de busca
E clico em "Buscar"
Então devo ver uma lista filtrada com todos os ácidos
E os resultados devem incluir:
  | Ácido Clorídrico |
  | Ácido Sulfúrico |
  | Ácido Acético |
```

#### Cenário 4.3: Visualização de histórico de movimentações

```gherkin
Dado que estou visualizando um reagente específico
Quando clico em "Ver Histórico"
Então devo ver todas as movimentações deste reagente
E para cada movimentação devo visualizar:
  | Data |
  | Tipo (Entrada/Saída/Transferência) |
  | Quantidade |
  | Responsável |
  | Lote |
  | Observações |
```

#### Cenário 4.4: Filtro por data de validade

```gherkin
Dado que estou na página de estoque
Quando seleciono o filtro "Validade"
E escolho "Vencendo em 30 dias"
E clico em "Aplicar Filtro"
Então devo ver apenas os reagentes com validade próxima
E os itens devem estar destacados com alerta visual
```

---

## 5. Alertas e Notificações

### Funcionalidade: Sistema de Alertas Automáticos

**Como** um técnico de laboratório  
**Eu quero** receber alertas sobre situações críticas  
**Para** tomar ações preventivas

#### Cenário 5.1: Alerta de estoque mínimo

```gherkin
Dado que um reagente está com estoque abaixo do mínimo configurado
E o estoque mínimo de "Ácido Clorídrico" é 2 litros
E o estoque atual é 1.5 litros
Quando acesso o dashboard
Então devo ver um alerta "Estoque abaixo do mínimo"
E o reagente deve estar destacado em amarelo na lista
E devo receber uma notificação por e-mail (se configurado)
```

#### Cenário 5.2: Alerta de validade próxima

```gherkin
Dado que um reagente está com validade em 30 dias
Quando acesso o sistema
Então devo ver um alerta "Reagentes com validade próxima"
E devo visualizar a lista de reagentes nesta situação
E cada item deve mostrar quantos dias faltam para vencer
```

#### Cenário 5.3: Alerta de reagente vencido

```gherkin
Dado que um reagente passou da data de validade
Quando acesso a página de estoque
Então o reagente deve estar marcado em vermelho
E deve aparecer o status "VENCIDO"
E o sistema deve bloquear novas saídas deste lote
E devo ver um alerta crítico no dashboard
```

#### Cenário 5.4: Configuração de alertas personalizados

```gherkin
Dado que estou autenticado como administrador
E estou na página "Configurações de Alertas"
Quando defino o estoque mínimo de "Hidróxido de Sódio" como 5 kg
E defino alerta de validade para 60 dias
E ativo notificações por e-mail
E clico em "Salvar Configurações"
Então os alertas devem ser configurados
E o sistema deve monitorar baseado nas novas regras
```

---

## 6. Relatórios e Estatísticas

### Funcionalidade: Geração de Relatórios

**Como** um gestor do laboratório  
**Eu quero** gerar relatórios de consumo e estoque  
**Para** análise e tomada de decisões

#### Cenário 6.1: Relatório de consumo mensal

```gherkin
Dado que estou autenticado como gestor
E estou na página "Relatórios"
Quando seleciono "Relatório de Consumo"
E seleciono o período "Novembro/2025"
E clico em "Gerar Relatório"
Então devo visualizar:
  | Reagente | Quantidade Consumida | Valor Estimado | Principal Usuário |
E devo ver gráficos de consumo
E devo poder exportar em PDF ou Excel
```

#### Cenário 6.2: Relatório de inventário completo

```gherkin
Dado que estou na página de relatórios
Quando seleciono "Inventário Completo"
E seleciono a data de referência "15/11/2025"
E clico em "Gerar"
Então deve ser gerado um relatório com:
  | Todos os insumos cadastrados |
  | Quantidade em estoque |
  | Valor total estimado |
  | Localização |
  | Status |
E o relatório deve poder ser exportado
```

#### Cenário 6.3: Relatório de movimentações por período

```gherkin
Dado que estou gerando um relatório
Quando seleciono "Movimentações"
E defino o período "01/10/2025 a 31/10/2025"
E seleciono o tipo "Todas as movimentações"
E clico em "Gerar"
Então devo ver todas as entradas e saídas do período
E devo ver totalizadores por tipo de movimentação
```

#### Cenário 6.4: Relatório de reagentes vencidos ou a vencer

```gherkin
Dado que estou na página de relatórios
Quando seleciono "Relatório de Validades"
E marco as opções:
  | Reagentes vencidos |
  | Reagentes vencendo em 60 dias |
E clico em "Gerar Relatório"
Então devo ver uma lista completa dos reagentes
E devo ver sugestões de descarte ou uso prioritário
E devo poder imprimir para controle físico
```

---

## 7. Gestão de Fornecedores

### Funcionalidade: Cadastro e Gestão de Fornecedores

**Como** um técnico de laboratório  
**Eu quero** gerenciar informações de fornecedores  
**Para** facilitar processos de compra e reposição

#### Cenário 7.1: Cadastro de novo fornecedor

```gherkin
Dado que estou autenticado no sistema
E estou na página "Fornecedores"
Quando clico em "Novo Fornecedor"
E preencho a razão social "Química Moderna Ltda"
E preencho o CNPJ "12.345.678/0001-90"
E adiciono contato "João Silva - (81) 98765-4321"
E adiciono e-mail "usuario.teste@example.invalid"
E adiciono endereço completo
E seleciono os produtos fornecidos:
  | Reagentes Químicos |
  | Vidrarias |
E clico em "Salvar"
Então o fornecedor deve ser cadastrado
E deve aparecer na lista de fornecedores ativos
```

#### Cenário 7.2: Consulta de histórico de compras com fornecedor

```gherkin
Dado que estou na página de fornecedores
Quando clico em um fornecedor específico
E clico em "Histórico de Compras"
Então devo visualizar todas as compras realizadas
E para cada compra devo ver:
  | Data da compra |
  | Produtos adquiridos |
  | Valor total |
  | Número da nota fiscal |
```

#### Cenário 7.3: Edição de informações do fornecedor

```gherkin
Dado que estou visualizando um fornecedor
Quando clico em "Editar"
E atualizo o telefone de contato
E adiciono um novo e-mail
E clico em "Salvar Alterações"
Então as informações devem ser atualizadas
E devo ver uma mensagem de confirmação
```

---

## 8. Gestão de Locais de Armazenamento

### Funcionalidade: Controle de Locais de Armazenamento

**Como** um administrador  
**Eu quero** gerenciar os locais de armazenamento  
**Para** organizar melhor o laboratório

#### Cenário 8.1: Cadastro de novo local de armazenamento

```gherkin
Dado que estou autenticado como administrador
E estou na página "Locais de Armazenamento"
Quando clico em "Novo Local"
E preencho o nome "Armário de Ácidos"
E seleciono o tipo "Armário para Corrosivos"
E informo a capacidade "50 litros"
E adiciono a localização física "Laboratório 1 - Parede Norte"
E adiciono observações de segurança
E clico em "Salvar"
Então o local deve ser cadastrado
E deve ficar disponível para alocação de reagentes
```

#### Cenário 8.2: Visualização de ocupação do local

```gherkin
Dado que estou visualizando um local de armazenamento
Quando clico em "Ver Detalhes"
Então devo visualizar:
  | Capacidade total |
  | Capacidade utilizada |
  | Percentual de ocupação |
  | Lista de itens armazenados |
E devo ver um indicador visual da ocupação
```

#### Cenário 8.3: Alerta de capacidade máxima atingida

```gherkin
Dado que um local de armazenamento está com 95% de ocupação
Quando acesso o dashboard de locais
Então devo ver um alerta "Capacidade quase atingida"
E o local deve estar destacado
E devo receber sugestões de reorganização
```

---

## 9. Controle de Segurança e Riscos

### Funcionalidade: Gestão de Segurança Química

**Como** um técnico de laboratório  
**Eu quero** ter acesso às informações de segurança dos reagentes  
**Para** garantir o manuseio seguro

#### Cenário 9.1: Consulta de FISPQ

```gherkin
Dado que estou visualizando um reagente químico
Quando clico em "Informações de Segurança"
E clico em "Baixar FISPQ"
Então o documento FISPQ deve ser baixado
E deve estar no formato PDF
E deve conter todas as informações de segurança
```

#### Cenário 9.2: Visualização de pictogramas de perigo

```gherkin
Dado que estou na página de detalhes de um reagente
Então devo visualizar os pictogramas GHS correspondentes:
  | Corrosivo |
  | Inflamável |
  | Tóxico |
E devo ver as frases de perigo (H-phrases)
E devo ver as frases de precaução (P-phrases)
```

#### Cenário 9.3: Consulta de incompatibilidades químicas

```gherkin
Dado que estou planejando armazenar dois reagentes
Quando seleciono "Ácido Clorídrico" e "Hidróxido de Sódio"
E clico em "Verificar Compatibilidade"
Então o sistema deve alertar "INCOMPATÍVEIS - Não armazenar juntos"
E deve mostrar o motivo da incompatibilidade
E deve sugerir locais de armazenamento separados
```

#### Cenário 9.4: Registro de acidente ou incidente

```gherkin
Dado que estou autenticado no sistema
E estou na página "Segurança"
Quando clico em "Registrar Incidente"
E preencho os dados:
  | Data e hora do incidente |
  | Local |
  | Reagente envolvido |
  | Descrição do ocorrido |
  | Pessoas envolvidas |
  | Medidas tomadas |
E clico em "Salvar Registro"
Então o incidente deve ser registrado
E deve ser gerado um relatório automático
E os responsáveis devem ser notificados
```

---

## 10. Gestão de Usuários e Permissões

### Funcionalidade: Administração de Usuários

**Como** um administrador  
**Eu quero** gerenciar usuários e suas permissões  
**Para** controlar o acesso ao sistema

#### Cenário 10.1: Cadastro de novo usuário

```gherkin
Dado que estou autenticado como administrador
E estou na página "Usuários"
Quando clico em "Novo Usuário"
E preencho o nome "Maria Oliveira"
E preencho o e-mail "usuario.teste@example.invalid"
E preencho a matrícula "20241234"
E seleciono o perfil "Técnico de Laboratório"
E defino as permissões:
  | Visualizar estoque | Sim |
  | Registrar movimentações | Sim |
  | Cadastrar insumos | Sim |
  | Gerar relatórios | Não |
E clico em "Salvar"
Então o usuário deve ser criado
E deve receber e-mail com credenciais de acesso
```

#### Cenário 10.2: Alteração de perfil de usuário

```gherkin
Dado que estou gerenciando um usuário existente
Quando acesso os detalhes do usuário
E altero o perfil de "Técnico" para "Gestor"
E clico em "Salvar Alterações"
Então o perfil deve ser atualizado
E o usuário deve ter novas permissões conforme o perfil
```

#### Cenário 10.3: Desativação de usuário

```gherkin
Dado que um usuário não faz mais parte da equipe
Quando acesso o perfil do usuário
E clico em "Desativar Usuário"
E confirmo a ação
Então o usuário deve ser desativado
E não deve mais conseguir acessar o sistema
E seu histórico de ações deve ser mantido
```

#### Cenário 10.4: Redefinição de senha

```gherkin
Dado que um usuário esqueceu a senha
E estou na página de gestão de usuários
Quando seleciono o usuário
E clico em "Redefinir Senha"
E confirmo a ação
Então uma nova senha temporária deve ser gerada
E deve ser enviada por e-mail ao usuário
E o usuário deve ser obrigado a trocar a senha no primeiro acesso
```

---

## 11. Solicitações de Compra

### Funcionalidade: Gestão de Solicitações de Compra

**Como** um técnico de laboratório  
**Eu quero** criar solicitações de compra de insumos  
**Para** repor o estoque quando necessário

#### Cenário 11.1: Criação de solicitação de compra

```gherkin
Dado que estou autenticado no sistema
E estou na página "Solicitações de Compra"
Quando clico em "Nova Solicitação"
E adiciono os itens necessários:
  | Ácido Clorídrico | 10 litros |
  | Béquer 250mL | 20 unidades |
  | Papel de Filtro | 5 caixas |
E seleciono a prioridade "Alta"
E adiciono justificativa "Reposição de estoque mínimo"
E sugiro fornecedor "Química Moderna Ltda"
E clico em "Enviar Solicitação"
Então a solicitação deve ser criada
E deve ser enviada para aprovação do gestor
E devo receber uma confirmação com número de protocolo
```

#### Cenário 11.2: Aprovação de solicitação pelo gestor

```gherkin
Dado que estou autenticado como gestor
E tenho solicitações pendentes de aprovação
Quando acesso "Solicitações Pendentes"
E visualizo os detalhes de uma solicitação
E verifico que está adequada
E clico em "Aprovar"
E adiciono observações
E clico em "Confirmar Aprovação"
Então a solicitação deve ser aprovada
E o solicitante deve ser notificado
E a solicitação deve seguir para o setor de compras
```

#### Cenário 11.3: Rejeição de solicitação

```gherkin
Dado que estou analisando uma solicitação de compra
Quando identifico problemas ou itens desnecessários
E clico em "Rejeitar"
E informo o motivo "Ainda há estoque suficiente do item solicitado"
E clico em "Confirmar Rejeição"
Então a solicitação deve ser rejeitada
E o solicitante deve receber o motivo da rejeição
```

#### Cenário 11.4: Acompanhamento de status da solicitação

```gherkin
Dado que criei uma solicitação de compra
Quando acesso "Minhas Solicitações"
E clico na solicitação
Então devo visualizar o histórico completo:
  | Data de criação |
  | Status atual (Pendente/Aprovada/Rejeitada/Em Compra/Concluída) |
  | Aprovador |
  | Data de aprovação/rejeição |
  | Observações |
```

---

## 12. Dashboard e Indicadores

### Funcionalidade: Visualização de Indicadores

**Como** um gestor do laboratório  
**Eu quero** visualizar indicadores chave  
**Para** ter uma visão geral da situação do laboratório

#### Cenário 12.1: Visualização do dashboard principal

```gherkin
Dado que estou autenticado como gestor
Quando acesso o dashboard
Então devo visualizar os cards com indicadores:
  | Total de Insumos Cadastrados | 235 |
  | Valor Total do Estoque | R$ 45.230,00 |
  | Itens com Estoque Baixo | 12 |
  | Itens Vencidos | 3 |
  | Itens Vencendo em 30 dias | 8 |
  | Solicitações Pendentes | 5 |
E devo ver gráficos de tendências
```

#### Cenário 12.2: Gráfico de consumo por categoria

```gherkin
Dado que estou no dashboard
Quando visualizo o gráfico "Consumo por Categoria"
Então devo ver um gráfico de pizza ou barras mostrando:
  | Reagentes Químicos | 45% |
  | Vidrarias | 30% |
  | Materiais Descartáveis | 25% |
E devo poder filtrar por período
```

#### Cenário 12.3: Ranking de reagentes mais consumidos

```gherkin
Dado que estou visualizando os indicadores
Quando acesso "Top 10 Mais Consumidos"
Então devo ver uma lista ordenada dos reagentes:
  | Posição | Reagente | Quantidade Consumida |
  | 1 | Ácido Clorídrico | 25 litros |
  | 2 | Hidróxido de Sódio | 18 kg |
E devo poder exportar esta lista
```

---

## 13. Manutenção de Equipamentos

### Funcionalidade: Controle de Manutenção

**Como** um técnico de laboratório  
**Eu quero** registrar manutenções de equipamentos  
**Para** garantir o bom funcionamento

#### Cenário 13.1: Agendamento de manutenção preventiva

```gherkin
Dado que estou na página de equipamentos
E seleciono "Balança Analítica"
Quando clico em "Agendar Manutenção"
E seleciono o tipo "Manutenção Preventiva"
E defino a data "20/12/2025"
E seleciono o responsável "Empresa XYZ Calibração"
E adiciono observações sobre o serviço
E clico em "Agendar"
Então a manutenção deve ser agendada
E deve ser gerado um lembrete automático
```

#### Cenário 13.2: Registro de manutenção corretiva

```gherkin
Dado que um equipamento apresentou defeito
Quando acesso o equipamento
E clico em "Registrar Manutenção"
E seleciono tipo "Manutenção Corretiva"
E descrevo o problema identificado
E informo a data de execução
E informo o técnico responsável
E adiciono o custo da manutenção
E faço upload da ordem de serviço
E clico em "Salvar"
Então a manutenção deve ser registrada
E o histórico do equipamento deve ser atualizado
```

#### Cenário 13.3: Consulta de histórico de manutenções

```gherkin
Dado que estou visualizando um equipamento
Quando clico em "Histórico de Manutenções"
Então devo ver todas as manutenções realizadas:
  | Data | Tipo | Descrição | Responsável | Custo |
E devo ver a próxima manutenção programada
```

---

## 14. Exportação e Importação de Dados

### Funcionalidade: Importação e Exportação

**Como** um administrador  
**Eu quero** importar e exportar dados  
**Para** migração e backup

#### Cenário 14.1: Exportação de lista de insumos

```gherkin
Dado que estou na página de estoque
Quando clico em "Exportar"
E seleciono o formato "Excel (.xlsx)"
E seleciono os campos a exportar:
  | Nome |
  | Quantidade |
  | Unidade |
  | Localização |
  | Validade |
E clico em "Exportar"
Então deve ser gerado um arquivo Excel
E o arquivo deve ser baixado automaticamente
```

#### Cenário 14.2: Importação em lote de reagentes

```gherkin
Dado que estou autenticado como administrador
E estou na página "Importação de Dados"
Quando clico em "Importar Insumos"
E faço upload de um arquivo CSV ou Excel
E o sistema valida o formato do arquivo
E clico em "Processar Importação"
Então os dados devem ser importados
E devo ver um relatório com:
  | Total de registros processados |
  | Registros importados com sucesso |
  | Registros com erro |
E devo poder baixar o log de erros
```

---

## 15. Auditoria e Rastreabilidade

### Funcionalidade: Log de Auditoria

**Como** um administrador  
**Eu quero** visualizar o log de todas as ações  
**Para** garantir rastreabilidade e segurança

#### Cenário 15.1: Consulta de log de auditoria

```gherkin
Dado que estou autenticado como administrador
E estou na página "Auditoria"
Quando seleciono o período "01/11/2025 a 15/11/2025"
E filtro por tipo de ação "Todas"
Então devo visualizar todas as ações registradas:
  | Data/Hora | Usuário | Ação | Entidade | Detalhes |
  | 15/11/2025 14:30 | João Silva | Cadastro | Reagente | Ácido Clorídrico |
  | 15/11/2025 15:00 | Maria Santos | Saída | Reagente | 500mL HCl |
```

#### Cenário 15.2: Filtro por usuário específico

```gherkin
Dado que estou consultando o log de auditoria
Quando filtro por usuário "Maria Santos"
E seleciono o período "Últimos 7 dias"
Então devo ver apenas as ações realizadas por Maria Santos
E devo poder exportar este relatório
```

#### Cenário 15.3: Detalhamento de alteração

```gherkin
Dado que estou visualizando o log de auditoria
Quando clico em uma ação de "Edição"
Então devo ver os detalhes da alteração:
  | Campo alterado |
  | Valor anterior |
  | Valor novo |
  | Data/Hora da alteração |
  | Usuário responsável |
```

---

## Considerações Finais

Este guia de testes cobre os principais fluxos do sistema Labon. Recomenda-se:

1. **Executar os testes na ordem apresentada** para garantir que funcionalidades básicas estejam operacionais antes de testar funcionalidades avançadas
2. **Documentar todos os bugs encontrados** com capturas de tela, passos para reprodução e logs de erro
3. **Realizar testes em diferentes navegadores** (Chrome, Firefox, Edge, Safari)
4. **Testar em dispositivos móveis** para verificar a responsividade
5. **Validar as regras de negócio** específicas do laboratório
6. **Testar cenários de carga** com grande volume de dados
7. **Verificar a segurança** das operações e controle de acesso
8. **Validar integrações** com sistemas externos, se houver

### Perfis de Teste Sugeridos

- **Técnico de Laboratório**: Gerencia movimentações e estoque
- **Gestor de Laboratório**: Aprova solicitações e gera relatórios
- **Administrador**: Gerencia usuários, configurações e auditoria
- **Professor/Pesquisador**: Consulta estoque e solicita insumos

### Ambiente de Teste

- **URL de Produção**: https://lab-solos-frontend.lemonmushroom-d02b7dde.brazilsouth.azurecontainerapps.io/
- **URL de Homologação**: [Inserir URL se disponível]
- **Credenciais de Teste**: [Inserir credenciais conforme perfil]

### Critérios de Aceitação Gerais

- Todos os formulários devem validar campos obrigatórios
- Mensagens de erro devem ser claras e orientativas
- Todas as ações importantes devem gerar notificações
- O sistema deve ser responsivo em diferentes resoluções
- Relatórios devem ser gerados corretamente em PDF e Excel
- Alertas de segurança devem ser exibidos adequadamente
- O histórico de movimentações deve ser completo e rastreável
- Permissões de acesso devem ser respeitadas conforme perfil
- FISPQs e documentos devem ser armazenados e recuperados corretamente

### Dados de Teste Sugeridos

**Reagentes para Cadastro:**
- Ácido Clorídrico (HCl) - CAS: 7647-01-0
- Ácido Sulfúrico (H₂SO₄) - CAS: 7664-93-9
- Hidróxido de Sódio (NaOH) - CAS: 1310-73-2
- Etanol (C₂H₅OH) - CAS: 64-17-5

**Fornecedores para Cadastro:**
- Química Moderna Ltda - CNPJ: 12.345.678/0001-90
- Labsul Produtos para Laboratório - CNPJ: 98.765.432/0001-10

**Locais de Armazenamento:**
- Armário de Ácidos
- Armário de Bases
- Almoxarifado Principal
- Geladeira de Reagentes

---

**Versão do Documento**: 1.0  
**Data de Criação**: 15/11/2025  
**Responsável**: Equipe de TI - IFPE Campus Belo Jardim  
**Baseado em**: Documento de Visão e Requisitos do sistema lab-solos
