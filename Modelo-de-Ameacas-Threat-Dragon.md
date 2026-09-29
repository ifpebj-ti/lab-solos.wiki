# Modelo de Ameaças do LabOn no OWASP Threat Dragon

**Revisão:** 29/09/2026  
**Issue:** [#422 — Documentar modelo de ameaças do LabOn no Threat Dragon](https://github.com/ifpebj-ti/lab-solos/issues/422)  
**Arquivo importável:** [labon-threat-model.json](https://github.com/ifpebj-ti/lab-solos/blob/3e2be2dbe0fbd43b5c42f59c7533b5506b503672/security/threat-models/labon-threat-model.json)

Esta página documenta a versão estruturada do modelo de ameaças do LabOn. O JSON contém os elementos, fluxos e ameaças para abrir e revisar no OWASP Threat Dragon.

## Escopo e limites

O modelo cobre a aplicação web e o caminho de publicação em produção: frontend React/Vite servido por Nginx, Caddy como proxy TLS, API ASP.NET Core 8, PostgreSQL 15 em Docker/OCI, SMTP opcional, GitHub Actions, GitHub Releases/GHCR e a VM de implantação.

A análise é estática, baseada no código e nas configurações do repositório. As configurações efetivas de OCI, GitHub, SMTP e e-mail, a rede de produção, os backups, o monitoramento e os procedimentos operacionais não foram confirmados. As classificações de severidade e estado são uma linha de base para revisão; não representam auditoria dinâmica nem comprovam que um controle está ativo em produção.

## Diagramas

| Diagrama | Cobertura |
|---|---|
| **Runtime — acesso, API e dados** | Visitantes e usuários, navegador, borda pública, frontend, API, autenticação e autorização, PostgreSQL, auditoria, SMTP e segredos de implantação. |
| **Build e implantação — GitHub, GHCR e OCI** | Repositório e releases, GitHub Actions, publicação e consumo de imagens, credenciais de implantação, VM OCI, Docker Compose e atualização/rollback. |

Os dois diagramas usam a abordagem STRIDE e mostram fronteiras de confiança e fluxos de dados.

## Registro de ameaças

O arquivo contém **25 registros**: 17 no diagrama de runtime e 8 no diagrama de build e implantação. Na linha de base atual, **19 estão como Open** e **6 como Mitigated**. O estado “Mitigated” registra a avaliação feita a partir do código/configuração observado; deve ser revisto quando a implantação ou seus controles mudarem.

Ameaças abertas que merecem atenção na revisão do modelo:

- Acesso horizontal a empréstimos ou usuários pela manipulação de IDs.
- Código ou token de redefinição de senha registrado nos logs de auditoria.
- JWT que permanece válido após logout no navegador.
- Swagger exposto em produção, CORS amplo e endpoint de teste de e-mail acessível publicamente.
- Ausência de limitação explícita de tentativas de login e redefinição; falta de evidência de backup automatizado.
- Segredos no ambiente de produção e tráfego interno sem criptografia entre alguns componentes.
- Integridade da cadeia de release, validação de digest/assinatura das imagens e proteção das credenciais usadas na implantação.
- Rollback de imagem que não reverte migrações do banco.

O modelo marca como mitigados, entre outros itens, a exposição direta do PostgreSQL à Internet, a falsificação de JWT e a interceptação no acesso público HTTPS. Essas marcações precisam permanecer vinculadas às configurações e controles que as sustentam.

## Abrir no Threat Dragon

1. Abra o OWASP Threat Dragon e, na tela inicial, selecione **Import JSON**.
2. Abra o [arquivo do modelo](https://github.com/ifpebj-ti/lab-solos/blob/3e2be2dbe0fbd43b5c42f59c7533b5506b503672/security/threat-models/labon-threat-model.json), copie todo o conteúdo JSON e cole na área de importação.
3. Confirme a importação e abra os diagramas **Runtime** ou **Build e implantação** para explorar os componentes, fluxos e ameaças.

## Manutenção

Revise o modelo quando houver mudanças na arquitetura, autenticação, autorização, auditoria, rede, imagens de contêiner ou processo de implantação. Confirme os controles operacionais junto ao ambiente antes de alterar o estado de uma ameaça para “Mitigated”.
