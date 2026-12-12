# Fontes e revisões

## Contexto e objetivo

Este registro identifica as fontes locais consultadas em 12 de dezembro de 2026. As conclusões descrevem essas revisões, não uma verificação contínua do produto ou do estado de produção. O [manifesto da geração v0](source-manifests/stapi-design-v0.sha256) permite reconhecer sua cópia sem inventar um histórico Git ausente.

## Aplicativo STAPI

- Repositório confirmado pelo remoto: [PI-InfoWeb-CNAT/2026-STAPI](https://github.com/PI-InfoWeb-CNAT/2026-STAPI).
- Branch local analisada: `dev`.
- Commit completo: `e45efd6ec3eb29afd8042c0f86532aa55c969773`.
- Identificador usado nas evidências: `stapi@e45efd6e`.
- Cinco checkouts independentes inspecionados, identificados como `stapi1` a `stapi5`. Todos estavam limpos, com o mesmo HEAD; cada `git worktree list` indicou apenas sua própria cópia. Nenhuma troca de branch foi necessária.
- Distribuição: produto e arquitetura em `stapi1`; fundações em `stapi2`; componentes em `stapi3`; referências positivas em `stapi4`; consultas de relação com o guia em `stapi5`.
- `stapi-status` atualizou as referências remotas durante a seleção, como determina o procedimento local. Não houve checkout, integração de commits, build ou alteração do conteúdo das fontes.

O pedido e registros históricos citam `2026-STEP`. O remoto local já usa `2026-STAPI`; esta pesquisa registra a identidade efetivamente encontrada e preserva nomes antigos de arquivos e símbolos ao citá-los. Não houve renomeação de repositório nesta investigação.

## STAPI Design atual

- Repositório confirmado pelo remoto: [luuuuuqui/stapi-design](https://github.com/luuuuuqui/stapi-design).
- Branch local: `main`.
- Commit completo: `59ba018a1527ca2fd7afe6bb6a0ad2200a640928`.
- Identificador usado nas evidências: `stapi-design@59ba018a`.
- Checkout limpo na inspeção inicial. O material inclui fontes, saída estática gerada e uma prévia independente da homepage.

## STAPI Design v0

- Pasta local `stapi-design-v0`, sem `.git` na cópia disponível. Branch, commit e remoto de origem não puderam ser determinados por essa pasta.
- Identificador de snapshot: `stapi-design-v0@sha256:42e5dd75`.
- SHA-256 completo do manifesto: `42e5dd75aa68147613a497b9318beff7300af086bb136be3671e48b9cd28f86b`.
- [Manifesto](source-manifests/stapi-design-v0.sha256) com 47 arquivos, incluindo fontes, imagens e HTML/CSS/JS. O checksum identifica os bytes examinados; não prova autoria, data de criação ou correspondência com um commit remoto.
- O nome STEP em partes desse material é evidência histórica, não uma indicação de nome futuro para o produto.

## Relato do responsável

O briefing de Lucas, fornecido nesta investigação, é a fonte para origem do produto, experiência de deslocamento de um dos idealizadores, problemas operacionais anteriores, motivação do rebranding, preferências e restrições futuras. Os relatórios distinguem esse relato de fatos comprováveis no código. Não houve entrevistas com outros membros, motoristas, passageiros ou gestores.

A baixa adoção das iniciativas pessoais e o custo de contexto relatado não são métricas extraídas de uso. A estrutura dos repositórios permite avaliar mecanismos que ajudam ou dificultam consulta; não permite medir sozinha a adesão da equipe.

## Repositório de entrega

- Remoto confirmado: [stapibr/rebranding](https://github.com/stapibr/rebranding).
- Branch de trabalho: `main`.
- Base recebida: `4c8814c3dc19f9537671745393cd5cfe962082ce`, contendo `LICENSE`.
- Clone criado no destino solicitado, previamente inexistente. A licença e o histórico inicial foram preservados.
- Somente este repositório recebeu relatórios, commits e push, dentro da autorização expressa do pedido.

## Como localizar uma evidência

`stapi@e45efd6e: src/templates/base.html:1-20` significa arquivo relativo à raiz do aplicativo, na revisão acima. Para abrir no GitHub, use o caminho depois de `/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/` e, se necessário, `#L1-L20`. A mesma regra vale para o commit completo do guia. Não dependa da branch corrente para reproduzir a leitura.

Para v0, use o caminho relativo e o hash correspondente do manifesto. Sem uma cópia com esses bytes, a localização por número de linha pode mudar. O [índice de evidências](evidence-index.md) aponta os símbolos e relatórios em que cada conclusão foi desenvolvida.
