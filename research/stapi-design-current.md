# STAPI Design atual: guia, catálogo e limites de adoção

## Objetivo e escopo

Este relatório descreve o repositório independente `stapi-design` no commit `59ba018a1527ca2fd7afe6bb6a0ad2200a640928` (`main`), com referência cruzada ao aplicativo STAPI em `e45efd6ec3eb29afd8042c0f86532aa55c969773` (`dev`). A inspeção foi documental e estática: li `README.md`, `PRODUCT.md`, `DESIGN.md`, `USO-AGENTES.md`, `AUDITORIA.md` e a documentação da prévia da homepage; examinei o JSON de receitas, amostras de HTML, navegação e scripts do catálogo, gerador, saída versionada e alguns contratos correspondentes do aplicativo. Não gerei arquivos, não iniciei servidor nem observei a interface renderizada. A auditoria interna é tratada como registro de verificações feitas por seus autores, não como validação minha.

As evidências usam o prefixo `DC`. Contagens e tamanhos abaixo são reprodutíveis sobre os arquivos desse commit e descrevem apenas esta revisão. Não avalio aqui a versão histórica `stapi-design-v0` nem proponho decisões para o futuro sistema visual.

## Síntese

O `stapi-design` atual é um guia de implementação com catálogo executável de demonstrações, não uma biblioteca de componentes instalada no Django. O catálogo foi extraído do diretório de design do aplicativo e vive separado do código de produto. Reúne documentação, snippets, exemplos interativos com dados fictícios, referências e classificação da evidência do aplicativo. A cópia principal entrega HTML resolvido para template Django; uma alternativa entrega HTML estático. Ambas ainda exigem adaptação e não implementam backend.

A distinção mais importante para quem consulta é entre quatro camadas: o catálogo organiza e permite buscar; o preview mostra uma possibilidade local; a receita explica quando usar e adaptar; o aplicativo define URL, dados, permissões, validação e comportamento real. O próprio guia reforça essa separação em várias páginas. Isso reduz o risco de tomar um mock completo como funcionalidade existente, embora o número de avisos e a repetição de instruções também aumentem o custo de leitura.

O conjunto amadureceu como referência específica do STAPI: registra identidade atual, estados, acessibilidade pretendida, padrões responsivos e exemplos por perfil e domínio. Esse nível de detalhe ajuda a adaptação consciente, mas as decisões do guia são decisões da versão atual do guia, não compromissos automáticos do futuro design system.

## O que existe e como se consulta

O README descreve um repositório independente extraído de `doc/design-v2/`, preservando seu histórico de desenvolvimento, e deixa claro que a aplicação permanece no repositório original (DC-01, `README.md:5-15`; `PRODUCT.md:5-15`). O público declarado inclui estudantes e desenvolvedores iniciantes, além de agentes com pouco contexto. A tarefa prevista é localizar uma receita, experimentar o exemplo e descobrir as mudanças necessárias para um template existente.

As fontes ficam em `fontes/`: `exemplos.html` guarda os blocos `template` identificados por `data-receita`; `receitas.json` guarda finalidade, estados, restrições, integração, dependências e evidências; `index.template.html`, CSS e JS definem a superfície e as interações. `gerar.py` reúne esses materiais e produz `saida/`; `icones.py` resolve uma sintaxe interna para SVGs locais (DC-02, `README.md:70-83`; `USO-AGENTES.md:29-39`; `gerar.py:1-5, 33-35`). A sintaxe `{% icone %}` não é tag Django do produto. A saída já versionada pode ser aberta sem geração, Tailwind, Django ou rede, segundo a documentação (DC-03, `README.md:27-43, 55-68`).

No commit inspecionado, `fontes/receitas.json` contém 72 registros: 49 marcados como `integrado`, 18 como `proposto`, quatro como `protótipo` e um como `estático`. Esses rótulos descrevem a evidência consultada na aplicação, não se o preview está conectado. O mesmo JSON declara que toda demonstração é isolada; a integração real deve preservar contratos e validar autorização no backend (DC-04, `fontes/receitas.json`, objetos com `id` e `status`; `USO-AGENTES.md:41-52`). As categorias abrangem fundamentos, navegação, feedback, formulários, listas, rotas, rotina, presença, documentos, dashboards e propostas. A auditoria lista um inventário e adverte que classificação não significa adoção do visual novo (DC-05, `AUDITORIA.md:141-230`).

A tela principal combina orientações, busca, agrupamento e blocos de receita. A busca considera nome, grupo e finalidade, normaliza acentos e informa o total ou estado sem resultados. O índice recolhe em telas menores; o catálogo oferece controle de largura do preview e expansão do código; a cópia tenta clipboard e, se indisponível, abre e seleciona o código para cópia manual (DC-06, `fontes/index.template.html:171-203`; `fontes/catalogo.js:1-19, 38-51, 53-87`). Esses mecanismos favorecem consulta pontual sem obrigar leitura linear. Por outro lado, achar um padrão ainda depende de termos conhecidos ou de entender os grupos; não constatei facetas por perfil, estado ou tarefa na busca.

A receita funciona como documentação de contexto ao lado do preview: finalidade, quando usar e evitar, justificativa, estados, adaptação móvel, teclado, dependências, parâmetros, integração, fontes e evidência são campos do contrato documentado (DC-07, `USO-AGENTES.md:35-50`). Isso é mais útil que copiar uma classe isolada, sobretudo para fluxo de domínio. A documentação também instrui consultar template, rota, view, Form e service reais e preservar nomes e valores do Django (DC-08, `USO-AGENTES.md:54-65`). A ressalva é que os campos são densos e algumas orientações se repetem em receitas; a documentação pode ser pesada para quem quer somente conferir a aparência.

## Linguagem visual e padrões registrados

Como fato documental, a identidade atual do guia usa Inter nos títulos, Liberation Sans no corpo, Material Symbols Outlined em SVG local e os logos atuais `stapi*`. Cores primitivas são preservadas em `fontes/paleta.css`; os papéis semânticos acompanham os tokens do tema do aplicativo. O texto define hierarquia, contraste, estados de ação e feedback, proporções, comportamento de foco, diálogos, responsividade e movimento reduzido (DC-09, `README.md:11, 83`; `DESIGN.md:13-30, 64-98`). A direção registrada é flat, com agrupamento e bordas antes de sombras decorativas, e composição derivada dos HTMLs de origem e do dropdown do header do app (DC-10, `PRODUCT.md:19-27`; `DESIGN.md:3-9, 76`). Essa é uma leitura do material, não uma avaliação visual minha.

Os padrões procuram expressar estado com texto e estrutura, não apenas cor. Há campos com ajuda e erro, resumo de erros, tabelas que viram listas, exemplos de diálogo, abas, busca, upload local, rotina e dashboards fictícios. A receita de estados distingue vazio, sem resultado, falta de permissão e indisponibilidade; o vazio não é apresentado como falha (DC-11, `fontes/exemplos.html:1418-1459`; `fontes/receitas.json`, receita `estados`). A documentação também trata de nomes longos, ausência de foto, erro, carregamento e texto ampliado como situações a considerar, embora isso não comprove cobertura de todo componente nem conformidade (DC-12, `USO-AGENTES.md:102-110`).

A expressividade está mais concentrada na composição e nos acentos da paleta do que em efeitos: cards de rota com contexto, agrupamento por ida/volta, perfis e estado de operação. O catálogo inclui desde peças básicas até telas compostas. A presença de indicadores, mapa, dashboard, biblioteca de documentos e declaração não significa que tais funções estejam implementadas; cada exemplo precisa ser lido com seu status e integração. O próprio produto proíbe inferir funcionalidade a partir de uma apresentação completa (DC-13, `PRODUCT.md:21-27`; `AUDITORIA.md:213-230`).

## Relação efetiva com o aplicativo

O código do app confirma parte da relação declarada: o tema Django define Inter e Liberation Sans, além de tokens `stapi-*` (DC-14, `stapi@e45efd6e: src/theme/assets/css/source.css:72-103, 208-230`). O script global consome mensagens `data-toast-message` por `Toast.show`, como o guia manda reutilizar (DC-15, `stapi@e45efd6e: src/static/js/script.js:591-593`; `USO-AGENTES.md:96-100`). Isso demonstra correspondência de nomes e infraestrutura em pontos consultados, não adoção integral de todas as receitas.

A fronteira é explícita: o repositório de design não contém os templates e serviços citados como evidência; suas referências são caminhos para conferir em outro checkout. CSS e interações do preview dependem do wrapper, estilos locais e handlers do catálogo, então copiar somente o HTML pode perder comportamento e layout. O guia orienta adaptar estilos e JavaScript necessários, sem importar o catálogo inteiro ou criar uma API global paralela (DC-16, `README.md:70-89`; `USO-AGENTES.md:37-39, 94-100`). O preview não envia formulários, altera inscrições ou registra embarque; declarações emitidas são demonstrações locais sem validade oficial (DC-17, `README.md:87-91`; `AUDITORIA.md:112, 234-240`).

## Divergências conferidas na consolidação

**DC-20. Fato observado.** Compartilhar nomes não significa compartilhar todos os valores semânticos. No guia, `stapi-action-bg` usa verde `700` e `stapi-danger-bg` usa vermelho `700` (`fontes/paleta.css:133-143`); no app, apontam para `600` das respectivas famílias (`stapi@e45efd6e: src/theme/assets/css/source.css:168-178`). O fundo informativo do guia usa azul `100`, e o do app usa neutro `100` (`fontes/paleta.css:148`; `source.css:183`). Isso limita a afirmação documental de alinhamento dos papéis: há correspondência de vocabulário, com diferenças concretas de mapeamento. Não foi feita uma comparação exaustiva de todos os tokens.

**DC-21. Fato observado.** `DESIGN.md:30` afirma bordas de 2 px para painéis, cartões e divisores; `DESIGN.md:54` registra 1 px em painéis e divisores. `fontes/catalogo.css:770-775` declara 2 px para `.painel` e `.cartao`. A documentação contém duas orientações incompatíveis. O código desse seletor segue uma delas, mas a cascata de cada demonstração ainda precisa ser conferida antes de atribuir uma espessura final a todos os exemplos.

**DC-22. Observação delimitada.** O supervisor capturou a saída estática em 1280 px e 390 px, com recursos locais embutidos e adaptação técnica de unidades de altura para o renderizador. As [capturas e limitações](visual-observations.md) complementam esta análise por código; não são teste do aplicativo, de todos os previews, do tema escuro ou de interações.

## Facilidade de consulta: avaliação interpretativa

Para um frontend experiente, a estrutura de fontes e o contrato da receita são localizáveis e tecnicamente ricos. É possível distinguir HTML copiável, necessidade de CSS/JS e contrato do app. O custo é percorrer documentação extensa e separar regras de referência geral de detalhes específicos do preview. Essa avaliação deriva da organização e do volume de conteúdo; não foi medida com desenvolvedores.

Para iniciantes em UI, a explicação de finalidade, estados, justificativa, teclado e adaptação ajuda a entender por que um padrão existe, não só como ele parece. A separação entre integrado, estático, protótipo e proposto é um apoio concreto. Ainda assim, o uso exige conhecer conceitos Django, ARIA, arquivos de origem e contexto de domínio; sem orientação, a quantidade de instruções pode dificultar saber qual trecho é seguro adaptar.

Para agentes com pouco contexto, há onboarding progressivo explícito no README, contrato de receita e instruções de consulta ao app. Busca por nome/grupo/finalidade, cópia nos dois formatos e fallback manual são mecanismos constatáveis. Que isso reduza erros é hipótese razoável, não resultado demonstrado por telemetria ou estudo de tarefas. A documentação interna descreve verificações, mas não substitui observação independente com usuários nem teste meu do catálogo (DC-18, `README.md:17-23`; `AUDITORIA.md:115-123, 232-240`).

## Métricas desta revisão

- 72 receitas no JSON: 49 `integrado`, 18 `proposto`, quatro `protótipo` e uma `estático`.
- Fontes: `receitas.json` 2.246 linhas / 216.639 bytes; `exemplos.html` 4.450 / 210.681; `catalogo.js` 955 / 43.418; `catalogo.css` 2.057 / 53.641; `gerar.py` 335 / 17.389; `icones.py` 65 / 2.389.
- Saída versionada: `index.html` 14.106 linhas / 1.593.784 bytes; `componentes.css` 1 linha / 60.410 bytes. `previa-home/` é separada do catálogo e tem documentação própria; o README informa que preserva tipografia anterior e não foi atualizada para a identidade atual (DC-19, `README.md:45-53`; `previa-home/README.md:17-21`).

## Limitações

A revisão não renderizou catálogo, preview ou prévia de homepage e não avaliou contraste visual, responsividade, teclado, leitores de tela ou funcionamento em navegador. Os resultados e correções narrados em `AUDITORIA.md` são declarações dos responsáveis pelo documento; não os trato como observação independente. Status, rotas e referências do aplicativo são fotografias registradas no guia e devem ser rechecadas em qualquer tarefa de integração. Os números de receitas e bytes são específicos dos arquivos nesta revisão.

## Implicações para um futuro design system

O guia atual oferece matéria-prima útil para descobrir linguagem, necessidades de domínio e decisões passadas: vocabulário de estados, exemplos, relações com templates, e justificativas de cor, hierarquia e acessibilidade. A separação entre apresentação, comportamento local e contrato do servidor merece permanecer visível em qualquer consulta futura, pois evita que um preview seja confundido com componente pronto. Ainda será preciso decidir se o futuro sistema quer reaproveitar essa taxonomia, como documentará status e proveniência, e se receitas completas ou componentes menores serão a unidade de consulta. Nada nesta leitura torna obrigatórios os valores, fontes, ícones, raios, estrutura de geração ou tecnologia atuais.

## Questões em aberto

- Quais partes do guia representam linguagem visual ainda desejada e quais são apenas decisões específicas da entrega atual?
- A equipe consulta mais frequentemente componentes isolados, fluxos completos por perfil ou orientações de integração? Não há evidência de frequência de uso.
- Como sinalizar, na futura fonte de verdade, alterações do app que invalidem status ou snippets sem sugerir sincronização automática entre repositórios?
- A navegação por busca atende termos de domínio e de interface usados por iniciantes, ou seriam necessários filtros e caminhos guiados? Isso pede observação de tarefas reais.
- Qual nível de demonstração interativa ajuda sem dar aparência de integração a recursos propostos?
