# Verificação da entrega

## Contexto e objetivo

Registro das verificações da investigação de 12 de dezembro de 2026. Os resultados validam a documentação e a preservação das fontes; não substituem testes do aplicativo nem certificam suas interfaces.

## Preservação das fontes

O supervisor comparou os arquivos com hashes SHA-256 registrados antes da investigação, além de HEAD e `git status --porcelain=v1 --untracked-files=all` das fontes versionadas.

- Os 679 arquivos versionados de cada um dos cinco checkouts STAPI permaneceram iguais; todos conservaram `dev` em `e45efd6ec3eb29afd8042c0f86532aa55c969773`, sem alterações locais.
- Os 120 arquivos versionados do STAPI Design atual permaneceram iguais; `main` continuou em `59ba018a1527ca2fd7afe6bb6a0ad2200a640928`, sem alterações locais.
- A lista e os bytes dos 47 arquivos do v0 permaneceram iguais. O manifesto entregue conserva o SHA-256 registrado em [fontes](sources.md).
- Não houve alteração de branch, descarte, build, instalação, teste, migration, acesso a banco ou commit/push nas fontes. O fetch inicial de referências feito por `stapi-status` foi o procedimento de identificação dos checkouts, sem integração de conteúdo.

A comparação cobre arquivos versionados nas fontes Git e todos os arquivos da cópia v0. Não foi feito um inventário de conteúdo dos ambientes virtuais ou de arquivos ignorados e sensíveis dos checkouts.

## Revisão crítica e rastreabilidade

O supervisor leu os seis relatórios e conferiu seletivamente as fronteiras entre demonstração e backend, QR e embarque, semântica de tokens, hierarquia de títulos, proporções, mecanismos de toast e upload e estrutura dos guias. A revisão complementou diferenças entre paletas e contradições de documentação, e corrigiu referências de linhas e a descrição dos seletores globais de título. Os achados não foram corrigidos nos sistemas de origem.

Os seis registros de execução dos especialistas confirmaram `gpt-6-luna` e raciocínio `high`, com tarefas concluídas. Não houve delegação adicional para repetir a revisão. A [metodologia](methodology.md) identifica responsabilidades e limites.

Links locais foram conferidos por existência do destino e, quando aplicável, do título ancorado. Links de evidência do GitHub foram conferidos contra o arquivo e os limites de linha da revisão local correspondente; isso não foi uma verificação HTTP de cada URL. Os relatórios e o [índice](evidence-index.md) usam revisões fixas, sem depender apenas de caminhos absolutos ou da branch corrente.

## Escrita, arquivos e dados

Os documentos foram salvos em UTF-8 sem BOM, com parágrafos em uma linha. A validação `markdownlint-cli2` foi executada na raiz, usando `.markdownlint-cli2.jsonc` e `--no-globs` com os arquivos Markdown da entrega. O resultado da entrega inicial foi de zero ocorrências nos 15 arquivos. O complemento ampliou o conjunto para 17 arquivos Markdown e recebeu nova validação.

A revisão de conteúdo e uma busca por padrões de CPF completo, chave privada, URL com credencial e tokens GitHub não encontraram ocorrências indevidas nos textos. Não houve leitura de arquivos de ambiente, banco, uploads ou documentos pessoais. As capturas arquivadas contêm exemplos fictícios dos guias. A busca por padrões complementa a revisão; não é uma certificação independente de segurança.

## Observação visual

Três PNGs registram somente o estado inicial claro dos guias, em recortes e larguras identificados em [observações visuais](visual-observations.md). Os recursos foram embutidos em cópias temporárias, e as unidades de altura precisaram de adaptação para o renderizador. As capturas válidas não registraram erros de console. Não foram testados os controles interativos, o tema escuro ou as telas renderizadas do aplicativo.

## Versionamento

A licença e o commit inicial do repositório de rebranding foram preservados. O trabalho foi organizado em duas intenções: documentação das investigações e consolidação com índices, questões e capturas. Somente o repositório de entrega recebe commits e push. Os hashes dos commits e a confirmação de publicação são informados no encerramento da investigação; não são incorporados como estado permanente dos relatórios sobre o produto.

## Verificação do complemento de contexto e testes

A consulta complementar de 12 de dezembro recuperou uma fonte omitida na investigação inicial: o documento de testes já ligado no README do aplicativo. Foram conferidos seus trechos na revisão `e45efd6e` e lidos o corpo e os comentários das issues 320, 343, 369, 382 e 467, sem alterações nesses recursos. A revisão distingue documento, resultado de sessão, orientação de tarefa, encaminhamento e mera existência de título de issue.

Os relatos do responsável e as interpretações do Muse foram registrados separadamente. As formulações sobre ausência de pesquisa foram delimitadas: esta investigação não conduziu novas sessões, mas o projeto tem testes históricos documentados. Não houve nova auditoria de LGPD, inferência de política de idade, confirmação de equipe definitiva ou implementação. Fontes, hashes, links e Markdown foram reconferidos; os repositórios de origem permaneceram somente para leitura.
