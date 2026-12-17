# STAPI — Briefing de pesquisa e exploração do design system

> **Estado:** versão 1.0 — 17 de dezembro de 2026. Briefing aprovado conceitualmente por Lucas e consolidado após revisão crítica independente. Não é uma ordem de execução nem uma autorização de implementação.

## 1. Objetivo

Investigar, propor, avaliar e posteriormente consolidar as fundações de um design system próprio para o STAPI, de acordo com os [fundamentos da marca](brand-foundations.md) e a [direção de design](design-direction.md).

O resultado pretendido não é um conjunto de telas redesenhadas, mas uma linguagem visual coerente e sustentável: critérios, fundações, tokens, componentes, padrões de composição e interação, comunicação e meios de adoção que possam orientar a evolução futura do produto.

A pesquisa deve transformar a intenção dos responsáveis em propostas fundamentadas. Seja rigoroso quanto à intenção e aberto quanto à solução. Não confunda as escolhas existentes no código com escolhas aprovadas para o futuro.

## 2. Contexto e fontes de trabalho

Antes de explorar soluções, leia os fundamentos da marca e a direção de design. Consulte a documentação de pesquisa conforme o assunto, evitando reproduzir a investigação inteira no contexto de cada agente.

| Documento | Finalidade |
| --- | --- |
| [Síntese](research/synthesis.md) | Visão consolidada do produto e do acervo atual. |
| [Complemento de contexto](research/context-update.md) | Esclarecimentos sobre estágio, privacidade, equipe e objetivos. |
| [Questões em aberto](research/open-questions.md) | Decisões pendentes e lacunas de evidência. |
| [Fundações atuais](research/visual-foundations.md) | Inventário técnico das decisões visuais existentes. |
| [Componentes e padrões](research/components-and-patterns.md) | Reutilização, inconsistências e contratos de interface. |
| [Referências internas](research/internal-design-references.md) | Interfaces apreciadas por Lucas e evidências de suas relações visuais. |
| [STAPI Design atual](research/stapi-design-current.md) e [evolução](research/stapi-design-v0-and-evolution.md) | Aprendizados das tentativas anteriores, inclusive adoção e manutenção. |
| [Testes históricos](research/user-testing-evidence.md) | Evidências documentais de dificuldades relatadas por usuários. |
| [Fontes](research/sources.md), [metodologia](research/methodology.md) e [índice de evidências](research/evidence-index.md) | Rastreabilidade, revisões e limites da investigação. |

Considere também as fontes primárias descritas na seção final dos fundamentos da marca: os anexos históricos `Projeto Integrador.pdf`, `roteiro_do_PITCH.pdf`, `identidade-visual.old.zip` e `doc-id-visual.new.md`, além da ata da issue #322 (repositório histórico indicado na investigação: `PI-InfoWeb-CNAT/2026-STAPI`; endereço a confirmar) e dos registros privados da votação. O pitch é fonte conceitual e histórica, não visual; sua aparência veio de um template do Canva. A revisão 1.4 da identidade está também localizada no repositório `stapibr/stapi`, em `doc/identidade-visual/doc-id-visual.md`; as nove variantes oficiais do logotipo estão em `doc/logo-projeto/`. Essas cópias atuais não foram confrontadas byte a byte com os anexos. Consulte os originais apenas quando pertinente e acessíveis, sem presumir que estejam no repositório de rebranding nem publicar capturas privadas sem autorização.

A investigação de **12/12/2026** examinou o aplicativo no commit então identificado como `e45efd6e`, o STAPI Design atual em `59ba018a` e um snapshot v0 identificado por manifesto SHA-256. Houve observação estática dos guias, mas não execução ou renderização do aplicativo, novos testes com usuários ou auditoria completa de acessibilidade. Não é necessário repetir essa investigação geral. Reabra as fontes específicas quando precisar conferir uma evidência, esclarecer divergências ou analisar algo não coberto.

**Atualização da procedência técnica (17/12/2026).** O repositório oficial informado por Lucas é `stapibr/stapi`, cujo histórico passou por limpeza e reescrita com `git filter-repo`. O fork `luuuuuqui/stapi` é usado para preparar mudanças de arquitetura, configuração de ambiente e documentação antes de eventual integração ao repositório oficial. Lucas mantém cinco **cópias locais do mesmo projeto**, `stapi1` a `stapi5`, para trabalho paralelo; `stapi5` é um diretório associado ao fork, **não** uma versão do STAPI nem uma arquitetura já adotada. Não presuma que mudanças do fork chegaram à `dev` ou à `main` da organização.

As referências a SHAs, remotos e caminhos de arquivos nos relatórios da investigação descrevem o **snapshot examinado em 12/12/2026**, não necessariamente o histórico Git acessível hoje. Os SHAs afetados pela reescrita podem ter mudado e alguns arquivos podem ter sido removidos ou movidos. Os relatórios continuam úteis como evidência histórica, mas **qualquer citação técnica que precise ser reproduzida deverá ter commit, caminho e conteúdo reconciliados com a revisão atual**. Não substitua os hashes antigos por valores adivinhados; evite repetir uma auditoria completa quando uma verificação localizada bastar.

Na revisão analisada em 12/12, o aplicativo utilizava Django com templates SSR, Tailwind standalone e JavaScript Vanilla, além de includes compartilhados, infraestrutura de toasts e montagens locais. Lucas informou também uma proposta em desenvolvimento para modularização em `src/apps/`, com templates e recursos globais e específicos de domínio; a estrutura não deve ser tratada como implantada ou final sem conferir o estado do código utilizado. As observações históricas são contexto para avaliar viabilidade e reaproveitamento, não obrigação de conservar decisões antigas.

## 3. Autoridade das decisões

### Invariantes

- Nome e logotipo existentes.
- Identidade institucional nacional unificada, sem white-label como direção do produto.
- Propósito de facilitar o acesso à educação e reduzir as dificuldades do transporte acadêmico público.
- Estudantes como público prioritário, mas não exclusivo; preservar “passageiro” como termo geral, sem alterar regras de elegibilidade.
- Respeito à situação atual de demonstração e aos limites de privacidade, segurança e operação.
- Escopo visual nesta etapa; nenhuma mudança produtiva autorizada por este briefing.

### Diretrizes de exploração

- Preservação preferencial da essência cromática, com possibilidade de refinamentos fundamentados.
- Estrutura minimalista, identidade expressiva, experiência humana e comunicação clara.
- Linguagem predominantemente flat, geometria equilibrada e hierarquia intencional.
- Expressividade contextual, simplicidade, acessibilidade e manutenção proporcional à equipe.
- Uso das referências internas e externas como fontes de raciocínio, sem imitação obrigatória.
- Continuidade com as intenções históricas do logotipo: segurança, conforto, leveza, estabilidade, precisão e confiança, sem transformar interpretações formais em requisitos arbitrários.
- Respeito ao tempo e à atenção, especialmente nas tarefas recorrentes.

### Decisões delegadas à pesquisa

Famílias tipográficas, escalas, contrastes, iconografia, rampas, tokens, espaçamentos, proporções, raios, bordas, superfícies, elevação, movimento, anatomias, variantes, padrões, voz, documentação, mecanismos de reutilização e governança.

Esses assuntos podem ser investigados, comparados e propostos pelos agentes. A escolha final deve ser revisada e aprovada pelos responsáveis pelo projeto. Divergências justificadas em relação às diretrizes podem ser apresentadas como alternativas, nunca adotadas silenciosamente. Em caso de contradição entre uma proposta e um invariante, sinalize-a antes de prosseguir.

## 4. Escopo operacional

Este briefing destina-se à pesquisa externa e à exploração das fundações. A eventual produção de artefatos exploratórios deve ocorrer de maneira isolada, com dados sintéticos, no repositório de trabalho ou ambiente expressamente autorizado. Amostras de componentes e pequenos estudos de composição são instrumentos de avaliação, não propostas de substituição de páginas reais.

Não está autorizada a modificação de código, templates, estilos, scripts ou assets nos repositórios do aplicativo e das versões anteriores do STAPI Design; a instalação de dependências nesses repositórios; a alteração de bancos, dados, configurações e permissões; a realização de adequação à LGPD; a retirada de avisos acadêmicos; a implantação de funcionalidades; ou o redesign e a migração de telas existentes.

Caso sejam usados os ambientes anteriormente indicados por Lucas, trate `~/code/stapi1` a `~/code/stapi5` (cópias locais, sem pressupor o mesmo commit ou remoto em todos), `~/code/stapi-design` e `~/code/stapi-design-v0` como fontes de consulta. Verifique branch, remoto, commit e modificações locais antes de qualquer comparação; `stapi5` trabalha com o fork pessoal. O repositório separado `stapibr/rebranding`, normalmente em `~/code/stapi-rebranding`, é o espaço documental de trabalho. A autorização concedida por Lucas para versionar e publicar nesse repositório deve ser interpretada dentro do escopo da tarefa efetivamente executada e nunca se estende às fontes. Respeite o estado existente, as instruções `AGENTS.md` onde houver e quaisquer restrições expressas no pedido em curso.

Não exponha credenciais, dados pessoais, arquivos reais de passageiros ou informações desnecessárias dos participantes dos testes. Não apresente o produto como operacional ou juridicamente adequado. Não realize testes com usuários reais sem autorização e preparação apropriadas.

## 5. Linhas de investigação

### 5.1 Referências e fundamentos perceptivos

Pesquise sistemas de design, produtos e literatura pertinente para compreender os princípios que sustentam hierarquia, legibilidade, organização espacial, expressividade, consistência e interação. Investigue tanto referências próximas ao contexto público quanto produtos de outros domínios que resolvam problemas relevantes de maneira interessante.

A Apple anterior ao Liquid Glass e o Material Design são referências iniciais, não um limite de pesquisa. Para cada referência relevante, explique a característica observada, a razão de sua pertinência, o que é transferível ao STAPI e o que não é. Diferencie diretrizes documentadas, observações estéticas e interpretações próprias.

Priorize documentação oficial, padrões reconhecidos, estudos e fontes primárias. Registre URLs, datas ou versões quando relevantes. Não reproduza grandes trechos, assets proprietários ou estilos de marca sem verificar condições de uso. Evite catálogos extensos de inspiração sem ligação com uma pergunta concreta.

### 5.2 Cor e identidade

Investigue a essência cromática atual, sua relação com o logotipo, as rampas em OKLCH, os papéis semânticos e as divergências de mapeamento entre aplicativo e catálogo. Proponha alternativas que mantenham continuidade visual, expliquem a relação entre cor de marca, neutros e feedback e demonstrem aplicação em diferentes contextos.

Avalie contraste, distinção de estados, uso não exclusivo de cor, consistência, escalabilidade e custo de adoção. Uma alteração de valores deve responder a um problema ou oportunidade identificável; a novidade por si só não é justificativa. A semântica histórica remete ao semáforo (verde, amarelo e vermelho), com azul para informação; considere a relação entre verde institucional e verde de êxito, distinguindo papéis semânticos de valores específicos.

### 5.3 Tipografia, ritmo e proporções

Investigue alternativas tipográficas adequadas à identidade e aos usos do produto, sem obrigação de abandonar ou manter as famílias existentes. Compare legibilidade em português, pesos, numerais, comportamento em diferentes tamanhos, personalidade, desempenho, licenciamento e disponibilidade. Considere a intenção original das famílias Inter e Liberation Sans (fluidez, estabilidade, precisão e confiança), sem obrigação de mantê-las.

Proponha papéis tipográficos e relações entre títulos, subtítulos, textos, labels, metadados, dados, avisos e elementos interativos. Explore tamanho, peso, altura de linha, espaçamento entre letras e comprimento de linha conjuntamente. Considere a relação entre semântica HTML e aparência.

Investigue escalas de espaçamento, ritmo vertical, larguras, grids e relações proporcionais. Utilize proporções matemáticas como ferramentas de comparação, não como exigências estéticas. Demonstre como as relações se comportam em conteúdo curto, longo, denso e em diferentes dimensões de viewport.

### 5.4 Geometria, superfícies, iconografia e movimento

Proponha uma linguagem equilibrada de formas, raios, bordas e superfícies compatível com o logotipo preservado. Quando a tarefa exigir o exame da marca, consulte as nove variantes vetoriais oficiais em `stapibr/stapi:doc/logo-projeto/` e as regras de aplicação da revisão 1.4 em `stapibr/stapi:doc/identidade-visual/doc-id-visual.md`, verificando a revisão acessível. Não redesenhe o logotipo nem deduza sua geometria atual a partir dos rascunhos históricos do STEP. Avalie profundidade seletiva e alternativas de separação visual sem depender de sombras.

Compare opções iconográficas pela qualidade formal, cobertura de necessidades do domínio, consistência de pesos e tamanhos, legibilidade, licenciamento, desempenho e integração técnica. Investigue o tratamento de ícones ao lado de texto e em ações que dependem de rótulos acessíveis.

Explore movimento como apoio à compreensão de estado e interação, incluindo redução de movimento e custos de desempenho. Considere ilustrações, estados vazios e recursos autorais sem transformá-los em uma exigência para cada componente.

### 5.5 Componentes e padrões

Parta do inventário existente e identifique quais peças gerais, componentes de domínio e padrões de composição são necessários. Investigue, por exemplo, botões, links, formulários, campos e seletores, cards, tabelas, listas, alertas, toasts, badges, modais, menus, navegação, estados vazios, erros, carregamento, confirmações e uploads.

Para as peças exploradas, descreva finalidade, anatomia, relações espaciais, variantes, estados, conteúdo, comportamento responsivo, acessibilidade, quando usar e quando não usar. Diferencie necessidade de design de regras de negócio e contratos reais do sistema. Não imponha a mesma composição a tarefas com densidades e funções diferentes.

Use exemplos de domínio para avaliar a linguagem: paradas de ida e volta, inscrição e renovação, documentos guardados e requisitos, identificação por QR e confirmação de embarque, listas operacionais e análises administrativas. Os exemplos devem respeitar as distinções verificadas no código, não criar funcionalidades por conveniência do protótipo. Quando um estudo envolver cabeçalho ou identificação institucional, considere a possível coexistência da identificação municipal com a marca STAPI, conforme os [fundamentos, seção 8](brand-foundations.md#8-identidade-nacional-unificada), sem pressupor white-label nem impor brasões ou marcas adicionais a toda amostra.

### 5.6 Voz e conteúdo

Proponha critérios de comunicação que traduzam humanidade e clareza em títulos, descrições, labels, instruções, mensagens, estados vazios, confirmações e situações difíceis. Apresente alternativas de tom e explique quando cada uma funciona.

Teste a comunicação diante de solicitação que precisa de revisão, falta de vaga, documento recusado, falha técnica e indisponibilidade. Mostre como a interface responde quando conhece a causa específica e quando possui apenas um estado genérico. Não invente diagnósticos, justificativas administrativas, prazos ou capacidade automática de leitura de documentos.

A terminologia deve distinguir estados de domínio e preservar informações necessárias para a decisão. Use “passageiro” para o público geral; não restrinja os exemplos a estudantes quando a condição estudantil for irrelevante. Não deduza regras de elegibilidade do perfil de passageiro. O texto deve ser compreensível para pessoas com pouca familiaridade tecnológica. Não altere a redação jurídica vigente no exercício.

### 5.7 Acessibilidade e contextos de utilização

Investigue critérios verificáveis para contraste, foco, navegação por teclado, nomes acessíveis, leitura assistiva, zoom, reflow, tamanho de alvos, comunicação não dependente exclusivamente de cor, movimento reduzido e dispositivos móveis. Consulte versões atuais das referências normativas pertinentes antes de fixar requisitos. Não declare conformidade sem avaliação apropriada.

Considere diferentes densidades e condições de uso, sem presumir que todos os públicos tenham o mesmo dispositivo, conexão ou familiaridade tecnológica. Se a avaliação exigir renderização do aplicativo, registre a necessidade de um ambiente autorizado com dados sintéticos. Não confunda a avaliação de uma amostra com a avaliação de todo o produto.

Os registros históricos das issues 320 e 343 e do documento de testes justificam investigar descoberta de ações, percepção de etapas, compreensão de seletores e feedback. Não comprovam a persistência dos problemas na revisão atual; a relação entre sessões, versões e retestes permanece aberta.

### 5.8 Arquitetura, documentação e adoção

Investigue como as decisões aprovadas poderão se tornar uma linguagem efetivamente reutilizável no contexto do aplicativo existente. Compare caminhos para centralização de tokens, componentes, convenções, exemplos, integração e manutenção, evitando abstrações que adicionem trabalho desnecessário.

O futuro design system deve ser intuitivo para pessoas experientes, desenvolvedores com pouca experiência em UI e agentes de IA. Considere documentação progressiva, índices, referências pesquisáveis, exemplos de uso, contratos, instruções de descoberta e mecanismos de reutilização que reduzam decisões locais.

A versão atual do STAPI Design possui 72 receitas e mecanismos de descoberta, mas apresenta dependências de demonstração, divergências de tokens e documentação extensa. Avalie por que um snippet aparentemente pronto ainda pode exigir adaptação e como reduzir esse custo. Não presuma uma causa única para a adoção limitada.

A arquitetura deve considerar uma equipe provavelmente pequena, o custo de sincronizar documentação e implementação, a evolução de versões e a facilidade de contribuição. A reorganização em preparação no fork inclui propostas de separação por domínio, ajustes nos ambientes e revisão dos guias para contribuição; isso poderá alterar localização de templates e componentes, mas ainda precisa ser verificado antes de qualquer integração. Não determine uma stack, estrutura de diretórios, gerador ou biblioteca antes de comparar alternativas proporcionais. Decida primeiro as necessidades do design system; só então proponha uma implementação compatível com a arquitetura efetivamente adotada.

## 6. Metodologia sugerida

### Etapa A — Alinhamento e recorte

Considere que Lucas já leu e aprovou conceitualmente os três documentos-base. Faça uma verificação de coerência e levante apenas lacunas ou contradições materiais, sempre com indicação da seção e do impacto. Não reabra nome, logotipo ou identidade institucional sem nova decisão explícita do responsável. Priorize perguntas que não possam ser respondidas pelas fontes disponíveis. Prepare a distribuição de responsabilidades conforme a necessidade, sem exigir uma swarm de tamanho fixo.

Registre como saída desta etapa um **recorte curto da primeira rodada**, com perguntas de pesquisa, situações e tarefas prioritárias, critérios de comparação e limites. Considere a prioridade histórica de passageiros e motoristas sem excluir contextos administrativos necessários. Submeta a Lucas escolhas de prioridade que alterem significativamente o foco do produto; não é necessário solucionar antecipadamente todas as questões em aberto.

### Etapa B — Pesquisa dirigida

Explore as linhas relevantes em módulos, com cada agente ou sessão tendo uma pergunta específica. Use os relatórios existentes antes de examinar novamente o código. Forneça contexto compartilhado suficiente para manter coerência, mas não carregue documentos irrelevantes em cada tarefa.

A pesquisa pode ocorrer em paralelo quando as perguntas são independentes. Nas relações entre cor, tipografia, geometria, comunicação e componentes, coordene resultados para evitar decisões conflitantes.

### Etapa C — Alternativas e exploração comparativa

Desenvolva alternativas suficientemente distintas para evidenciar trade-offs reais. Explique sua compatibilidade com os fundamentos, possíveis desvantagens, riscos, condições de uso e integração. Não produza variações arbitrárias apenas para atingir uma quantidade determinada.

Antes de produzir as amostras, combine para cada comparação o conteúdo, as condições de uso e o suporte visual que permita observá-las sob condições equivalentes. Escolha esse suporte conforme a pergunta e os recursos autorizados, sem impor antecipadamente uma stack ou o formato definitivo do design system.

Use amostras comparáveis com o mesmo conteúdo e condições. Quando apropriado, apresente uma composição simples, um formulário, uma listagem densa, um estado vazio, um alerta e situações de feedback como estudos isolados. Não reproduza nem substitua telas produtivas. A quantidade de amostras deve ser proporcional à dúvida investigada.

### Etapa D — Revisão cruzada entre modelos

Use modelos de diferentes famílias, como os da OpenAI e do Google, para questionar e refinar propostas sob a mesma direção criativa. Um modelo pode elaborar uma proposta e outro atuar como revisor, identificando incoerências, alternativas e pontos cegos. Os papéis podem variar conforme a tarefa.

A revisão não deve se transformar em dois rebrandings independentes posteriormente misturados. Registre divergências importantes, argumentos, evidências e razões para aceitar ou rejeitar contribuições. O responsável pelo produto conserva a decisão final.

A metodologia é agnóstica quanto ao modelo. A utilização de modelos mais caros deve ser reservada às decisões em que a profundidade adicional justifique o custo. Não há obrigação de recorrer a um modelo específico nem de criar agentes adicionais sem uma necessidade concreta.

### Etapa E — Validação humana e refinamento

Apresente propostas em unidades revisáveis, demonstrando suas relações e efeitos. Distinga as evidências de três atividades, quando pertinentes:

- **Revisão autoral:** Lucas avalia identidade, expressividade e qualidade percebida; João Pedro participa quando decisões de adoção, integração ou manutenção exigirem seu envolvimento. Isso não comprova usabilidade para o público final.
- **Ensaio de adoção:** uma pessoa ou um agente sem participação prévia na criação pode, quando viável, tentar localizar uma receita, selecionar uma variante ou montar um formulário. Registre o contexto e as dificuldades observadas; a existência de documentação não comprova facilidade de uso.
- **Compreensão da interface:** avalie separadamente se passageiros e outros públicos compreendem rótulos, estados e próximos passos. Estudos com usuários reais dependem de autorização e preparação próprias, e não são obrigatórios em toda rodada.

Identifique participantes, método e limites de cada avaliação. Não converta aprovação dos responsáveis nem um teste com amostra isolada em evidência de compreensão ou acessibilidade de todo o produto.

### Etapa F — Consolidação

Somente após aprovação das escolhas relevantes, consolide as fundações, contratos, padrões, documentação e critérios de qualidade. Defina uma estratégia de integração e migração como proposta posterior, sem executá-la automaticamente. A implementação em produção, a revisão de segurança e a adequação jurídica exigem autorização e escopo próprios.

## 7. Entregáveis esperados

Organize os resultados em Markdown modular, com índices e referências navegáveis. Não repita integralmente os fundamentos em cada documento. A organização definitiva deverá considerar as convenções existentes do repositório de trabalho.

| Entregável | Conteúdo esperado |
| --- | --- |
| Registro de pesquisa | Perguntas, fontes, achados, limites e implicações para o STAPI. |
| Propostas de fundações | Alternativas comparáveis, critérios, amostras, trade-offs e recomendação fundamentada. |
| Estudos de componentes e padrões | Anatomias, estados, variantes, exemplos isolados e relações com o domínio. |
| Direção de voz e conteúdo | Princípios, terminologia, exemplos condicionados aos estados e situações difíceis. |
| Proposta de adoção | Opções de arquitetura, documentação progressiva, reutilização, integração e manutenção. |
| Registro de revisão | Contrapontos dos modelos, avaliações humanas, divergências e respostas. |
| Registro de decisões | Escolhas aprovadas, justificativas, alternativas descartadas, implicações e questões em aberto. |
| Síntese e recomendação | Direção coerente das fundações e proposta de próximos passos, distinguindo pesquisa, aprovação e implementação. |

Documente evidências utilizando caminhos, revisões, símbolos e linhas quando pertinentes. Para referências externas, inclua fonte, URL e contexto. Diferencie fatos observados, relatos, interpretações, hipóteses e decisões. Não converta uma preferência estética em fato de usabilidade nem uma recomendação em escolha aprovada.

## 8. Critérios de avaliação

| Critério | Pergunta de avaliação |
| --- | --- |
| Identidade | A proposta possui personalidade reconhecível, preserva nome e logotipo e faz sentido para o STAPI? |
| Continuidade | O refinamento aproveita o acervo existente quando pertinente e justifica as mudanças? |
| Hierarquia | O usuário consegue distinguir informação principal, contexto, ações e estados? |
| Coerência | As fundações, componentes e composições utilizam a mesma lógica visual? |
| Respeito ao tempo | As tarefas recorrentes exigem apenas o esforço necessário, sem sacrificar clareza, controle ou verificações legítimas? |
| Expressividade | A identidade aparece de maneira autoral e adequada ao contexto, sem interferir na tarefa? |
| Clareza operacional | A representação corresponde ao estado real do sistema e explica os próximos passos possíveis? |
| Acessibilidade | A proposta considera critérios verificáveis e explicita o que foi ou não testado? |
| Responsividade | Os padrões se adaptam ao conteúdo e aos dispositivos sem depender de medidas arbitrárias? |
| Viabilidade | A solução pode ser integrada à arquitetura existente sem introduzir complexidade desproporcional? |
| Adoção | Humanos e agentes conseguem descobrir, compreender e usar as regras sem esforço excessivo? |
| Sustentabilidade | Uma equipe pequena consegue manter a linguagem, a documentação e a implementação coerentes? |
| Honestidade | A comunicação respeita o estágio do produto e não promete funcionalidades ou garantias inexistentes? |

Esses critérios não formam uma pontuação automática. Priorize conflitos relevantes, explicite os trade-offs e permita que os responsáveis decidam quando houver mais de uma solução defensável.

## 9. Questões que merecem revisão

A conversa anterior fornece direção suficiente para iniciar a redação e preparar a exploração. Não é necessário responder tudo antecipadamente. As seguintes questões devem permanecer localizáveis para quando suas respostas se tornarem relevantes:

- Q02: quais contextos e tarefas terão maior peso nas primeiras amostras?
- Q03: como equilibrar naturalidade, informalidade e sobriedade em situações específicas?
- Q05–Q09: quais decisões visuais e contratos de componentes melhor representam a marca e atendem às necessidades reais?
- Q10–Q13: quais mecanismos reduzem descoberta, adaptação e manutenção para humanos e agentes?
- Q15 e Q18: quais evidências adicionais são necessárias para validar percepções e compreender os testes históricos?

A mudança de estágio do produto (Q01), a revisão de privacidade e participação de menores (Q17) e as funcionalidades futuras (Q16) continuam fora do escopo visual imediato. A recuperação da história exata do v0 (Q14) só se justifica se resolver uma dúvida pertinente. O registro original de questões permanece a referência detalhada.

## 10. Princípio de encerramento

A qualidade da pesquisa não deve ser medida pelo número de agentes, documentos, alternativas ou tokens consumidos. Deve ser medida pela capacidade de produzir escolhas conscientes, coerentes e verificáveis, compatíveis com a identidade e a realidade do STAPI.

A marca deve continuar pertencendo aos responsáveis pelo produto. Os agentes contribuem com investigação, alternativas, críticas e evidências; não substituem o conhecimento histórico, a visão e a aprovação humana.
