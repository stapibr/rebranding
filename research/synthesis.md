# Síntese da investigação preliminar do STAPI

## Contexto, objetivo e limites

O STAPI, Sistema de Transporte Acadêmico Público e Integrado, reúne fluxos de transporte acadêmico para passageiros, motoristas e administradores municipais. Esta investigação descreve o aplicativo existente e duas iniciativas internas de padronização para fornecer uma base de conhecimento à futura construção da marca e do design system. Não define essa marca, não escolhe novos valores visuais e não comprova operação em produção.

A leitura usa o aplicativo em `dev`, commit `e45efd6ec3eb29afd8042c0f86532aa55c969773`, e o STAPI Design atual em `main`, commit `59ba018a1527ca2fd7afe6bb6a0ad2200a640928`. Os cinco checkouts do aplicativo estavam limpos e equivalentes. A geração v0 estava disponível como pasta sem Git, identificada pelo manifesto SHA-256 `42e5dd75aa68147613a497b9318beff7300af086bb136be3671e48b9cd28f86b`. Não se atribui a ela uma branch ou cronologia recuperada. [Fontes e revisões](sources.md) registra a identidade de cada material.

Seis especialistas com `gpt-6-luna` e raciocínio `high` investigaram produto, fundações, componentes, referências positivas, guia atual e evolução histórica. O supervisor com `gpt-6.1-sol` revisou os relatórios e verificou amostras das conclusões. Houve capturas estáticas delimitadas dos dois guias, mas o aplicativo não foi iniciado. Não houve alteração nas fontes, instalação, teste funcional, acesso a bancos ou documentos pessoais. As evidências abaixo são fatos de código e documentação, salvo quando identificadas como relato ou interpretação. [Metodologia](methodology.md) e [observações visuais](visual-observations.md) detalham os limites.

O [complemento de contexto](context-update.md) incorpora relatos posteriores encaminhados pelo responsável e avalia separadamente as interpretações do Muse. A [consulta aos testes históricos](user-testing-evidence.md) corrige uma lacuna da amostragem inicial: o projeto já tinha registros com usuários reais. Não foram realizadas novas sessões nesta investigação.

## 1. O que é o STAPI atualmente?

O relato do responsável situa a origem do projeto nas dificuldades de estudantes que dependem do transporte de prefeituras para estudar em outro município. Um dos idealizadores vivenciava cerca de quatro horas diárias de deslocamento. A organização dependia de mensagens para confirmar ida, volta e paradas; inscrições e documentos acrescentavam burocracia e risco de circulação inadequada de dados pessoais. O projeto nasceu antes do pitch acadêmico, a partir de conversas entre seus idealizadores. Esse é contexto fornecido pelo responsável, não pesquisa de campo desta etapa.

O ciclo do projeto integrador do IFRN foi encerrado. A visão de longo prazo relatada é um produto profissional para diferentes prefeituras e estados, com identidade nacional unificada. O responsável esclareceu que o foco atual é o rebranding visual e que a transformação em produto é uma possibilidade, não um compromisso desta etapa; o trabalho continua tendo valor de aprendizado e portfólio se essa possibilidade não se concretizar.

Os avisos atuais de demonstração acadêmica são deliberados, segundo o responsável, por preocupação com LGPD. Sua presença não deve ser usada como sinal de descuido ou como um defeito a remover no rebranding. A intenção relatada não comprova o efeito jurídico dos avisos. Uma revisão mais ampla de privacidade, incluindo menores, é uma possibilidade para depois, a discutir com João Pedro. A expectativa de público com adolescentes a partir de 14 anos não define política de idade mínima implementada.

A equipe futura provavelmente será Lucas e João Pedro, com frontend e backend respectivamente, conforme o relato complementar. Essa previsão contextualiza a manutenção por uma equipe pequena, mas não fixa responsabilidades nem determina a arquitetura do futuro design system.

Como implementação, o STAPI é uma aplicação Django com templates renderizados no servidor, Tailwind standalone e JavaScript Vanilla. Views, Forms e services sustentam formulários e consultas; interações pontuais também usam respostas JSON. O shell comum carrega header, footer e estilos globais. Há fluxos ligados ao backend para inscrição e renovação, análise de solicitações, rotas, viagens, rotina, presença, documentos, dependentes, motoristas, frota, paradas, avisos, notificações e conta. "Ligado ao backend" descreve a evidência de implementação, não uma validação ponta a ponta. [Produto e arquitetura, PA01–PA11](product-and-architecture.md).

Os templates `cdu12/`, `cdu22/` e `cdu27/` permanecem como demonstrações estáticas. Os fluxos ativos correspondentes estão em outras rotas. O índice de casos de uso também conserva classificações que não acompanham integralmente o código atual. Portanto, nem a presença de uma página nem seu rótulo documental bastam para declarar uma funcionalidade entregue. A emissão automática de declarações aparece como possibilidade documental e demonstrativa; não foi identificada como fluxo funcional do aplicativo, e o briefing a declara sem prioridade atual.

## 2. Quais contextos a interface precisa atender?

O aplicativo distingue visitante, passageiro, motorista e administrador municipal; uma conta pode reunir mais de um papel. A home seleciona um painel entre os papéis disponíveis, com dados operacionais reais de suas consultas. A preferência de painel não concede autorização: vínculos, cidades e permissões continuam sendo verificados em cada operação.

Para passageiros, a interface precisa tornar compreensíveis rotas, situação da inscrição, correções e renovações, paradas de ida e volta, rotina semanal, documentos, dependentes, avisos e identificação. Esses elementos têm relações de domínio diferentes: um documento guardado não é o mesmo que um requisito atendido, e uma inscrição não é uma presença numa viagem.

Para motoristas, o centro operacional é a viagem atribuída, seus passageiros e paradas, incluindo início, andamento, confirmação de embarque e encerramento. O QR da carteirinha identifica o passageiro; uma operação posterior registra o embarque. Confundir visualmente essas etapas daria a uma leitura de código a aparência de confirmação concluída. Essa separação foi conferida nas views de QR e viagem, não apenas na documentação.

Para a administração, há manutenção e análise em contexto municipal: rotas, veículos, paradas, vínculos, solicitações, passageiros, avisos e convites. O sistema visual terá de acomodar densidade, exceções, confirmações e rastreabilidade sem nivelar essas tarefas às consultas do passageiro. O uso de celular e diferentes níveis de familiaridade tecnológica são preocupações explícitas do briefing; não foram medidos nesta pesquisa. [PA02, PA03 e PA07](product-and-architecture.md); [CP05–CP09](components-and-patterns.md).

Há testes históricos relevantes a esses contextos. O documento versionado registra duas sessões com conclusão declarada. Um comentário na issue 320 relata dificuldades para descobrir a inscrição e usar seus seletores; outro na issue 343 descreve cadastro em Safari num iPhone 11 interrompido por erro 500, intervenção para encontrar o acesso e dúvidas de etapa e contato do responsável. O bloqueio impediu avaliar notificações. A correspondência entre esses relatos e as sessões do documento não está explícita; não é possível somá-los como uma amostra independente ou declarar validação das telas atuais. [UT01–UT05](user-testing-evidence.md).

## 3. Como a linguagem visual está estruturada?

Há fundações reais. `source.css` declara rampas verde, azul, âmbar, vermelha e neutra em OKLCH, com papéis de fundo, texto, borda, foco, ação e feedback. Preserva aliases `step-*`, nomes antigos em português e nomes `stapi-*`. Isso permite continuidade técnica, mas amplia o número de maneiras de expressar uma intenção semelhante. O template base, header, modais e páginas de rotas mostram adoção mista, não uso universal de um único nível semântico.

Inter é declarada para títulos e Liberation Sans para o texto geral do aplicativo, carregadas por CDN. O guia atual empacota essas fontes localmente. A existência dessas escolhas é um fato atual, não decisão antecipada do rebranding. Não foi encontrada no tema uma escala autoral completa de tamanhos, pesos, entrelinhas, espaçamento, raios e elevação. Há medidas em classes globais, utilidades Tailwind e valores arbitrários locais.

Uma fonte concreta de variação é a hierarquia de títulos. O CSS global declara `h1` com `1.25rem`, peso 600 e cor primária, enquanto páginas legais pedem H1 fluido de `1.75rem` a `2.25rem`, peso 700 e outra cor, com utilidades importantes. São decisões espalhadas pela cascata. Header e algumas telas recentes incluem foco visível, estados ativos e movimento reduzido; esses mecanismos não demonstram cobertura equivalente em todas as páginas.

A iconografia combina SVG em imagem, máscara e marcação inline. Há includes específicos, mas a leitura não encontrou uma API global única que governe todos esses usos. O resultado geral sugere superfícies claras, bordas e sombras seletivas, porém a intensidade percebida no aplicativo ficou sem verificação renderizada. [Fundações, VF01–VF14](visual-foundations.md).

## 4. Quais inconsistências mais importam?

A inconsistência vai além de cor e espaçamento. A mesma família de tarefa pode mudar estrutura, semântica e tratamento de estados entre telas.

- Botões de renovação recorrem a classes globais históricas; documentos e cadastro compõem utilidades locais. Variantes, foco, alvo mínimo e estados dependem de cada implementação.
- Campos recebem estilos em widgets de Forms, classes globais e templates. Ajuda, erro e resumo existem em fluxos representativos, mas não derivam de uma anatomia comum.
- Há uma API global `Toast.show`, com adaptadores de mensagens diferentes. Alguns templates declaram um contêiner que não é o usado pela API. A página de paradas oferece `<noscript>` para mensagens; integrações ocultas de outras páginas não têm o mesmo recurso.
- Upload e reuso de documento se repetem em inscrição, renovação e documentos, com hooks e scripts diferentes. Modais combinam `<dialog>`, containers customizados, parâmetros de URL e inicializadores próprios.
- Um card de rota usa links nativos nas variantes comuns e um `div` com `onclick` na condição de menor sem responsável. A diferença de contrato interativo existe dentro de uma peça compartilhada.

Esses exemplos sustentam a interpretação de dispersão estrutural. Não autorizam classificar todas as diferenças como defeitos: papéis e contextos podem exigir variantes. O problema a investigar depois é quais diferenças expressam uma necessidade e quais são decisões locais repetidas sem contrato. [Componentes, CP03–CP09](components-and-patterns.md).

O guia também tem divergências. O mesmo `stapi-action-bg` aponta para verde `600` no app e `700` no catálogo; fundos informativos diferem. `DESIGN.md` do guia afirma bordas de 2 px para painéis em um trecho e de 1 px em outro. Esses fatos impedem tratar "alinhado ao aplicativo" ou "documentado" como equivalência completa e coerente. [Guia atual, DC20–DC21](stapi-design-current.md).

## 5. O que já demonstra potencial de padronização?

Há pontos de apoio mais concretos que uma tela isolada. Header e itens compartilham marcação e comportamento; avatares e status de convite têm includes; cards e resumos de rota reaproveitam conteúdo e contexto em áreas distintas. A API de toast é uma infraestrutura existente, embora seus adaptadores variem. Esses exemplos mostram que centralização já cabe na arquitetura SSR atual.

As rampas e os papéis cromáticos também organizam intenção, e os padrões de erro de renovação e de administração oferecem exemplos de mensagem junto ao campo e resumo. O futuro trabalho pode investigar como aproveitar essas relações sem converter toda a interface em uma única composição ou abstração genérica. Reaproveitamento possível é uma conclusão de pesquisa; preservar cada valor e implementação não foi decidido. [CP01, CP04–CP08](components-and-patterns.md); [VF01–VF06](visual-foundations.md).

## 6. O que caracteriza as referências positivas?

A preferência por logo, header, páginas de leitura e inscrição foi relatada pelo responsável. A investigação encontrou características que ajudam a explicar essa preferência, como interpretação de código, não como prova estética.

Nas páginas legais e de ajuda, o título e o subtítulo formam uma abertura deliberada. A largura de leitura é limitada, a hierarquia distingue artigo e apoio, o ritmo repete intervalos entre blocos e divisores, e os links permanecem sublinhados com estados próprios de foco. O aside concentra contato e documentos relacionados, enquanto avisos têm uma função distinta dos parágrafos comuns. Isso oferece mais relações explícitas entre conteúdo e apresentação do que uma sequência de cards equivalentes.

A composição editorial usa 2:1 entre colunas. A lembrança de razão áurea teve confirmação parcial em outros pontos: o formulário de inscrição usa literalmente `1.618fr` entre upload e seleção de documento existente, e painéis de passageiro e motorista usam `flex-[1.618]`. A intenção histórica não foi comprovada. O número não se torna exigência nem explicação universal para o refinamento percebido.

Na inscrição, ida e volta são separadas; embarque e desembarque recebem rótulos e ajuda; o resumo retoma as quatro paradas antes do envio. O documento pode ser novo ou reutilizado. Como interpretação, esses padrões dão contexto a escolhas parecidas e reduzem ambiguidade. As medidas, o comportamento real e a compreensão dessas versões das telas ainda precisam de avaliação. Os testes históricos já registravam dificuldade com descoberta e seleção de paradas, mas não vinculam inequivocamente o resultado à revisão atual; portanto, não demonstram que a composição hoje apreciada resolveu o problema. A referência positiva também tem limites, como selects de 36 px, misturas de convenções e um caso de ícone informativo em bloco âmbar.

No logo e header, a assinatura nominal e o símbolo compacto têm aplicações distintas conforme espaço. Os assets atuais foram preservados e alguns deles aparecem nas capturas do guia, conferidos iguais aos arquivos do app. O header do aplicativo foi analisado apenas por código. Os princípios transferíveis são hierarquia, contexto, largura e consistência de estados; copiar a página inteira não é uma conclusão desta pesquisa. [Referências internas, IR01–IR06](internal-design-references.md); [capturas VO01–VO03](visual-observations.md).

## 7. O que ensinam as duas gerações do STAPI Design?

Segundo o relato do responsável, ambas foram iniciativas pessoais para dar referências melhores a agentes de IA e tiveram adoção limitada. O v0 combina uma página demonstrativa com seis âncoras e um inventário Markdown amplo. Tem exemplos vivos e trechos recolhidos, mas a descoberta depende de navegação e interpretação de um documento que mistura implementação, protótipo e proposta. Regenerar o material depende do checkout do aplicativo e do Tailwind disponível.

O atual é um catálogo estático independente, gerado de HTML e JSON. São 72 receitas, com status da evidência, finalidade, uso e restrições, estados, teclado, adaptação, dependências e integração. Busca por nome, grupo e finalidade, controles de largura e cópia com alternativa manual favorecem consulta por item. O acervo tem fontes e ícones locais, procedência e saídas versionadas. Esses são mecanismos constatáveis; seu efeito sobre adoção não foi medido.

A continuidade visual inclui Inter, Liberation Sans, verde e papéis semânticos. A aplicação de cores e a hierarquia do catálogo mudaram; a prévia independente da homepage atual preserva outras fontes e se declara desatualizada em relação ao próprio guia. Não existe uma única fotografia homogênea de "STAPI Design" que deva ser transplantada para o produto.

O crescimento trouxe um limite persistente: consulta progressiva em interface não garante consulta econômica por agente que abre arquivos extensos. HTML, JSON, CSS e scripts ainda concentram muito material, e snippets dependem de wrapper e comportamentos do catálogo. A sintaxe interna de ícones é resolvida pelo gerador e não é uma tag Django disponível no app. O catálogo atual ajuda a explicar o contrato, mas continua sendo referência para adaptar, não uma biblioteca instalada. [Guia atual, DC01–DC22](stapi-design-current.md); [evolução, EV01–EV09](stapi-design-v0-and-evolution.md).

## 8. Quais obstáculos dificultam adoção?

Os repositórios mostram como localizar e copiar; não mostram quantas pessoas conseguem fazê-lo. Não foram localizados estudos de uso ou métricas de adoção dos próprios guias por iniciantes, o que impede atribuir a adesão limitada a uma causa única. Os testes recuperados avaliam fluxos do aplicativo, não a consulta e adaptação das receitas por desenvolvedores ou agentes.

Para alguém experiente em frontend, exemplos e contratos dão material útil, mas ainda exigem separar CSS demonstrativo, markup copiável e regras do produto. Para iniciantes, a orientação reduz escolhas soltas, enquanto pressupõe conhecimento de Django, ARIA e integração. Para agentes, IDs e receitas ajudam a busca dirigida; arquivos grandes, repetição e referências a outro repositório continuam consumindo contexto. Essas são avaliações interpretativas, sem ensaio de tarefas executado.

Outro obstáculo provável é a distância entre orientação e conveniência. Se um snippet requer adaptar estilos, localizar scripts, conferir tokens e reparar referências antes de funcionar no destino, a aparência pronta pode esconder trabalho de integração. O caminho futuro deve investigar esse custo e a manutenção da evidência quando o app muda. Esta etapa não escolhe a arquitetura documental ou de componentes que resolveria isso.

## 9. O que merece investigação para preservação?

O briefing já determina preservar nome e logotipo e prefere conservar a essência cromática. A pesquisa não reabre essas decisões. Também registra como direção relatada "Minimalista na estrutura, expressivo na identidade e humano na experiência", com acolhimento, clareza e profissionalismo; flat, arredondamento controlado e expressividade contextual. Apple anterior ao Liquid Glass e Material Design são referências de raciocínio, sem imitação estética exigida.

Como material para avaliar, há papéis semânticos de cor, hierarquia e largura das páginas de leitura, organização do header, contexto de paradas, revisão de inscrição, reuso de documentos, includes de domínio e receitas com proveniência. A home atual também possui mensagens de boas-vindas por período e perfil (`stapi@e45efd6e: src/core/services/HomeService.py:21-97`). Elas comprovam uma tentativa de comunicação contextual; sua adequação ao tom futuro e a diferentes públicos permanece aberta.

Nenhuma evidência torna definitivas as fontes, ícones, proporções, medidas, biblioteca de componentes ou estratégia de documentação. A identidade nacional unificada e a rejeição a white-label são diretrizes relatadas para o futuro produto, não uma conclusão técnica sobre implantação atual.

## 10. O que deve ficar para a próxima etapa?

A redação de fundamentos de marca pode usar agora uma descrição confiável do propósito, dos públicos, da distinção deliberada entre demonstração atual e possibilidade de produto futuro, do acervo existente e das qualidades percebidas. Para transformá-la em direção criativa e design system, continuam abertas a priorização de situações de uso, voz e expressividade, avaliação da essência cromática, tipografia, iconografia, relações espaciais, variantes e arquitetura de adoção.

Também faltam observação renderizada da revisão atual com dados sintéticos, correspondência entre testes históricos e mudanças posteriores, extensão da avaliação aos públicos e estados ainda não cobertos, teste de descoberta dos guias com iniciantes e agentes e definição de manutenção entre guia e produto. A eventual mudança para operação real é um assunto posterior, com decisões institucionais e de produto fora do foco visual atual.

O [registro de questões](open-questions.md) organiza essas lacunas sem convertê-las em tarefas de implementação autorizadas. O [índice de evidências](evidence-index.md) permite retornar ao código. A investigação fornece uma base para discutir o futuro; as decisões criativas e técnicas continuam pertencendo às etapas posteriores.
