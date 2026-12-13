# Privacidade e LGPD

Atualizado em: 2026-12-13
Responsável: equipe LabOn

> **Situação do aviso:** o Aviso de Privacidade do LabOn (versão 1.1.0) é mantido pela equipe do projeto e foi aprovado pelo responsável pelo projeto LabOn em 2026-12-13. Ele ainda não teve manifestação da Controladoria do IFPE. Esta página resume o aviso e não é parecer jurídico.

## Onde está o aviso

- No sistema: página pública `/privacidade` do LabOn, acessível sem login a partir das telas de login e de cadastro.
- No repositório: [`docs/privacidade/aviso.md`](https://github.com/ifpebj-ti/lab-solos/blob/develop/docs/privacidade/aviso.md), fonte versionada do texto.
- Registro da aprovação: [`docs/privacidade/aprovacao.md`](https://github.com/ifpebj-ti/lab-solos/blob/develop/docs/privacidade/aprovacao.md).
- Procedimento para pedidos de titulares: [`docs/privacidade/procedimento-titulares.md`](https://github.com/ifpebj-ti/lab-solos/blob/develop/docs/privacidade/procedimento-titulares.md).

## Resumo do aviso

- **Controlador:** Instituto Federal de Pernambuco (IFPE), que decide por que e como os dados são usados.
- **Dados tratados:** conta e perfil (nome, e-mail, telefone opcional, papel, instituição, cidade e curso); credenciais, sessões e recuperação de acesso; empréstimos; notificações; troca de e-mail; auditoria, diagnóstico e segurança (inclui endereço IP); logs de infraestrutura.
- **Finalidades:** criar e administrar contas, controlar permissões, entrar no sistema, gerenciar empréstimos e avisos, rastrear ações administrativas e investigar falhas e incidentes.
- **Operadores:** Oracle Cloud Infrastructure (hospedagem da máquina virtual e do banco) e o serviço de e-mail (mensagens de recuperação de acesso e aviso de troca de e-mail). O GitHub (GHCR) só guarda imagens de software. Não há venda de dados.
- **Retenção (critério inicial, tirado do código):** sessões até 60 minutos sem uso e no máximo 8 horas; auditoria obrigatória 365 dias; diagnóstico 30 dias; troca de e-mail com carência de 7 dias; logs de infraestrutura com rotação por tamanho. Para conta, empréstimos, notificações e recuperação de acesso não há prazo geral aprovado.
- **Direitos (LGPD, Art. 18):** confirmação, acesso, correção, anonimização, bloqueio ou eliminação, portabilidade, informação sobre compartilhamento e revogação de consentimento, com os limites legais.

## Canal do titular

O canal oficial do IFPE para pedidos sobre dados pessoais é a Controladoria:

- E-mail: `controladoria@reitoria.ifpe.edu.br`
- [Fala.BR](https://falabr.cgu.gov.br/)
- Em ambos, assunto "Dados Pessoais – LGPD".
- Fonte institucional: [Proteção de Dados (LGPD) — IFPE](https://portal.ifpe.edu.br/acesso-a-informacao/protecao-de-dados-lgpd/).

## Prazos de resposta

Contados do recebimento do pedido e definidos pelo responsável do projeto LabOn, conforme o procedimento:

| Pedido | Prazo |
|---|---|
| Confirmação e acesso | Imediato em formato simplificado, ou declaração completa em até 15 dias (LGPD, Art. 19) |
| Correção | 15 dias |
| Exclusão e anonimização | 30 dias |

Como o IFPE é órgão público, a legislação específica (Art. 23, §3º) pode prevalecer. Se a Controladoria definir outros prazos ou outro fluxo, valem os dela.

## Aprovação e ressalva

- **Aprovador:** responsável pelo projeto LabOn (mantenedor do repositório), em 2026-12-13, versão 1.1.0.
- **Ressalva:** não houve manifestação da Controladoria do IFPE sobre o aviso nem sobre o procedimento. A aprovação do projeto não substitui essa manifestação e não atesta conformidade jurídica.

## O que é protegido hoje

Veja também [Requisitos de Segurança](https://github.com/ifpebj-ti/lab-solos/wiki/Requisitos-de-Seguran%C3%A7a) (RS-05), a [Modelagem de Risco](https://github.com/ifpebj-ti/lab-solos/wiki/Modelagem-de-risco) e o [Guia de Boas Práticas de Desenvolvimento Seguro](https://github.com/ifpebj-ti/lab-solos/wiki/Guia-de-Boas-Pr%C3%A1ticas-de-Desenvolvimento-Seguro).

- Tráfego protegido por TLS.
- Senhas guardadas somente como hash.
- Identificadores de sessão guardados como hash.
- Conteúdo de recuperação de acesso e aviso de troca de e-mail cifrados.
- Os demais dados pessoais não são cifrados por campo no banco. A cifragem de todo o banco em repouso não foi verificada e não é afirmada aqui.
