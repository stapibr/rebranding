# Produto, arquitetura e inventário funcional do STAPI

## Objetivo e escopo

Este relatório descreve o produto que o código atual expõe pela interface e distingue funcionalidades ligadas a dados de páginas demonstrativas ou documentadas. A fonte principal é `stapi@e45efd6ec3eb29afd8042c0f86532aa55c969773` (`dev`), com leitura de `src/config/urls.py`, views e serviços selecionados, templates, scripts e documentação de casos de uso. Não inspecionei dados pessoais, arquivos de ambiente ou banco de dados, não iniciei servidor nem observei as telas no navegador. As referências [PA01]–[PA11] localizam exemplos representativos, sem pretensão de inventariar regras internas de todo o backend.

## Síntese

O STAPI é hoje uma aplicação Django renderizada no servidor, com páginas HTML organizadas por funcionalidade, Tailwind CLI, JavaScript vanilla para interações pontuais e serviços de domínio que alimentam as views. A navegação atende três papéis de produto: passageiro, motorista e administrador municipal. Uma conta pode reunir mais de um papel e a página inicial troca o painel exibido conforme o papel selecionado; seus números e listas vêm de consultas às entidades de inscrição, viagem, presença e frota, não de conteúdo ilustrativo [PA01, PA02].

Há um conjunto amplo de fluxos de operação e gestão que já tem rotas e telas integradas: solicitar e renovar inscrição, analisar pedidos, consultar rotas e viagens, registrar embarque, manter rotas, ônibus, paradas e motoristas, configurar rotina, tratar dependentes, documentos, avisos, notificações e perfil. A implementação é distribuída por famílias de templates e scripts, mas usa uma base comum com cabeçalho, rodapé, CSS global e mensagens toast [PA03, PA04]. A listagem documental classifica vários CDUs como implementados, embora também mantenha alguns em "em implementação" e outros apenas detalhados; portanto, o estado do caso de uso deve ser conferido nas rotas e telas, não inferido só pelo índice documental [PA05].

Um cuidado particular para o rebranding: `cdu12/`, `cdu22/` e `cdu27/` ainda resolvem para templates estáticos com conteúdo e dados de exemplo. Os fluxos de produto correspondentes vivem em outras rotas, com views e dados próprios. A presença do nome "CDU" numa URL ou num template não indica, por si só, uma tela funcional [PA06].

## Arquitetura relevante à interface

`src/config/urls.py` reúne rotas por domínio e aponta para views de classe. A maioria das páginas de usuário exige autenticação no mixin da view; as operações sensíveis aplicam verificações de perfil e vínculo no backend. As views chamam `core/services/` para montar contextos ou executar regras de domínio, e os formulários de `core/forms/` tratam entradas e validação. Assim, o HTML não é uma SPA: em geral, formulários convencionais enviam POST e a aplicação redireciona ou renderiza a resposta; algumas interações, como leitor de QR e rotina semanal, usam respostas JSON [PA03, PA07].

`templates/base.html` é o layout comum e carrega Tailwind, `static/css/global.css`, cabeçalho e rodapé. As páginas estendem essa base e podem incluir componentes compartilhados, como avatares, itens de cabeçalho e ícones. O JavaScript global `static/js/script.js` oferece o toast e outras funções reutilizadas; módulos separados cuidam de fluxos como cadastro, perfil, rota, viagem, documentos, avisos e rotina. Há CSS de estrutura global e estilos de interface em Tailwind nos templates. Dependências específicas podem ser carregadas no próprio template, como IMask no cadastro; a lista de requisitos inclui `django-tailwind-cli`, `qrcode` e demais dependências Python, sem pipeline JavaScript de NPM indicado [PA04, PA08].

O cabeçalho altera os acessos conforme a sessão: visitantes veem apresentação, cadastro e login; usuários autenticados recebem notificações e menu de perfil. O menu e as páginas de perfil dão acesso a informações e ações da conta. A documentação de privacidade e termos também é acessível por rotas públicas. O shell compartilhado ajuda a manter continuidade entre as áreas, mas páginas antigas e protótipos que ainda estendem a base podem apresentar outro grau de acabamento e padrões [PA04, PA06].

## Papéis e famílias de fluxo

### Entrada, conta e páginas públicas

A página inicial é pública e, para uma sessão autenticada, pode apresentar painéis de passageiro, motorista e administrador. Cadastro, validação de cadastro, login e logout têm rotas próprias. Há também páginas de equipe, ajuda/FAQ e documentos legais estáticos. Os templates legais e de ajuda usam `StaticTemplateView`, que apenas renderiza o arquivo indicado sem contexto de domínio; "estático" aqui descreve o carregamento de dados, não ausência de conteúdo editorial [PA03, PA09].

### Passageiro

O passageiro encontra rotas disponíveis e envia solicitação de inscrição em `rotas/solicitar/`; consulta suas rotas em `rotas/`, abre detalhes e pode desvincular-se conforme as condições do serviço. Solicitações passam por análise municipal. A inscrição ativa dá acesso a renovação, cancelamento de renovação e configuração da rotina semanal de presença, que seleciona dias e paradas conforme as rotas inscritas. O painel também mostra viagem pertinente, próxima informação operacional e avisos; perfil concentra dados pessoais, foto quando a configuração permite e carteirinha/QR [PA02, PA03, PA10].

Passageiros podem manter vínculos com dependentes e consultar documentos associados às solicitações. Esses fluxos têm páginas próprias, inclusive estados vazios, notificações e confirmações. A implementação do envio e leitura de arquivos ou de cada estado de inscrição não foi auditada em detalhe neste levantamento; as rotas, views e templates comprovam a existência dos fluxos de interface, não sua experiência em produção [PA03].

### Motorista

O motorista pode pedir ou encerrar vínculo com uma cidade, consultar rotas atribuídas e viagens, ver detalhes operacionais e publicar avisos nos contextos disponíveis. O painel inicial destaca a viagem atual ou próxima, a parada prevista, o resumo de passageiros e um atalho ao leitor de QR. Na tela de viagem, o motorista inicia, acompanha e finaliza a viagem, navega o estado das paradas e registra presença pela leitura do QR ou pela seleção do passageiro. A verificação de embarque é limitada ao motorista responsável e à viagem em andamento [PA02, PA03, PA07].

### Administração municipal

O administrador tem dados e ações vinculados às cidades que administra. O painel mostra operações e viagens do dia, solicitações pendentes, passageiros inscritos e frota. A área de gestão agrupa cadastros de rotas, ônibus, paradas e motoristas, organização de paradas por rota, gestão de passageiros inscritos, análise de solicitações, avisos e administração de convites. O fluxo de solicitações inclui aprovar, recusar, devolver para correção e, em caso previsto, regularizar suspensão [PA02, PA03, PA11].

A relação de papel não é necessariamente exclusiva: `HomeService` detecta os vínculos de passageiro, motorista e administrador municipal separadamente e monta todos os painéis aplicáveis. Um usuário passageiro pode também ser motorista e/ou administrar uma cidade. A seleção de painel é uma preferência de navegação, não uma fronteira de autorização; cada operação continua sujeita à validação no backend. Contas superusuárias aparecem em regras pontuais de gestão, então o papel visual "Administrador" não resume toda a matriz de privilégios [PA02, PA07].

### Áreas compartilhadas

Notificações têm listagem, detalhes e ação para marcar todas como lidas; avisos podem aparecer no painel e em páginas da rota. Perfil, foto, troca de senha, dependentes e documentos cruzam papéis diferentes. As páginas usam mensagens do Django convertidas pelo script global em toast, além de erros associados aos formulários em algumas rotas. Isso cria elementos de navegação compartilhados, mas não significa que todas as famílias tenham controles idênticos ou o mesmo nível de implementação [PA03, PA04].

## Implementado, parcial e apenas documentado

O índice de CDUs lista como implementados os CDUs 12, 22 e 27, entre outros, e lista CDU 17 e 37 também como "em implementação". Na mesma lista, CDU 15 (declaração de ausência de transporte) e CDU 39 (modelo de declaração) aparecem apenas como detalhados, assim como CDU 40 (executar viagem). Portanto, a ideia de automatizar declarações aparece nos documentos de visão e de casos de uso, mas não há evidência neste recorte de um fluxo correspondente na interface atual; a visão inicial não deve ser tratada como funcionalidade pronta [PA05, PA11].

Para os três CDUs pedidos como ponto de atenção, o código revela uma diferença entre páginas antigas de apresentação e as rotas funcionais:

- **CDU 12, analisar solicitação.** `/cdu12/`, `/cdu12/detalhes/` e `/cdu12/vazio/` renderizam arquivos estáticos de exemplo. A análise com autenticação e permissão de administrador acontece em `/solicitacoes-inscricao/`, alimentada por `SolicitacoesInscricaoService` e `SolicitacoesPassageirosForm`. O documento funcional descreve aprovação, recusa, devolução e regularização, e suas fronteiras devem ser comparadas com a tela atual se o trabalho visual alterar os estados ou ações [PA06, PA11].
- **CDU 22, solicitar inscrição.** `/cdu22/` é demonstração estática: os cartões mostram rotas, horários e contagens literais. O fluxo ativo está em `/rotas/solicitar/`, com `SolicitarRotaView`, formulário e serviço, e a consulta de inscrições fica na área dinâmica de rotas. A página antiga não deve ser usada para inferir que aquele formulário, os valores ou o mapa estão conectados ao banco [PA06, PA10].
- **CDU 27, gerenciar rota específica do passageiro.** `/cdu27/` rende uma tela de demonstração com valores como capacidade, passageiros e horários fixos. A implementação viva usa `/rotas/` e `/rotas/<id>/`, que consultam inscrição e dados da rota. O CDU de documentação trata a relação individual do passageiro; a página demonstrativa representa uma composição diferente, então ambos os conceitos não devem ser confundidos [PA06, PA10].

## QR da carteirinha e registro de embarque

A carteirinha do passageiro exibe um QR que codifica um token persistente e direciona para uma rota de leitura. A leitura identifica o passageiro e leva à viagem em andamento do motorista; depois, uma chamada de validação procura uma presença ativa do passageiro naquela viagem e retorna nome, foto, paradas, estado e indicação de compatibilidade com a parada atual. A leitura não registra presença por si só [PA07].

O registro real ocorre em uma ação separada da tela da viagem, que chama `PresencaService.registrar_embarque` com o motorista, a viagem e a presença ou token. O serviço controla as condições de negócio e o template oferece confirmação antes de enviar a ação. A distinção visual é central: QR/carteirinha é um identificador de passageiro; presença é uma entidade por inscrição e viagem, com estado próprio. O documento CDU 18 explicita essa separação e descreve a confirmação posterior pelo motorista [PA07, PA11].

## Implicações para um futuro sistema visual

A reestruturação visual precisa acomodar pelo menos os modos visitante, passageiro, motorista e administrador municipal, incluindo combinações de papéis, estados vazios, permissões negadas, operações do dia e feedback de formulário. Os exemplos mais densos estão em solicitação e análise de inscrição, tabelas de operação, configuração semanal e acompanhamento de viagem. As rotas são compartilhadas entre consulta do passageiro, atribuição do motorista e gestão municipal; um componente comum precisa preservar rótulos e ações coerentes sem apagar diferenças de permissão ou de estado [PA02, PA03, PA07].

Há uma transição em curso nos nomes e tokens de estilo: o Tailwind define escalas `stapi-*`, aliases semânticos e compatibilidade com nomes legados `step-*`; templates usam as duas famílias. Isso é evidência de coexistência técnica, não decisão para a identidade futura. Os protótipos CDU12/22/27 também não devem ser tratados como fonte de conteúdo ou layout de produto sem validação. As equipes de fundações e componentes estão examinando esses aspectos nos relatórios próprios [PA04, PA06].

Questões para o trabalho de design incluem se a navegação principal continuará centrada no painel por papel; como tornar as combinações de papéis compreensíveis; quais estados de viagem e presença precisam permanecer visíveis ao longo do fluxo; e quais telas documentais devem ser atualizadas, arquivadas ou deixadas como protótipos. São decisões de produto e documentação, não conclusões do código.

## Limitações

A análise confirma rotas, composição de templates e trechos de lógica, mas não comprova que todas as páginas renderizem sem erro, que interações estejam funcionando em todos os dispositivos ou que a interface seja acessível e adotada por usuários. Não executei testes, não observei o app em execução e não fiz auditoria profunda de services, permissões, estados de documentos ou conteúdo visual. A classificação de funcionamento se limita a diferenciar páginas estáticas de rotas ligadas a views e serviços; "integrado" não equivale a validação de ponta a ponta.

## Evidências localizáveis

- **[PA01]** `stapi@e45efd6e: src/core/services/HomeService.py:124-164,167-204,207-266,269-318` mostra os contextos por papel, consultas de viagens, presenças, frota e solicitações.
- **[PA02]** `stapi@e45efd6e: src/templates/index.html:7-38` mostra saudação, painel condicionado ao papel e seletor de papéis; `src/templates/inicio/_motorista.html:75-97` e `src/templates/inicio/_administrador.html:59-80` mostram exemplos de conteúdo operacional.
- **[PA03]** `stapi@e45efd6e: src/config/urls.py:98-420` mapeia páginas públicas, autenticação e famílias funcionais; exemplos de views e templates incluem `src/core/views/SolicitacoesInscricaoView.py:12-60` e `src/core/views/DefRotinaView.py:18-70`.
- **[PA04]** `stapi@e45efd6e: src/templates/base.html:1-20`, `src/templates/components/header/header.html:1-50`, `src/theme/assets/css/source.css:1-20,71-141` e `src/static/js/script.js:1-163,591-592` demonstram layout comum, tokens, aliases e toast compartilhado.
- **[PA05]** `stapi@e45efd6e: doc/cdu/cdu.md:31-85` classifica CDUs implementados, em implementação e detalhados.
- **[PA06]** `stapi@e45efd6e: src/config/urls.py:261-275,300-305,347-361`; `src/core/views/StaticTemplateView.py:5-9`; `src/templates/cdu12/index.html:18-68`, `src/templates/cdu22/index.html:46-80` e `src/templates/cdu27/index.html:25-57` mostram rotas de demonstração sem contexto funcional e exemplos literais. Em contraste, veja [PA10].
- **[PA07]** `stapi@e45efd6e: src/core/views/PassageiroQRCodeView.py:15-44,47-84,87-211`; `src/core/views/VisualizarViagemView.py:31-74` demonstram identificação, validação e registro em operações distintas; `doc/cdu/cdu_18/cdu_18.md:5-17,30-40` documenta a confirmação de embarque.
- **[PA08]** `stapi@e45efd6e: requirements.txt:1-12`; templates de cadastro/perfil e scripts em `src/static/js/` demonstram a stack e a divisão de interações específicas.
- **[PA09]** `stapi@e45efd6e: src/config/urls.py:98-103,118-136`; `src/core/views/StaticTemplateView.py:5-9` cobrem ajuda, páginas legais, início e entrada.
- **[PA10]** `stapi@e45efd6e: src/config/urls.py:307-400`; `src/core/views/RotasView.py:8-17`, `src/core/views/VisualizarRotaView.py:10-41` e `src/core/views/SolicitarRotaView.py:31,426` identificam as rotas dinâmicas correspondentes a CDU 22/27.
- **[PA11]** `stapi@e45efd6e: src/core/views/SolicitacoesInscricaoView.py:12-60`; `doc/cdu/cdu_12/cdu_12.md:131-141`; `doc/cdu/cdu_22/cdu_22.md:1-20`; `doc/cdu/cdu_27/cdu_27.md:1-26`; `doc/cdu/cdu_18/cdu_18.md:1-40` permitem cruzar fluxos atuais com os detalhamentos documentais.
