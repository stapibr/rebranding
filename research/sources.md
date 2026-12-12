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

## Fontes complementares de 12 de dezembro de 2026

A mensagem preparada pelo Muse e encaminhada por Lucas nesta conversa é a fonte dos relatos CR01–CR05 e das interpretações externas avaliadas no [complemento de contexto](context-update.md). Ela esclarece a intenção dos avisos acadêmicos, o foco visual atual, a possibilidade de produto futuro, a composição provável da equipe e a existência de testes. A conversa privada não foi transcrita integralmente. Intenções e previsões não são tratadas como fatos de implementação ou comprovação jurídica.

O documento `stapi@e45efd6e: doc/testes-usuario/testes-usuario.md:1-66`, ligado no `README.md:54-62`, já existia na revisão inicial. Sua ausência nos relatórios iniciais foi uma lacuna da amostragem, não falta de acesso à fonte. O [levantamento UT](user-testing-evidence.md) descreve suas duas sessões registradas e limites.

As consultas de leitura ao GitHub em 12 de dezembro de 2026 incluíram o corpo e os comentários das issues [320](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/320), [343](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/343), [369](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/369), [382](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/382) e [467](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/467). Os relatos principais são os comentários [6691236906](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/320#issuecomment-6691236906), publicado em 6 de novembro, e [6798865550](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/343#issuecomment-6798865550), publicado em 11 de novembro. Issues não têm a imutabilidade de uma revisão Git; os resultados descrevem o conteúdo consultado nessa data.

A existência dos registros é verificável. Condições e resultados de cada sessão continuam sendo relatos documentados dos seus responsáveis, sem reexecução independente. Esta consulta não abrangeu formulários externos, respostas individuais ou gravações e não presume que todas as fontes descrevem participantes distintos ou a interface atual.

## Repositório de entrega

- Remoto confirmado: [stapibr/rebranding](https://github.com/stapibr/rebranding).
- Branch de trabalho: `main`.
- Base recebida: `4c8814c3dc19f9537671745393cd5cfe962082ce`, contendo `LICENSE`.
- Clone criado no destino solicitado, previamente inexistente. A licença e o histórico inicial foram preservados.
- Somente este repositório recebeu relatórios, commits e push, dentro da autorização expressa do pedido.

## Como localizar uma evidência

`stapi@e45efd6e: src/templates/base.html:1-20` significa arquivo relativo à raiz do aplicativo, na revisão acima. Para abrir no GitHub, use o caminho depois de `/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/` e, se necessário, `#L1-L20`. A mesma regra vale para o commit completo do guia. Não dependa da branch corrente para reproduzir a leitura.

Para v0, use o caminho relativo e o hash correspondente do manifesto. Sem uma cópia com esses bytes, a localização por número de linha pode mudar. O [índice de evidências](evidence-index.md) aponta os símbolos e relatórios em que cada conclusão foi desenvolvida.
