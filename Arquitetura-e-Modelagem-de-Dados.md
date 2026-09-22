# Arquitetura e Modelagem de Dados

Atualizado em: 2026-09-22
Responsavel: equipe LabOn
Commit da aplicacao: 790ee6bd8a1a32ff7e5519d591b73931f537657b

> **Revisão:** 22/09/2026<br>
> **Responsável pela revisão:** execução documental das T004 e T008<br>
> **Referência da aplicação:** [`790ee6bd8a1a32ff7e5519d591b73931f537657b`](https://github.com/ifpebj-ti/lab-solos/tree/790ee6bd8a1a32ff7e5519d591b73931f537657b)<br>
> **Referência local da Wiki usada na conferência:** `e0f8ba291ea0d0ee74e33a1c9ce23a6c53d658f4`<br>
> **Escopo desta revisão:** arquitetura de execução, integrações, DER físico e dicionário das tabelas do snapshot.

## Escopo e estado documentado

Esta página descreve o estado implementado no commit da aplicação indicado acima. Ela foi criada depois de conferir o checkout local da Wiki: não havia `Arquitetura-e-Modelagem-de-Dados.md` nem outra página canônica equivalente com a visão consolidada solicitada pela issue [#352](https://github.com/ifpebj-ti/lab-solos/issues/352). Os rascunhos mencionados na issue e no inventário foram tratados como referências de trabalho, não como documentação publicada ou como prova de uma arquitetura atual.

O foco desta entrega é a comunicação entre navegador, frontend/Nginx, API, PostgreSQL, proxy Caddy, SMTP e atualização por release. A descrição não cria serviços, endpoints, redes ou capacidades novas. O diagrama é acompanhado de uma explicação textual para não depender de cores ou da renderização do Mermaid.

O modelo físico de dados desta página foi conferido contra o `AppDbContext`, os modelos, os enums, as configurações EF e o `AppDbContextModelSnapshot.cs` da referência indicada. A seção separa o esquema persistido da herança em C# e identifica explicitamente os campos opcionais, os discriminadores e as regras de exclusão.

## Visão geral

```mermaid
flowchart LR
    browser["Navegador"]
    smtp["SMTP externo"]
    releases["GitHub Releases / GHCR"]
    updater["Atualizador OCI\nVM + systemd"]

    subgraph dev["Desenvolvimento — docker-compose-dev.yml"]
        devNginx["Frontend / Nginx\nporta 80 no contêiner"]
        devApi["API ASP.NET Core\nKestrel :8080"]
        devDb[("PostgreSQL 15\n:5432")]
        devNginx -->|"arquivos SPA"| browser
        browser -->|"VITE_API_URL /api/"| devApi
        devApi -->|"Npgsql"| devDb
    end

    subgraph prod["Produção — docker-compose-prod.yml na VM OCI"]
        caddy["Caddy\n:80 / :443"]
        prodNginx["Frontend / Nginx\nrede pública"]
        prodApi["API ASP.NET Core\nrede pública + privada"]
        prodDb[("PostgreSQL 15\nrede privada")]
        caddy -->|"/api/*"| prodApi
        caddy -->|"demais rotas"| prodNginx
        prodApi -->|"Npgsql"| prodDb
    end

    browser -->|"HTTP/HTTPS + APP_DOMAIN"| caddy
    devApi -->|"configuração Email"| smtp
    prodApi -->|"configuração Email"| smtp
    updater -->|"release, imagens e estado"| releases
    updater -->|"docker compose pull/up"| caddy
```

### Explicação equivalente ao diagrama

- No desenvolvimento, o navegador baixa a aplicação estática do Nginx do serviço `frontend` e chama a API usando a URL de `VITE_API_URL`. O Compose também publica diretamente as portas do frontend, backend e PostgreSQL no host; não há Caddy nessa composição.
- Na produção, o navegador acessa o domínio publicado pela VM. O Caddy é a única entrada pública da composição: encaminha `/api/*` para a API e as demais rotas para o Nginx/frontend. A API acessa o PostgreSQL pela rede privada e pode usar o SMTP configurado fora da composição.
- A API é o único componente que fala diretamente com o banco. O navegador não acessa PostgreSQL. O frontend não contém um proxy de API no Nginx; sua configuração de runtime apenas informa ao cliente HTTP qual URL de API usar.
- O atualizador instalado na VM consulta a release estável no GitHub, valida e baixa as imagens do GHCR e recria os serviços da produção. Esse fluxo não é uma requisição do navegador e não é um novo componente da aplicação.
- SMTP, GitHub Releases e GHCR são dependências externas. A configuração de SMTP permite que a API tente enviar e-mail, mas a página não afirma que a entrega de mensagens foi testada ou que o SMTP tenha alta disponibilidade.

## Componentes e responsabilidades

| Componente | Responsabilidade implementada | Comunicação e fonte conferida |
|---|---|---|
| Navegador | Carrega a SPA e executa chamadas HTTP para a API. O cliente Axios usa primeiro `window.env.VITE_API_URL`, depois `import.meta.env.VITE_API_URL` e, por fim, `http://localhost:8080/api/`. | [`frontend/src/services/BaseApi.tsx`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/frontend/src/services/BaseApi.tsx) |
| Frontend / Nginx | Serve os artefatos da SPA na porta 80, aplica fallback de rotas para `index.html` e gera `env.js` no início do contêiner a partir de `.env.template.js`. | [`frontend/nginx.conf`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/frontend/nginx.conf), [`frontend/docker/entrypoint.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/frontend/docker/entrypoint.sh), [`frontend/Dockerfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/frontend/Dockerfile) |
| API ASP.NET Core | Executa controladores, serviços, autenticação JWT, autorização, migrações EF na inicialização, seed do primeiro usuário em ambiente suportado e o serviço de verificação de empréstimos vencidos. Escuta HTTP na porta 8080 no contêiner. | [`backend/LabSolos-Server-DotNet8/Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs) |
| PostgreSQL | Persiste os dados usados pela API. A imagem observada nas duas composições é `postgres:15`; a API usa Npgsql e a conexão recebe host `db` dentro da rede do Compose. | [`docker-compose-dev.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-dev.yml), [`docker-compose-prod.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-prod.yml), [`backend/LabSolos-Server-DotNet8/Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs) |
| Caddy | Entrada pública da produção. Publica 80/443, encaminha `/api/*` para `backend:8080` e as outras rotas para `frontend:80`, além de aplicar cabeçalhos de segurança definidos no arquivo. Não participa do Compose de desenvolvimento. | [`Caddyfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/Caddyfile), [`docker-compose-prod.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-prod.yml) |
| SMTP | Serviço externo consumido pela API para envio de e-mail. Host, porta, usuário, senha e remetente são injetados nas configurações `Email:*`; não há contêiner SMTP definido nas composições. | [`backend/LabSolos-Server-DotNet8/Services/EmailService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/EmailService.cs), [`docker-compose-dev.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-dev.yml) |
| Atualização por release | Consulta a release estável, valida SemVer e a configuração Compose, verifica manifestos de imagem, faz `pull`/recriação, consulta a saúde HTTP e grava a versão implantada. Em falha, tenta retornar às imagens da versão anterior válida. | [`infra/oci/scripts/bootstrap-app.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/bootstrap-app.sh), [`infra/oci/scripts/update-from-github.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/update-from-github.sh), [`infra/oci/scripts/deploy-release.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/deploy-release.sh), [`infra/oci/scripts/install-auto-update.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/install-auto-update.sh), [`infra/oci/systemd/labon-update.service`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/systemd/labon-update.service) |

## Modelo físico de dados

### Escopo do DER e relação com o código

O DER abaixo representa as sete tabelas de domínio materializadas pelo snapshot do EF: `Usuarios`, `Produtos`, `Lotes`, `Emprestimos`, `ProdutosEmprestados`, `Notificacoes` e `LogsAuditoria`. A conferência foi feita contra [`AppDbContext.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Data/Context/AppDbContext.cs), os modelos e [`AppDbContextModelSnapshot.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Data/Migrations/AppDbContextModelSnapshot.cs), sempre na referência completa `790ee6bd8a1a32ff7e5519d591b73931f537657b`. O snapshot registra o `ProductVersion` do EF como `9.0.19`; essa informação identifica o artefato de modelagem, não cria uma tabela ou uma entidade adicional.

O diagrama é deliberadamente compacto: mostra cada tabela física, suas chaves e discriminadores; o dicionário logo abaixo lista todos os campos, tipos relacionais, nulabilidade e significado. As cardinalidades seguem as nulabilidades e os `DeleteBehavior` do snapshot, não apenas os nomes das propriedades C#.

```mermaid
erDiagram
    Usuarios {
        int Id PK
        int TipoUsuario "0 Administrador; 1 Academico; 2 Comum"
        int ResponsavelId FK
    }
    Produtos {
        int Id PK
        int Tipo "0 Quimico; 1 Vidraria; 2 Outro"
        int LoteId FK
    }
    Lotes {
        int Id PK
    }
    Emprestimos {
        int Id PK
        int SolicitanteId FK
        int AprovadorId FK
    }
    ProdutosEmprestados {
        int EmprestimoId PK, FK
        int ProdutoId PK, FK
        int Quantidade
    }
    Notificacoes {
        int Id PK
        int UsuarioId FK
    }
    LogsAuditoria {
        int Id PK
        int UsuarioId FK
    }

    Usuarios ||--o{ Emprestimos : solicita
    Usuarios o|--o{ Emprestimos : aprova
    Usuarios o|--o{ Usuarios : responsavel
    Lotes o|--o{ Produtos : agrupa
    Emprestimos ||--o{ ProdutosEmprestados : possui
    Produtos ||--o{ ProdutosEmprestados : participa
    Usuarios o|--o{ Notificacoes : recebe
    Usuarios o|--o{ LogsAuditoria : origina
```

### Leitura do modelo e herança

- `Usuario`, `Administrador` e `Academico` usam TPH: a tabela física é `Usuarios` e `TipoUsuario` discrimina `Administrador=0`, `Academico=1` e `Comum=2`. `Administrador` não acrescenta colunas; `Academico` acrescenta `Instituicao`, `Cidade` e `Curso` na mesma tabela. Não há tabelas `Administradores` ou `Academicos` no snapshot, embora existam `DbSet`s e classes C#.
- `Produto`, `Quimico` e `Vidraria` também usam TPH: a tabela física é `Produtos` e `Tipo` discrimina `Quimico=0`, `Vidraria=1` e `Outro=2`. Os campos específicos das duas subclasses são colunas da tabela única; não há tabelas físicas separadas.
- `ProdutoEmprestado` é uma classe de associação com dados próprios (`Quantidade`) e corresponde à tabela `ProdutosEmprestados`, cuja chave é composta. O nome singular da classe não cria uma tabela adicional.
- `Dependente` e `Dependentes` aparecem como classes no diretório de modelos, mas não são entidades configuradas no snapshot e não devem ser tratados como tabelas deste DER.
- `__EFMigrationsHistory` é uma tabela técnica criada pelo EF para registrar migrações aplicadas. Ela não é uma entidade de domínio e não aparece entre as sete tabelas do DER. O procedimento de bancos novos e legados está no [`README de migrações`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Data/Migrations/README.md).

### Cardinalidades e regras de exclusão

| Relação física | FK e nulabilidade | Cardinalidade documentada | Exclusão no modelo EF |
|---|---|---|---|
| `Usuarios` → `Emprestimos` como solicitante | `Emprestimos.SolicitanteId` é `integer` não nulo | Cada empréstimo tem exatamente um solicitante; um usuário pode solicitar zero ou muitos empréstimos | `Restrict`: não exclui o usuário enquanto a relação existir |
| `Usuarios` → `Emprestimos` como aprovador | `Emprestimos.AprovadorId` é `integer` nulo | Um empréstimo pode não ter aprovador ou ter um; um usuário pode aprovar zero ou muitos | `Restrict` |
| `Usuarios` → `Usuarios` como responsável | `Usuarios.ResponsavelId` é `integer` nulo | Cada usuário pode ter zero ou um responsável; um responsável pode ter zero ou muitos dependentes | `Restrict` |
| `Lotes` → `Produtos` | `Produtos.LoteId` é `integer` nulo | Cada produto pode não ter lote ou ter um; um lote pode agrupar zero ou muitos produtos | `SetNull`: a exclusão do lote remove somente a referência do produto |
| `Emprestimos` → `ProdutosEmprestados` | `ProdutosEmprestados.EmprestimoId` é `integer` não nulo | Cada linha associativa pertence a exatamente um empréstimo; um empréstimo pode ter zero ou muitos itens | `Cascade`: remove as linhas associativas do empréstimo |
| `Produtos` → `ProdutosEmprestados` | `ProdutosEmprestados.ProdutoId` é `integer` não nulo | Cada linha associativa referencia exatamente um produto; um produto pode aparecer em zero ou muitos empréstimos | `Cascade`: remove as linhas associativas do produto |
| `Usuarios` → `Notificacoes` | `Notificacoes.UsuarioId` é `integer` nulo | Uma notificação pode ser global, sem usuário, ou pertencer a um usuário; um usuário pode ter zero ou muitas | `Cascade`: ao excluir um usuário, suas notificações relacionadas são removidas |
| `Usuarios` → `LogsAuditoria` | `LogsAuditoria.UsuarioId` é `integer` nulo | Um log pode ser anônimo ou apontar para um usuário; um usuário pode ter zero ou muitos logs | `SetNull`: preserva o log e remove somente a referência |

As relações opcionais são as cinco FKs nulas indicadas no snapshot: `AprovadorId`, `ResponsavelId`, `LoteId`, `Notificacoes.UsuarioId` e `LogsAuditoria.UsuarioId` são opcionais no domínio; as duas FKs da tabela associativa e `SolicitanteId` são obrigatórias. Em particular, o nome `UsuarioId` não torna `Notificacao.UsuarioId` obrigatório: a configuração e o snapshot permitem notificações globais.

## Dicionário de dados

Os tipos abaixo são os tipos de armazenamento registrados pelo provedor PostgreSQL no snapshot. `PK` identifica a chave primária; `FK → tabela.coluna` identifica a chave estrangeira. Enumerações C# são persistidas como `integer` sem conversão textual. Nenhuma linha de exemplo ou valor de credencial é reproduzida.

### Tabela `Usuarios`

| Coluna | Armazenamento | Nulabilidade | Chave/discriminador | Significado |
|---|---|---|---|---|
| `Id` | `integer` identity | não nulo | PK | Identificador do usuário. |
| `NomeCompleto` | `text` | não nulo | — | Nome exibido e associado à conta. |
| `Email` | `text` | não nulo | — | Endereço usado pela conta; nenhum endereço real é documentado aqui. |
| `SenhaHash` | `text` | não nulo | — | Hash persistido da senha; o valor da credencial não pertence à documentação. |
| `Telefone` | `text` | nulo | — | Telefone opcional informado no cadastro. |
| `DataIngresso` | `date` | nulo | — | Data de ingresso, derivada de `DateOnly?`. |
| `NivelUsuario` | `integer` | não nulo | Enum `NivelUsuario` | Nível de autorização/apresentação (`Administrador`, `Mentor`, `Mentorado`, `Comum`). |
| `TipoUsuario` | `integer` | não nulo | Discriminador TPH: `0` `Administrador`, `1` `Academico`, `2` `Comum` | Define a classe C# materializada na tabela única. |
| `Status` | `integer` | não nulo | Enum `StatusUsuario` | Estado da conta (`Pendente`, `Habilitado`, `Bloqueado`, `Desabilitado`). |
| `ResponsavelId` | `integer` | nulo | FK → `Usuarios.Id` | Responsável opcional no autorrelacionamento. |
| `ExigeTrocaSenha` | `boolean` | não nulo | Default `false` | Indica se o próximo fluxo de acesso exige troca de senha. |
| `VersaoSessao` | `bigint` | não nulo | Concorrência; default `0` | Versão usada para invalidar/conciliar sessões; não é um segredo. |
| `TokenRedefinicaoHash` | `text` | nulo | — | Hash de token de redefinição, quando existente; não expor token nem hash. |
| `TokenExpiracao` | `timestamp with time zone` | nulo | — | Expiração opcional associada ao fluxo de redefinição. |
| `Instituicao` | `text` | não nulo no snapshot | Campo de `Academico` em TPH | Instituição do acadêmico; fica na tabela `Usuarios` e é interpretado conforme `TipoUsuario`. |
| `Cidade` | `text` | nulo | Campo de `Academico` em TPH | Cidade do acadêmico. |
| `Curso` | `text` | nulo | Campo de `Academico` em TPH | Curso do acadêmico. |

`Administrador` não possui campos exclusivos no snapshot. A nulabilidade de `Instituicao` acima é a do armazenamento registrado, ainda que o campo seja semanticamente específico das linhas discriminadas como `Academico`.

### Tabela `Produtos`

| Coluna | Armazenamento | Nulabilidade | Chave/discriminador | Significado |
|---|---|---|---|---|
| `Id` | `integer` identity | não nulo | PK | Identificador do produto. |
| `Catmat` | `text` | nulo | — | Código CATMAT opcional. |
| `NomeProduto` | `text` | não nulo | — | Nome do produto. |
| `Fornecedor` | `text` | nulo | — | Fornecedor opcional. |
| `Tipo` | `integer` | não nulo | Discriminador TPH: `0` `Quimico`, `1` `Vidraria`, `2` `Outro` | Define a classe C# materializada na tabela única. |
| `Quantidade` | `real` | não nulo | — | Quantidade disponível. |
| `QuantidadeMinima` | `real` | não nulo | — | Limite de estoque usado para acompanhamento. |
| `UnidadeMedida` | `integer` | não nulo | Enum `UnidadeMedida` | Unidade da quantidade (`Litro`, `Mililitro`, `MetroCubico`, `Grama`, `Quilograma`, `Tonelada`, `CentimetroCubico`, `Miligrama`, `Unidade`, `Metro`, `Centimetro`, `Milimetro`, `Outro`, `Indefinido`, `NaoAplicavel`). |
| `DataFabricacao` | `timestamp with time zone` | nulo | — | Data de fabricação, quando informada. |
| `DataValidade` | `timestamp with time zone` | nulo | — | Data de validade, quando aplicável. |
| `LocalizacaoProduto` | `text` | nulo | — | Localização física ou lógica opcional. |
| `Status` | `integer` | não nulo | Enum `StatusProduto` | Estado do produto (`Disponivel`, `EmUso`, `Danificado`, `Emprestado`, `Esgotado`, `Vencido`, `Perdido`, `Solicitado`, `Indefinido`). |
| `UltimaModificacao` | `timestamp with time zone` | não nulo | — | Instante da última modificação registrada. |
| `LoteId` | `integer` | nulo | FK → `Lotes.Id` | Lote opcional; fica nulo quando o lote é excluído. |
| `EstadoFisico` | `integer` | nulo | Campo de `Quimico` em TPH; enum `EstadoFisico` | Estado físico opcional do químico. |
| `Cor` | `integer` | não nulo no snapshot | Campo de `Quimico` em TPH; enum `Cor` | Cor do químico conforme o modelo. |
| `Odor` | `integer` | não nulo no snapshot | Campo de `Quimico` em TPH; enum `Odor` | Odor classificado do químico. |
| `Densidade` | `real` | nulo | Campo de `Quimico` em TPH | Densidade opcional. |
| `PesoMolecular` | `real` | nulo | Campo de `Quimico` em TPH | Peso molecular opcional. |
| `GrauPureza` | `text` | nulo | Campo de `Quimico` em TPH | Grau de pureza opcional. |
| `FormulaQuimica` | `text` | nulo | Campo de `Quimico` em TPH | Fórmula química opcional. |
| `Grupo` | `integer` | não nulo no snapshot | Campo de `Quimico` em TPH; enum `Grupo` | Grupo químico (`Acido`, `Base`, `Oxido`, `Sal`, `Hidroxido`, `Outros`, `Indefinido`). |
| `Material` | `integer` | não nulo no snapshot | Campo de `Vidraria` em TPH; enum `MaterialVidraria` | Material da vidraria. |
| `Formato` | `integer` | não nulo no snapshot | Campo de `Vidraria` em TPH; enum `FormatoVidraria` | Formato da vidraria. |
| `Altura` | `integer` | não nulo no snapshot | Campo de `Vidraria` em TPH; enum `AlturaVidraria` | Faixa de altura da vidraria. |
| `Capacidade` | `real` | nulo | Campo de `Vidraria` em TPH | Capacidade opcional. |
| `Graduada` | `boolean` | nulo | Campo de `Vidraria` em TPH | Indica opcionalmente se a vidraria é graduada. |

### Tabela `Lotes`

| Coluna | Armazenamento | Nulabilidade | Chave/discriminador | Significado |
|---|---|---|---|---|
| `Id` | `integer` identity | não nulo | PK | Identificador do lote. |
| `CodigoLote` | `text` | não nulo | — | Código do lote. |
| `Fornecedor` | `text` | nulo | — | Fornecedor associado ao lote, quando informado. |
| `DataFabricacao` | `timestamp with time zone` | nulo | — | Data de fabricação do lote. |
| `DataValidade` | `timestamp with time zone` | nulo | — | Data de validade do lote. |
| `DataEntrada` | `timestamp with time zone` | nulo | — | Data de entrada do lote no laboratório. |

### Tabela `Emprestimos`

| Coluna | Armazenamento | Nulabilidade | Chave/discriminador | Significado |
|---|---|---|---|---|
| `Id` | `integer` identity | não nulo | PK | Identificador do empréstimo. |
| `AprovadorId` | `integer` | nulo | FK → `Usuarios.Id`; `Restrict` | Usuário que aprovou, quando já houver aprovação. |
| `DataAprovacao` | `timestamp with time zone` | nulo | — | Instante da aprovação, se existente. |
| `DataDevolucao` | `timestamp with time zone` | nulo | — | Instante efetivo da devolução, quando concluída. |
| `DataPrevistaDevolucao` | `timestamp with time zone` | nulo | — | Prazo previsto para a devolução. |
| `DataRealizacao` | `timestamp with time zone` | não nulo | — | Instante de realização/registro da solicitação. |
| `SolicitanteId` | `integer` | não nulo | FK → `Usuarios.Id`; `Restrict` | Usuário que solicitou o empréstimo. |
| `Status` | `integer` | não nulo | Enum `StatusEmprestimo` | Estado (`Pendente`, `Aprovado`, `EmAndamento`, `Rejeitado`). |

### Tabela `ProdutosEmprestados`

| Coluna | Armazenamento | Nulabilidade | Chave/discriminador | Significado |
|---|---|---|---|---|
| `EmprestimoId` | `integer` | não nulo | PK composta e FK → `Emprestimos.Id`; `Cascade` | Primeiro componente da associação e empréstimo obrigatório. |
| `ProdutoId` | `integer` | não nulo | PK composta e FK → `Produtos.Id`; `Cascade` | Segundo componente da associação e produto obrigatório. |
| `Quantidade` | `integer` | não nulo | — | Quantidade do produto incluída no empréstimo. |

### Tabela `Notificacoes`

| Coluna | Armazenamento | Nulabilidade | Chave/discriminador | Significado |
|---|---|---|---|---|
| `Id` | `integer` identity | não nulo | PK | Identificador da notificação. |
| `DataCriacao` | `timestamp with time zone` | não nulo | — | Instante de criação. |
| `DataLeitura` | `timestamp with time zone` | nulo | — | Instante da leitura, se lida. |
| `Lida` | `boolean` | não nulo | — | Indica se foi marcada como lida. |
| `LinkAcao` | `text` | nulo | — | Link opcional para a ação relacionada. |
| `Mensagem` | `text` | não nulo | — | Corpo da notificação. |
| `ReferenciaId` | `integer` | nulo | Não é FK no snapshot | Identificador opcional de um objeto relacionado. |
| `Tipo` | `integer` | não nulo | Enum `TipoNotificacao` | Categoria da notificação (`EstoqueBaixo`, `ProdutoVencido`, `ProdutoProximoVencimento`, `SolicitacaoCadastro`, `SolicitacaoEmprestimo`, `NovoEmprestimo`, `SolicitacaoUsuario`, `EmprestimoAprovado`, `EmprestimoRejeitado`, `CadastroAprovado`, `CadastroRejeitado`, `Sistema`, `Geral`). |
| `TipoReferencia` | `text` | nulo | — | Tipo textual opcional do objeto indicado por `ReferenciaId`. |
| `Titulo` | `text` | não nulo | — | Título da notificação. |
| `UsuarioId` | `integer` | nulo | FK → `Usuarios.Id`; `Cascade` | Destinatário opcional; nulo representa notificação global. |

### Tabela `LogsAuditoria`

| Coluna | Armazenamento | Nulabilidade | Chave/discriminador | Significado |
|---|---|---|---|---|
| `Id` | `integer` identity | não nulo | PK | Identificador do evento de auditoria. |
| `Acao` | `character varying(50)` | não nulo | — | Descrição curta da ação. |
| `DadosRequisicao` | `character varying(2000)` | nulo | — | Dados serializados da requisição, quando registrados. |
| `DadosResposta` | `character varying(1000)` | nulo | — | Dados serializados da resposta, quando registrados. |
| `DataHora` | `timestamp with time zone` | não nulo | — | Instante do evento. |
| `Detalhes` | `character varying(500)` | nulo | — | Detalhes complementares. |
| `EnderecoIP` | `character varying(45)` | não nulo | — | Endereço de origem do evento. |
| `MotivoSuspeita` | `character varying(1000)` | nulo | — | Justificativa opcional de suspeita. |
| `NivelRisco` | `integer` | não nulo | Enum `NivelRiscoAuditoria` | Classificação (`Baixo`, `Medio`, `Alto`, `Critico`). |
| `Origem` | `character varying(100)` | nulo | — | Origem informada (`Web`, `Mobile`, `API` etc.), quando disponível. |
| `Recurso` | `character varying(100)` | não nulo | — | Recurso afetado. |
| `Suspeita` | `boolean` | não nulo | — | Marca de comportamento suspeito. |
| `TempoSessao` | `interval` | nulo | — | Duração de sessão, quando mensurada. |
| `TentativasAcesso` | `integer` | nulo | — | Número opcional de tentativas associadas ao evento. |
| `TipoAcao` | `integer` | não nulo | Enum `TipoAcaoAuditoria` | Categoria detalhada da ação de auditoria. |
| `UserAgent` | `character varying(500)` | nulo | — | Identificador do cliente HTTP, quando disponível. |
| `UsuarioId` | `integer` | nulo | FK → `Usuarios.Id`; `SetNull` | Usuário associado; nulo permite auditoria anônima. |

### Fontes e limites do dicionário

As propriedades e relações foram conferidas em [`AppDbContext.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Data/Context/AppDbContext.cs), os campos base em [`Usuario.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Usuario.cs), [`Produto.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Produto.cs), [`Lote.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Lote.cs), [`Emprestimo.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Emprestimo.cs), [`EmprestimoProduto.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/EmprestimoProduto.cs), [`Notificacao.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Notificacao.cs) e [`LogAuditoria.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/LogAuditoria.cs). Os campos específicos e discriminadores foram conferidos em [`Administrador.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Administrador.cs), [`Academico.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Academico.cs), [`Quimico.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Quimico.cs) e [`Vidraria.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Models/Vidraria.cs). Os tipos enumerados e seus valores nominais estão em [`TipoUsuario.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/TipoUsuario.cs), [`TipoProduto.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/TipoProduto.cs), [`NivelUsuario.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/NivelUsuario.cs), [`StatusUsuario.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/StatusUsuario.cs), [`StatusProduto.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/StatusProduto.cs), [`UnidadeMedida.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/UnidadeMedida.cs), [`EstadoFisico.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/EstadoFisico.cs), [`Cor.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/Cor.cs), [`Odor.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/Odor.cs), [`Grupo.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/Grupo.cs), [`MaterialVidraria.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/MaterialVidraria.cs), [`FormatoVidraria.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/FormatoVidraria.cs), [`AlturaVidraria.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/AlturaVidraria.cs), [`TipoNotificacao.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/TipoNotificacao.cs), [`StatusEmprestimo.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/StatusEmprestimo.cs), [`NivelRiscoAuditoria.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/NivelRiscoAuditoria.cs) e [`TipoAcaoAuditoria.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Enums/TipoAcaoAuditoria.cs). A nulabilidade, os tipos relacionais, as chaves, os índices e as regras de exclusão estão no snapshot.

Este dicionário descreve o esquema implementado na referência, não registros atuais, valores de configuração, credenciais, tokens ou dados pessoais. `DataIngresso` permanece `date`; `TokenRedefinicaoHash`, `ExigeTrocaSenha` e `VersaoSessao` são documentados como metadados de ciclo de vida, sem expor seus valores. Uma alteração posterior do modelo, de uma migração ou da referência da aplicação exige nova conferência do DER.

## Desenvolvimento

O arquivo [`docker-compose-dev.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-dev.yml) constrói localmente as imagens de `frontend` e `backend` e usa `postgres:15`. Ele publica no host as portas informadas por `FRONTEND_PORT`, `BACKEND_PORT` e `DB_PORT`; por isso, a pessoa que executa o ambiente deve escolher portas livres e manter o endereço configurado em `VITE_API_URL` coerente com o acesso do navegador.

Há duas redes Docker:

- `public_network`: conecta `frontend` e `backend` aos serviços que precisam receber tráfego da aplicação; o frontend é publicado no host e o backend também é publicado diretamente nessa composição.
- `private_network`: conecta `backend` e `db`; o PostgreSQL também publica `DB_PORT` no host para facilitar o desenvolvimento local, mas a comunicação entre os contêineres usa `db:5432`.

O volume `pg_data` preserva o banco entre reinícios. Os nomes de contêineres de desenvolvimento são fixos (`frontend`, `backend` e `database`), portanto ambientes simultâneos podem colidir mesmo com projetos Compose diferentes. Isso é uma característica operacional do arquivo atual, não uma promessa de isolamento completo.

## Produção

O arquivo [`docker-compose-prod.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-prod.yml) usa:

- `caddy:2.10-alpine` como proxy público, com portas TCP 80/443 e UDP 443;
- imagens versionadas do GHCR para frontend e backend, com `LABON_IMAGE_VERSION` obrigatório;
- `frontend` e `backend` apenas com `expose`, sem publicação direta de portas no host;
- PostgreSQL somente na rede privada, com `pg_data`;
- `caddy_data` e `caddy_config` para os dados e a configuração do Caddy;
- limites de memória, `no-new-privileges` e rotação limitada de logs nos quatro serviços.

O [`Caddyfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/Caddyfile) usa `APP_DOMAIN` como endereço, encaminha somente caminhos que começam com `/api/` para `backend:8080` e encaminha as demais rotas para `frontend:80`. Os detalhes de DNS, emissão/renovação de certificados e o SMTP real dependem do ambiente externo e não são considerados validados apenas pela leitura da composição.

O bootstrap e o atualizador da OCI usam um arquivo `.env` local à VM, com permissões restritas, e imagens públicas versionadas. O procedimento canônico está em [`infra/oci/README.md`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/README.md). O rollback descrito pelos scripts restaura a versão das imagens e não desfaz migrações nem restaura dados do PostgreSQL.

## Redes e fronteiras de confiança

| Fronteira | Elementos | Implicação |
|---|---|---|
| Entrada pública de produção | Navegador → Caddy em `APP_DOMAIN` → frontend ou API | É o limite público da implantação. O Caddy termina o fluxo de entrada e aplica os cabeçalhos configurados; a proteção efetiva de DNS/TLS deve ser conferida no ambiente. |
| Rede pública Docker | Caddy, frontend e backend em produção; frontend e backend em desenvolvimento | Transporta requisições da aplicação. Em produção, frontend e backend não precisam publicar portas no host. |
| Rede privada Docker | Backend → PostgreSQL | O banco não é encaminhado pelo Caddy e não é destino de chamadas do navegador. |
| Administração da VM | Operador autorizado, systemd, Docker Compose e arquivos locais de implantação | Controla releases, arquivo `.env`, volumes e estado da versão. O Terraform documenta SSH restrito ao `admin_cidr`; os segredos permanecem fora da Wiki. |
| Serviços externos | SMTP, GitHub API/Releases, GHCR e DNS/TLS | São dependências fora dos contêineres. A disponibilidade ou a entrega de e-mail não é garantida por um `config` do Compose ou por um health check HTTP simples. |

## `/health` e `/api/System/health`

As duas rotas são diferentes e não devem ser usadas como sinônimos:

| Rota | Implementação | Caminho de acesso e significado |
|---|---|---|
| `/health` | `app.MapHealthChecks("/health")` em `Program.cs`, usando o pipeline de health checks do ASP.NET Core. | É uma rota do backend diretamente no Kestrel. O Caddy não a encaminha para o backend, pois seu matcher de API cobre `/api/*`; em produção, uma requisição pública a `/health` cai na regra geral do frontend. Em desenvolvimento, pode ser consultada diretamente na porta publicada do backend. |
| `/api/System/health` | `SystemController.VerificarSaudeDoSistema()` responde `200` com `{ status: "healthy 1.0" }`. | É uma rota de controlador sob `/api/`, portanto o Caddy a encaminha para `backend:8080`. O script de release consulta exatamente esta rota através do proxy, além de verificar que o frontend responde. O retorno é uma verificação HTTP simples: não comprova sozinho consultas ao PostgreSQL, login, migrações ou entrega SMTP. |

As fontes são [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs), [`SystemController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/SystemController.cs), [`Caddyfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/Caddyfile) e [`deploy-release.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/deploy-release.sh).

## Atualização por release

O fluxo implementado é:

1. O serviço systemd executa `update-from-github.sh` na VM, que consulta a release estável do repositório `ifpebj-ti/lab-solos`.
2. O script valida a tag SemVer e chama `deploy-release.sh` somente quando a versão não coincide com o estado registrado.
3. O deploy confere a existência do Compose e do `.env`, verifica a versão do Compose, executa `compose config --quiet` e inspeciona os manifestos das imagens frontend/backend antes de alterar os serviços.
4. A composição faz `pull` das imagens de frontend/backend e recria `db`, `frontend`, `backend` e `proxy`. A verificação posterior testa o frontend pela rede interna e consulta `/api/System/health` com o proxy.
5. Depois de sucesso, o script grava a versão em `.deployed-version` e no `.env`. Se a atualização falhar e houver uma versão anterior SemVer válida, tenta fazer `pull`, recriar a composição com essa versão e só grava o rollback se a verificação de saúde passar.

Esse rollback é de imagens e estado de release. Ele não reverte o PostgreSQL, não desfaz uma migração EF e não recupera automaticamente dados; esses limites estão registrados em [`infra/oci/README.md`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/README.md) e devem ser tratados pelo procedimento de banco correspondente.

## Decisões registradas

| Decisão | Motivo e estado |
|---|---|
| Caddy somente na produção | O Compose de desenvolvimento expõe frontend e backend diretamente; o Compose de produção concentra a entrada pública no Caddy. Não há evidência de proxy Caddy na composição de desenvolvimento. |
| Nginx serve a SPA e não a API | O `nginx.conf` contém `try_files` para a SPA e não possui `proxy_pass`. A API é chamada pelo navegador conforme `VITE_API_URL`; em produção o Caddy faz o roteamento externo de `/api/*`. |
| Configuração de API em runtime no frontend | O entrypoint gera `env.js` com `envsubst`, e `BaseApi.tsx` dá precedência a `window.env` sobre a variável compilada. Isso permite configurar a URL sem afirmar que o bundle é reconstruído no deploy. |
| Duas redes no Compose | Backend e banco compartilham a rede privada; o backend também participa da rede pública para receber o proxy. O banco não é incluído no caminho público em produção. |
| Dois health checks com finalidades distintas | `/health` é o endpoint nativo de health checks do ASP.NET Core; `/api/System/health` é o endpoint do controlador usado pelo atualizador através do Caddy. Nenhum dos dois, isoladamente, é evidência de entrega SMTP ou de um roteiro funcional completo. |
| Rollback limitado à release | Os scripts tentam reverter imagens quando a checagem HTTP falha, mas não revertem o banco. A documentação de migrações e backup continua sendo a fonte para recuperação de dados. |
| DER físico conferido na T008 | A página registra as sete tabelas do snapshot, a herança TPH, as chaves, as cardinalidades e as regras de exclusão; alterações futuras exigem nova conferência da referência. |

## Referências principais

Todas as referências de código desta página apontam para o mesmo SHA completo da aplicação, informado no cabeçalho. A lista abaixo reúne as fontes conferidas lado a lado para esta tarefa:

- [`docker-compose-dev.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-dev.yml) e [`docker-compose-prod.yml`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/docker-compose-prod.yml): serviços, imagens, redes, portas, volumes e dependências.
- [`Caddyfile`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/Caddyfile): domínio, roteamento e cabeçalhos do proxy.
- [`Program.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Program.cs) e [`SystemController.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Controllers/SystemController.cs): composição da API, migração inicial e rotas de saúde.
- [`BaseApi.tsx`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/frontend/src/services/BaseApi.tsx), [`nginx.conf`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/frontend/nginx.conf) e [`entrypoint.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/frontend/docker/entrypoint.sh): resolução da API, serving da SPA e configuração de runtime.
- [`EmailService.cs`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/backend/LabSolos-Server-DotNet8/Services/EmailService.cs): integração SMTP da API.
- [`infra/oci/README.md`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/README.md), [`bootstrap-app.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/bootstrap-app.sh), [`update-from-github.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/update-from-github.sh), [`deploy-release.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/deploy-release.sh), [`install-auto-update.sh`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/scripts/install-auto-update.sh) e [`labon-update.service`](https://github.com/ifpebj-ti/lab-solos/blob/790ee6bd8a1a32ff7e5519d591b73931f537657b/infra/oci/systemd/labon-update.service): bootstrap, atualização, instalação do timer, health check e limites de rollback.

## Limites desta revisão

- Esta página não substitui o guia operacional, o procedimento de migrações ou a revisão reservada de credenciais.
