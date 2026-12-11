# Releases e Exceções Históricas

**Revisão:** 10/12/2026  
**Issue:** [#562 — Reconciliar tags e releases históricas](https://github.com/ifpebj-ti/lab-solos/issues/562)  
**Origem da matriz:** [#491](https://github.com/ifpebj-ti/lab-solos/issues/491), com inventário em [T003](https://github.com/ifpebj-ti/lab-solos/blob/8b161a347f7acc577ccccdff34479f9415c6cc83/.codex/docs/specs/rastreabilidade-de-releases/evidencias/T003.md) e disposição em [T004](https://github.com/ifpebj-ti/lab-solos/blob/8b161a347f7acc577ccccdff34479f9415c6cc83/.codex/docs/specs/rastreabilidade-de-releases/evidencias/T004.md)

Esta página mostra como cada tag do repositório se relaciona com as [releases do GitHub](https://github.com/ifpebj-ti/lab-solos/releases) e com as imagens publicadas. Toda tag tem uma release publicada ou aparece na matriz de exceções abaixo. O mesmo resumo está na seção "Exceções históricas" do [CHANGELOG](https://github.com/ifpebj-ti/lab-solos/blob/develop/CHANGELOG.md).

As tags a partir de `2.0.4` usam SemVer sem prefixo `v` e todas têm release publicada. O CHANGELOG registra as versões a partir de `2.7.0`; as anteriores continuam consultáveis nas próprias releases. As tags mais antigas vieram de fluxos anteriores e têm as lacunas registradas aqui.

## Estado conferido

A fotografia foi tirada em `2026-12-10T23:27:25Z` (UTC), antes de qualquer mudança, com `gh release list` e a lista de tags da API do GitHub:

- 31 tags;
- 30 releases, sendo 29 publicadas (uma delas, `1.0.0-beta`, marcada como pré-release) e 1 rascunho (`v1.0.0`);
- 2 tags sem release publicada: `1.0.1` e `v1.0.0`.

## Matriz de exceções

### Tags sem release publicada

| Tag | Commit | Situação encontrada | Imagens | Tratamento na #562 |
| --- | --- | --- | --- | --- |
| `1.0.1` | `695519d` | Tag sem release. | Nenhuma no GHCR. No Docker Hub existem `jrrs1/frontend-labon:1.0.1` (`sha256:66bc62b7…`) e `jrrs1/backend-labon:1.0.1` (`sha256:4c056846…`), atualizadas em 02/05/2025 e sem label de revisão, então não há prova de que correspondem ao commit da tag. | Release histórica [1.0.1 (histórica)](https://github.com/ifpebj-ti/lab-solos/releases/tag/1.0.1) criada sobre a tag existente. As notas avisam que a imagem não está no GHCR. Nenhum arquivo nem imagem nova foi publicado. |
| `v1.0.0` | `8a5aadd` | Release em rascunho ("Jul 7", criada em 02/07/2025), nunca publicada, sem notas e sem arquivos. | Nenhuma no GHCR; a ref não aparece em `jrrs1/*-labon` no Docker Hub. | Rascunho removido. A tag foi preservada e fica documentada apenas nesta matriz. |

A tag `v1.0.0-rebuild` aponta para o mesmo commit de `v1.0.0` e tem release publicada. A grafia `1.0.0` é outra tag, em outro commit (`50397fb`), com release própria. Nenhuma delas é tratada como substituta de `v1.0.0`: grafias diferentes são versões diferentes até prova em contrário.

### Releases publicadas com imagens incompletas ou sem rastreio

| Versão | Situação | Tratamento |
| --- | --- | --- |
| `1.0.0` | Release publicada. Imagens GHCR frontend (`sha256:f9819a51…`) e backend (`sha256:76cef9dc…`) sem label de revisão; o commit difere do de `v1.0.0`. | Mantida sem alteração. |
| `2.0.0` | Release publicada. Falta a imagem GHCR do frontend; o backend (`sha256:e1d7b9d8…`) não tem label de revisão. | Mantida; a imagem ausente não é reconstruída. |
| `2.0.1` | Release publicada. Falta a imagem GHCR do backend; o frontend (`sha256:b04e2a3c…`) não tem label de revisão. | Mantida; a imagem ausente não é reconstruída. |
| `2.0.2` | Release publicada. Falta a imagem GHCR do backend; o frontend (`sha256:ac13420d…`) não tem label de revisão. | Mantida; a imagem ausente não é reconstruída. |

### Imagens GHCR órfãs (sem tag nem release)

| Versão da imagem | Imagens | Tratamento |
| --- | --- | --- |
| `2.0.3` | Frontend `sha256:b60154c1…`, manifest único. Não há imagem de backend. | Apenas documentada. |
| `2.1.0` | Índices multiplataforma de frontend (`sha256:4da61858…`) e backend (`sha256:c41d2f85…`), ambos com a revisão `dbbf100`, que existe como commit mas não tem tag nem release. | Apenas documentada. A revisão coincidente não prova que houve uma versão `2.1.0`. |

Apagar ou republicar imagens no GHCR é irreversível e ficou fora do escopo. As imagens permanecem como estão e não devem ser usadas como se fossem releases oficiais.

## Tags com release publicada

`1.0.0-beta` (pré-release), `v1.0.0-rebuild`, `v1.1.0`, `v1.1.1`, `v1.2.0`, `1.0.0`, `2.0.0`, `2.0.1`, `2.0.2`, `2.0.4`, `2.0.5`, `2.1.1`, `2.2.0`, `2.3.0`, `2.4.0`, `2.5.0`, `2.6.0`, `2.7.0`, `2.7.1`, `2.7.2`, `2.7.3`, `2.7.4`, `2.7.5`, `2.8.0`, `2.8.1`, `2.9.0`, `2.9.1`, `2.10.0` e `2.11.0`. Com a release histórica de `1.0.1`, são 30 tags com release publicada e uma exceção sem release (`v1.0.0`).

## Reversão

O estado anterior foi registrado na evidência `T011.md` da spec `qualidade-e-releases-unidade-2`, incluindo o JSON completo do rascunho removido. Para desfazer a reconciliação:

- **Rascunho `v1.0.0`:** recriar um rascunho com o título "Jul 7", corpo vazio e alvo `main`, ligado à tag `v1.0.0`. A data de criação original (02/07/2025) não pode ser restaurada.
- **Release `1.0.1`:** apagar a release histórica sem apagar a tag.

## Limites

- A ausência de uma imagem vale só para os registros e as referências consultados; não prova que nenhum artefato existiu em outro canal ou momento.
- Esta página não confirma a origem das imagens antigas. As decisões de manter as lacunas sem reconstrução vêm da disposição aceita na #491 e da decisão de corrigir apenas o que é reversível na #562.
