# Observações visuais delimitadas

## Contexto e objetivo

Os seis relatórios especializados se baseiam em código e documentação. O supervisor complementou essa leitura com capturas da saída estática das duas gerações do guia em 12 de dezembro de 2026. O objetivo foi observar composição e hierarquia inicial, sem alterar interfaces ou usar dados reais.

## Método e restrições

O navegador compartilhado recusou abertura local com a mensagem `Invalid preview URL (unsupported-protocol: file:)`. Não foi iniciado servidor. O renderizador de HTML recusou inicialmente `85dvh`, pois o quadro cresce conforme o conteúdo. Para obter capturas, cópias temporárias fora dos repositórios de origem receberam os CSS, scripts, fontes e imagens locais embutidos. Não houve nova compilação Tailwind, troca de token ou desenho de interface.

Nessas cópias, unidades de altura de viewport foram substituídas por pixels tomando 900 px como referência, inclusive a grafia correspondente nos seletores e exemplos quando o verificador da ferramenta a rejeitava. Os recursos embutidos foram conferidos para permanecer iguais antes e depois dessa substituição. Essa adaptação permite observar os trechos capturados; não reproduz a rolagem e altura de diálogos de um navegador convencional. O renderizador também acrescenta uma pequena margem externa própria. As cópias adaptadas não são entregues como código de referência.

O estado observado é inicial e claro. Não houve cliques, busca, abertura de diálogos, envio de formulários, teste de clipboard, teclado, toque, tema escuro ou leitura assistiva. As capturas válidas não registraram mensagens de erro de console. Uma captura intermediária com erro de carregamento de fonte foi descartada; somente as capturas sem esse erro integram os arquivos abaixo.

## Capturas e revisões

- **VO-01:** [Guia atual em 1280 px](observations/design-current-1280.png), PNG de 1280 × 4000 px, trecho inicial de `stapi-design@59ba018a: saida/index.html`. O catálogo continua abaixo do trecho capturado.
- **VO-02:** [Guia atual em 390 px](observations/design-current-390.png), PNG de 390 × 4000 px, mesmo estado e revisão. O corte não cobre todas as receitas nem equivale a teste em telefone.
- **VO-03:** [Guia v0 em 1280 px](observations/design-v0-1280.png), PNG de 1280 × 3392 px, estado inicial de `stapi-design-v0@sha256:42e5dd75: index.html`. Seções recolhidas e modal fechado não mostram seu conteúdo interativo.

A identidade das fontes e a revisão exata constam em [fontes](sources.md). Os SVGs atuais `stapi_nome_verde.svg` e `stapi_S_verde.svg` de `recursos/img/` são byte a byte iguais aos arquivos homônimos de `stapi@e45efd6e: src/static/img/`, conferidos pelo supervisor. Assim, a captura atual também registra representações desses assets; não registra seu tamanho e enquadramento no header do aplicativo.

## O que foi observado

No guia atual em desktop, a abertura dá bastante destaque ao título, depois ao subtítulo e aos rótulos de contexto. O índice fica à esquerda; busca e grupos antecedem os blocos de receita. Cada receita visível distingue título, preview, código e orientações. No recorte estreito, o índice aparece recolhido, as colunas empilham e os rótulos quebram linha. Essas observações se limitam ao conteúdo visível nas capturas VO-01 e VO-02.

No v0, o índice lateral leva diretamente a fundamentos, ações, cards, formulários, modais e orientações. O título de abertura é bem menor em relação ao atual; as seções agrupam demonstrações em superfícies amplas, com exemplos de código recolhidos. A assinatura STEP e a paleta acompanham o material histórico. Isso é observação de VO-03, não uma avaliação de preferência nem sugestão de restaurar essa marca.

Como interpretação, o guia atual separa com maior ênfase a apresentação do catálogo e os exemplos de operação, enquanto o v0 se aproxima de uma página de demonstração contínua. O atual oferece mais pontos de entrada para consulta e também mais conteúdo. As capturas não demonstram que o leitor encontra o padrão certo, entende o contrato ou faz uma adaptação correta.

## O que permaneceu sem observação visual

O aplicativo STAPI não foi iniciado. Header autenticado, páginas legais, seleção de paradas, upload, rotina, painel operacional e estados de erro foram analisados por código, não capturados em execução. A investigação não preparou uma sessão sintética do aplicativo; preparar dados e ambiente para cobrir seus três perfis ampliaria a infraestrutura além da consulta documental aqui realizada.

A leitura dos controles responsivos no código do aplicativo permanece uma evidência de implementação, não de pixels. A aparência e operação desses fluxos ainda precisam de avaliação posterior em ambiente sintético autorizado. Também não foi renderizada a prévia independente da homepage do guia atual.

## Implicações e questões em aberto

As capturas preservam um registro visual pequeno e reconhecível das iniciativas anteriores. Sua utilidade é apoiar a discussão de hierarquia e organização, não escolher a estética futura. A avaliação posterior precisa observar tarefas reais, estados expandidos e telas do aplicativo para verificar quais qualidades percebidas no código sobrevivem ao conteúdo, às permissões, aos dispositivos e ao uso.
