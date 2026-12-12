# Índice das principais evidências

## Como consultar

Este índice aponta exemplos centrais; os relatórios contêm referências adicionais e suas limitações. PA, VF, CP, IR, DC e EV são identificadores locais dos relatórios. VO identifica capturas. Um trecho pode comprovar uma declaração, uma API ou uma condição específica; não comprova todo o fluxo. Branches e commits completos estão em [fontes](sources.md).

Os links de código usam a revisão fixa do repositório confirmado. Para v0, use o caminho relativo e o [manifesto de 47 arquivos](source-manifests/stapi-design-v0.sha256); não existe revisão Git na cópia examinada.

## Produto, arquitetura e fronteiras de implementação

### PA01–PA02. Contextos de home por papel

[`stapi@e45efd6e: src/core/services/HomeService.py:124-204`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/core/services/HomeService.py#L124-L204); [`stapi@e45efd6e: src/templates/index.html:7-38`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/index.html#L7-L38).

Montagem de dados e seleção de painéis. Não comprova validação de produção. Análise em [product-and-architecture.md](product-and-architecture.md).

### PA03–PA06. Rotas funcionais e páginas estáticas

[`stapi@e45efd6e: src/config/urls.py:261-305`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/config/urls.py#L261-L305); [`stapi@e45efd6e: src/core/views/StaticTemplateView.py:5-9`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/core/views/StaticTemplateView.py#L5-L9).

A mesma aplicação conserva demonstrações CDU e rotas dinâmicas. O relatório mapeia as famílias e contrasta os destinos. Análise em [product-and-architecture.md](product-and-architecture.md).

### PA07. QR e embarque separados

[`stapi@e45efd6e: src/core/views/PassageiroQRCodeView.py:47-84`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/core/views/PassageiroQRCodeView.py#L47-L84); [`stapi@e45efd6e: src/core/views/VisualizarViagemView.py:31-74`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/core/views/VisualizarViagemView.py#L31-L74).

Identificação por QR e ação distinta de registro. A leitura não conclui embarque automaticamente. Análise em [product-and-architecture.md](product-and-architecture.md).

### PA05 e PA11. Índice documental e funções futuras

[`stapi@e45efd6e: doc/cdu/cdu.md:31-85`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/doc/cdu/cdu.md#L31-L85).

Status documentais precisam ser confrontados com implementação. Declarações não foram identificadas como fluxo funcional atual. Análise em [product-and-architecture.md](product-and-architecture.md).

## Fundações e cascata

### VF01–VF03 e VF12. Rampas, papéis e aliases

[`stapi@e45efd6e: src/theme/assets/css/source.css:6-69`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/theme/assets/css/source.css#L6-L69); [`stapi@e45efd6e: src/theme/assets/css/source.css:115-206`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/theme/assets/css/source.css#L115-L206).

Distingue valores primitivos, papéis e compatibilidade histórica. Uso concreto exige consultar templates. Análise em [visual-foundations.md](visual-foundations.md).

### VF05–VF06 e VF13–VF14. Fontes, títulos e estrutura global

[`stapi@e45efd6e: src/theme/assets/css/source.css:208-227`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/theme/assets/css/source.css#L208-L227); [`stapi@e45efd6e: src/static/css/global.css:177-246`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/css/global.css#L177-L246).

Fontes centralizadas e tamanhos/medidas globais convivem com utilidades locais. Seletores h1/h2 são genéricos, não exclusivos do login. Análise em [visual-foundations.md](visual-foundations.md).

### VF09–VF11. Movimento e estados do header

[`stapi@e45efd6e: src/static/js/header.js:8-97`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/js/header.js#L8-L97); [`stapi@e45efd6e: src/static/css/global.css:1-50`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/css/global.css#L1-L50).

Implementa partes de foco, fechamento e movimento reduzido. Não é teste assistivo ou de todos os controles. Análise em [visual-foundations.md](visual-foundations.md).

## Componentes e padrões de interação

### CP03–CP04. Botões e campos montados por caminhos diferentes

[`stapi@e45efd6e: src/static/css/global.css:326-365`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/css/global.css#L326-L365); [`stapi@e45efd6e: src/templates/renovacao_inscricao/index.html:197-204`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/renovacao_inscricao/index.html#L197-L204); [`stapi@e45efd6e: src/core/forms/SolicitarInscricaoForm.py:17-69`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/core/forms/SolicitarInscricaoForm.py#L17-L69).

Classes globais, widgets e utilidades locais são contratos distintos de apresentação. Análise em [components-and-patterns.md](components-and-patterns.md).

### CP05. Reuso e exceção no card de rota

[`stapi@e45efd6e: src/templates/solicitar_rota/_card_rota.html:1-27`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/solicitar_rota/_card_rota.html#L1-L27).

O include concentra variantes de domínio; uma delas usa div com onclick, enquanto outras usam links. Análise em [components-and-patterns.md](components-and-patterns.md).

### CP06. API de toast e fallback

[`stapi@e45efd6e: src/static/js/script.js:1-58`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/js/script.js#L1-L58); [`stapi@e45efd6e: src/static/js/script.js:591-593`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/js/script.js#L591-L593); [`stapi@e45efd6e: src/templates/crud_parada/_mensagens.html:1-4`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/crud_parada/_mensagens.html#L1-L4).

O contêiner real é toast-stack. A página de paradas acrescenta mensagem noscript; nem todas as integrações o fazem. Análise em [components-and-patterns.md](components-and-patterns.md).

### CP07–CP09. Diálogo de documentos e aprimoramento cliente

[`stapi@e45efd6e: src/templates/documentos/index.html:118-169`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/documentos/index.html#L118-L169); [`stapi@e45efd6e: src/static/js/documentos.js:40-75`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/js/documentos.js#L40-L75).

A URL novo=1 pode renderizar o formulário aberto; outros modais têm contratos diferentes. Análise em [components-and-patterns.md](components-and-patterns.md).

### CP08. Hooks de upload

[`stapi@e45efd6e: src/static/js/script.js:595-610`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/static/js/script.js#L595-L610); [`stapi@e45efd6e: src/templates/renovacao_inscricao/index.html:132-177`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/renovacao_inscricao/index.html#L132-L177).

O hook global e o da renovação têm nomes diferentes; há scripts próprios em outros fluxos. Análise em [components-and-patterns.md](components-and-patterns.md).

## Referências internas e proporções

### IR01–IR02. Marca e navegação compartilhada

[`stapi@e45efd6e: src/templates/components/header/header.html:2-61`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/components/header/header.html#L2-L61); [`stapi@e45efd6e: src/templates/components/header/header.html:123-205`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/components/header/header.html#L123-L205).

Assinatura/símbolo e grupos por contexto. A renderização do header do app não foi observada. Análise em [internal-design-references.md](internal-design-references.md).

### IR03–IR04. Relação H1/subtítulo, leitura e aside

[`stapi@e45efd6e: src/templates/legal/termos.html:4-31`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/legal/termos.html#L4-L31); [`stapi@e45efd6e: src/templates/legal/termos.html:38-82`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/legal/termos.html#L38-L82).

Largura de leitura, grade 2:1, hierarquia, links e apoio contextual. Os demais textos legais repetem o esqueleto. Análise em [internal-design-references.md](internal-design-references.md).

### IR05–IR06. Paradas, resumo e proporção no documento

[`stapi@e45efd6e: src/templates/solicitar_rota/index.html:341-415`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/solicitar_rota/index.html#L341-L415); [`stapi@e45efd6e: src/templates/solicitar_rota/index.html:480-527`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/solicitar_rota/index.html#L480-L527); [`stapi@e45efd6e: src/templates/solicitar_rota/index.html:544-571`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/solicitar_rota/index.html#L544-L571).

Separação de sentidos e resumo de paradas; o seletor de documento usa literalmente 1.618fr. Intenção histórica não comprovada. Análise em [internal-design-references.md](internal-design-references.md).

### IR, complemento do supervisor. Proporção na home

[`stapi@e45efd6e: src/templates/inicio/_passageiro.html:1-2`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/inicio/_passageiro.html#L1-L2); [`stapi@e45efd6e: src/templates/inicio/_motorista.html:1-2`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/inicio/_motorista.html#L1-L2).

Também há flex-[1.618] nos painéis. Isso não altera a constatação de 2:1 nas páginas legais. Análise em [internal-design-references.md](internal-design-references.md).

## Guia atual e limites de integração

### DC02–DC08. Contrato de receita e classificação

[`stapi-design@59ba018a: USO-AGENTES.md:29-65`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/USO-AGENTES.md#L29-L65); [`stapi-design@59ba018a: fontes/receitas.json:1-32`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/fontes/receitas.json#L1-L32).

Separa fonte, saída, dependências, status e contrato Django. O total de 72 receitas é contagem do array JSON completo, não número de telas integradas. Análise em [stapi-design-current.md](stapi-design-current.md).

### DC06. Busca e cópia

[`stapi-design@59ba018a: fontes/catalogo.js:1-87`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/fontes/catalogo.js#L1-L87).

Busca por nome/grupo/finalidade e fallback para cópia manual. Mecanismo lido, sem interação testada nesta investigação. Análise em [stapi-design-current.md](stapi-design-current.md).

### DC14–DC16 e DC20. Nomes semelhantes, mapeamentos diferentes

[`stapi-design@59ba018a: fontes/paleta.css:133-153`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/fontes/paleta.css#L133-L153); [`stapi@e45efd6e: src/theme/assets/css/source.css:168-188`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/theme/assets/css/source.css#L168-L188).

Ação, perigo e fundo informativo não são idênticos entre guia e aplicativo. Análise em [stapi-design-current.md](stapi-design-current.md).

### DC21. Orientações incompatíveis de borda

[`stapi-design@59ba018a: DESIGN.md:30`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/DESIGN.md#L30); [`stapi-design@59ba018a: DESIGN.md:54`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/DESIGN.md#L54); [`stapi-design@59ba018a: fontes/catalogo.css:770-775`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/fontes/catalogo.css#L770-L775).

O documento afirma 2 px e 1 px para painéis/divisores em lugares diferentes; o seletor consultado declara 2 px. Análise em [stapi-design-current.md](stapi-design-current.md).

### DC19 e EV07. Prévia independente da homepage

[`stapi-design@59ba018a: previa-home/README.md:17-21`](https://github.com/luuuuuqui/stapi-design/blob/59ba018a1527ca2fd7afe6bb6a0ad2200a640928/previa-home/README.md#L17-L21).

A prévia declara outra tipografia e não representa a identidade corrente do próprio catálogo. Análise em [stapi-design-current.md](stapi-design-current.md).

## Geração v0 e comparação

### EV01–EV04. Estrutura e dependência do aplicativo

`stapi-design-v0@sha256:42e5dd75: index.template.html:27-58`, `inventario-elementos.md:15-46,186-231`, `gerar.py:112-163` e `README.md:27-39`.

Seis âncoras, inventário com material de naturezas diferentes e geração dependente de recursos do aplicativo. O hash de cada arquivo está no [manifesto](source-manifests/stapi-design-v0.sha256). Análise em [evolução histórica](stapi-design-v0-and-evolution.md).

### EV07–EV09. Continuidade visual

`stapi-design-v0@sha256:42e5dd75: fontes.css:5-46`, `paleta.css:67-145` e `index.template.html:214-230`.

Inter e Liberation Sans já fazem parte do v0; ação e hierarquia de demonstração diferem da geração atual. Os nomes STEP e STAPI identificam as fotografias disponíveis, sem determinar uma nova decisão de marca. A comparação com o guia atual está em [EV07–EV09](stapi-design-v0-and-evolution.md).

## Observações visuais e comunicação

### VO01–VO03. Capturas estáticas dos guias

[Observações visuais](visual-observations.md) liga as três capturas, registra as revisões, a adaptação de altura e o alcance dos recortes. São evidências do estado inicial claro dos guias, não do aplicativo nem da operação das interações.

### Comunicação contextual na home

[`stapi@e45efd6e: src/core/services/HomeService.py:21-97`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/core/services/HomeService.py#L21-L97).

Mensagens variam por período e perfil. Isso demonstra tentativa atual de expressividade; adequação à voz futura permanece em aberto. Ver a [síntese, seção 9](synthesis.md#9-o-que-merece-investigação-para-preservação) e Q03 em [questões](open-questions.md).

## Testes históricos e contexto complementar

### UT01. Documento de testes já disponível na revisão inicial

[`stapi@e45efd6e: doc/testes-usuario/testes-usuario.md:1-66`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/doc/testes-usuario/testes-usuario.md#L1-L66) e [`README.md:54-62`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/README.md#L54-L62).

O arquivo registra duas sessões, questionários e recomendações. Ele ficou fora da amostragem inicial. Seus resultados são relatos documentados, não novas sessões conduzidas pela investigação. Ver [UT01 e UT05](user-testing-evidence.md).

### UT02–UT04. Relatos e encaminhamentos nas issues

O [comentário da issue 320](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/320#issuecomment-6691236906) descreve conclusão de tarefas e dificuldade de inscrição. O [comentário da issue 343](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/343#issuecomment-6798865550) descreve cadastro interrompido por erro 500 e intervenção do moderador. As issues 369 e 382 encaminham achados; a 467 não tinha descrição ou comentários na consulta. A [análise UT](user-testing-evidence.md) distingue esses papéis e os limites, sem inferir correção a partir de fechamento.

### CR01–CR05. Esclarecimentos do responsável

O [complemento de contexto](context-update.md) registra avisos acadêmicos deliberados, revisão futura provável de privacidade e menores, equipe provável de duas pessoas, foco visual atual e produto real como possibilidade. Sua fonte é a mensagem encaminhada por Lucas, que distingue relatos dele de interpretações do Muse. O [template de termos](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/src/templates/legal/termos.html#L9-L27) comprova o texto atual; não comprova sozinho sua motivação ou efeito jurídico.

## Afirmações cuja fonte é o relato

Origem anterior ao pitch, experiência de deslocamento, problemas de grupos de mensagens, iniciativa pessoal e adesão limitada dos guias, preferência por interfaces e restrições futuras vêm do briefing do responsável. Não há arquivo de código que comprove esses relatos. A pesquisa não publica a transcrição do briefing nem dados pessoais de passageiros; incorpora somente o contexto necessário em [fontes](sources.md) e [síntese](synthesis.md).
