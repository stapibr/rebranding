# STAPI — Direção de design

> **Estado:** versão 1.0 — 17 de dezembro de 2026. Direção criativa aprovada conceitualmente por Lucas e consolidada após revisão crítica independente. Não é uma especificação técnica final nem aprova antecipadamente soluções visuais.

## 1. Objetivo e relação com a marca

A direção de design traduz os [fundamentos da marca](brand-foundations.md) em critérios para a construção de uma linguagem visual e de interação própria. Ela estabelece intenções, preferências, restrições e perguntas; não seleciona antecipadamente fontes, bibliotecas de ícones, escalas, valores de tokens ou a arquitetura definitiva dos componentes.

O rebranding atual é uma consolidação visual, não uma substituição do nome, do logotipo ou da razão de existir do produto. Também não é uma autorização para redesenhar telas, alterar funcionalidades ou preparar o aplicativo para operação real.

## 2. Por que evoluir a linguagem visual

Durante o projeto integrador, a prioridade foi entregar um sistema funcional. Segundo Lucas, decisões de interface foram tomadas de maneira distribuída entre integrantes, frequentemente com apoio de agentes de IA e sem uma etapa coletiva suficiente de definição e aplicação de padrões. A investigação posterior identificou diferenças na hierarquia, nos espaçamentos, nas composições e nos contratos de componentes.

Uma interpretação plausível é que a direção pouco compartilhada, combinada com dificuldades de descoberta, aplicação, reutilização e manutenção das orientações já existentes, tenha contribuído para essas diferenças. A investigação documental não isolou suas causas nem mediu a adoção real. O problema não é inerente ao Tailwind, ao Bootstrap ou ao uso de inteligência artificial: criar critérios comuns pode ajudar, mas também é necessário investigar como torná-los fáceis de encontrar, aplicar e manter. Copiar interfaces existentes como referência pode perpetuar suas inconsistências; produzir novas composições sem um sistema comum pode criar outras.

O objetivo é construir uma identidade sólida que torne as futuras interfaces reconhecivelmente parte do mesmo produto, independentemente de quem as implemente. A qualidade visual deve resultar tanto da beleza das peças quanto das relações entre elas e da previsibilidade de sua utilização.

## 3. Direção criativa

**Minimalista na estrutura, expressivo na identidade e humano na experiência.**

### Minimalismo estrutural

Priorizar informação, ações, organização e clareza, evitando complexidade visual que não contribua para a tarefa. Minimalismo não implica retirar informações relevantes, reduzir indiscriminadamente a densidade, esconder controles ou produzir interfaces genéricas e vazias.

### Expressividade autoral

O STAPI deve possuir personalidade perceptível. Detalhes gráficos, escolhas cromáticas, tipografia, composição, iconografia, ilustrações, estados vazios e microinterações podem contribuir para uma identidade memorável. A expressão não deve ser limitada às páginas de autenticação, nem depender de ornamentação constante. Sua intensidade deve variar conforme a situação.

Em uma tarefa operacional, a expressividade pode surgir da precisão, da clareza e da qualidade dos detalhes. Em momentos de acolhimento, conclusão ou ausência de conteúdo, pode existir maior liberdade visual e textual. Em situações de erro, recusa ou indisponibilidade, a personalidade deve aparecer sobretudo na maneira respeitosa e útil de comunicar a dificuldade.

### Humanidade e clareza

A interface deve ser acolhedora sem infantilizar, direta sem ser ríspida e profissional sem reproduzir o vocabulário e a aparência da burocracia. O usuário deve compreender o que está vendo, o que aconteceu e o que pode fazer, inclusive quando não existe uma solução imediata.

## 4. Princípios de design

1. **Reduzir a burocracia, não apenas digitalizá-la.** O design deve evitar reproduzir visualmente a complexidade que o produto pretende reduzir. Alterações de processos e regras de negócio, quando necessárias, devem ser propostas separadamente.
2. **Respeitar o tempo e a atenção das pessoas.** Tornar ações recorrentes localizáveis e seus resultados compreensíveis; não exigir reaprendizagem a cada tela. O pitch já defendia “menos tempo no celular”: reduzir esforço e repetição, sem eliminar verificações necessárias ou sacrificar a clareza. Não otimizar permanência ou interação pela interação.
3. **Organizar a complexidade.** Apresentar informações conforme sua relevância, contexto e relação, sem ocultar obrigações ou estados importantes.
4. **Construir consistência por significado.** Elementos equivalentes devem ter aparência e comportamento previsíveis; necessidades genuinamente diferentes podem justificar variantes.
5. **Comunicar estados reais.** A interface deve distinguir identificação, solicitação, validação e execução de uma ação. Nunca usar aparência de sucesso para representar apenas uma etapa intermediária.
6. **Dar intenção às decisões visuais.** Espaço, peso, tamanho, forma, cor e movimento devem cumprir funções perceptivas, semânticas, funcionais ou expressivas identificáveis.
7. **Preservar acessibilidade e autonomia.** Não sacrificar legibilidade, foco, alvos interativos, compreensão ou navegação por causa de uma preferência estética.
8. **Acomodar contextos distintos.** Diferentes públicos podem necessitar de densidades e composições diferentes, sem fragmentar a identidade.
9. **Refinar os detalhes.** Considerar proporções, alinhamentos ópticos, consistência de estados, relações tipográficas e acabamento como partes da qualidade.
10. **Aprender com referências, sem imitá-las.** Entender o funcionamento das escolhas externas e internas, adaptando os princípios à personalidade do STAPI.
11. **Tornar a identidade sustentável.** Projetar elementos e padrões que possam ser descobertos, utilizados, ensinados e mantidos com facilidade.

Esses princípios orientam a avaliação das propostas. Não constituem permissão para modificar funcionalidades durante a exploração visual.

## 5. Linguagem formal e visual

### Continuidade da identidade

A primeira identidade visual (STEP), criada por Nicole e João Pedro, estabelecia segurança, conforto, leveza, estabilidade, precisão e confiança como sensações pretendidas. Seu traçado contínuo e suas curvas evocavam uma estrada, com o espaço negativo do S remetendo a um alfinete de mapa. A revisão 1.4 registra que o STAPI mantém o traçado associado à estrada e o símbolo S.

A proposta de evolução deve considerar esses conceitos como herança, não como um catálogo de formas a repetir. Conforto pode informar o acolhimento; leveza, a contenção visual; estabilidade e precisão, a coerência e a clareza. Essas relações são interpretações de design a investigar, não equivalências estabelecidas pelos autores originais.

A documentação atual identifica três composições (marca horizontal, marca com nome completo e símbolo S), cada uma em preto, verde e branco. Ela orienta utilizar branco em fundo escuro e preto ou verde em fundo claro, preservando as proporções. Consulte os arquivos SVG oficiais em `doc/logo-projeto/` no aplicativo quando a análise exigir geometria, proporções ou aplicações; não recrie o logotipo a partir de descrições ou imagens históricas.

### Cor

O nome e o logotipo permanecem; a essência cromática atual é uma referência de continuidade. As rampas e os papéis semânticos existentes devem ser investigados para identificar o que contribui para o reconhecimento e o que representa escolhas locais, históricas ou inconsistentes.

A paleta original foi desenvolvida por extração e harmonização de cores de um painel inspirativo sobre transporte, Brasil, administração e análise de dados. Verde para êxito, amarelo para cautela e vermelho para erro remetem ao semáforo; azul foi destinado a informações adicionais. Preto, branco e cinza compunham a base da interface. Essa semântica é uma referência histórica importante, não uma obrigação de conservar todos os valores cromáticos. Investigue como distinguir o verde institucional de um estado de sucesso, sem exigir uma segunda rampa verde por princípio. A cor não deve ser a única forma de comunicar um estado.

A cor deve orientar ações, estados, hierarquia e expressão sem se tornar a única fonte de significado. O uso de verde como elemento reconhecível não obriga a utilizar a cor de marca em todas as superfícies, textos ou ícones. Cores funcionais e identidade precisam manter relações inteligíveis. Os valores, a temperatura dos neutros, a nomenclatura e os mapeamentos futuros estão abertos.

### Tipografia e hierarquia

A tipografia é uma dimensão central da direção. A hierarquia não deve resultar somente de uma sequência de tamanhos. Deve considerar família, peso, tamanho, entrelinha, espaçamento entre letras, contraste, comprimento de linha, alinhamento, ritmo, posição e relação com os elementos vizinhos.

Uma abertura de página pode estabelecer claramente título, subtítulo e ações. Títulos de seção, títulos de cards, informações auxiliares, labels, dados, avisos e feedbacks precisam possuir papéis perceptíveis. A semântica de títulos no HTML deve ser respeitada independentemente da escala visual.

A seleção de famílias e a construção de uma escala tipográfica deverão considerar expressão, legibilidade, suporte ao português, numerais e dados, desempenho, licenciamento, disponibilidade e integração. Inter e Liberation Sans descrevem o acervo existente; não são escolhas obrigatórias para o futuro.

A escolha histórica de Inter para títulos e Liberation Sans para os demais textos procurava dialogar com as formas fluidas do logotipo e reforçar estabilidade, precisão e confiança, conforme o documento de identidade. Essas intenções merecem ser consideradas na comparação de famílias, mas não tornam as fontes atuais obrigatórias.

### Espaçamento, proporções e composição

O espaço comunica relações. Elementos relacionados devem ter proximidade suficiente para serem percebidos como parte do mesmo grupo; grupos distintos devem ser separados de maneira coerente. Padding, gap, margem, largura de leitura e dimensões internas precisam expressar uma lógica compartilhada, em vez de decisões isoladas.

Escalas modulares, proporções matemáticas e ajustes ópticos são instrumentos de exploração. A razão áurea é uma referência que Lucas já experimentou, não um requisito. A adequação ao conteúdo, ao dispositivo, à leitura e à operação prevalece sobre a aplicação rígida de qualquer proporção.

A composição não deve transformar toda informação em um card. Texto, espaço, divisores, superfícies e agrupamentos simples podem resolver relações de informação sem criar containers adicionais. O padrão adequado depende da função do grupo.

### Geometria

A preferência é por uma geometria equilibrada: cantos suavemente arredondados e proporções controladas, sem extremos de rigidez ou arredondamento exagerado. A organicidade e as curvas do logotipo existente devem ser consideradas para evitar conflito entre identidade e componentes.

Não se exige extrair os raios do logotipo nem reproduzir suas formas literalmente. Os agentes deverão investigar relações entre raio, dimensão, aninhamento e função dos elementos, preservando a possibilidade de formas específicas quando justificadas.

### Superfícies, bordas e elevação

A linguagem deve ser predominantemente flat. A hierarquia deverá ser estabelecida principalmente por tipografia, contraste, espaço, alinhamento, bordas, cores de superfície e agrupamento.

Sombras podem ser úteis para elementos sobrepostos, como menus e popovers, ou outras situações em que comunicar profundidade seja pertinente. Não devem ser o tratamento padrão de todos os cards. Gradientes e efeitos de vidro devem ser pouco recorrentes ou ausentes, salvo justificativa clara. Liquid Glass não é a direção pretendida.

### Iconografia e recursos gráficos

A iconografia deve ser coerente quanto a linguagem formal, peso óptico, alinhamento, dimensões e significado. A presença de um ícone deve facilitar identificação, leitura, orientação ou expressão, não simplesmente preencher espaço.

A biblioteca e os estilos finais permanecem abertos à pesquisa. A consistência de família, suporte ao domínio de transporte, integração, acessibilidade, licenciamento e custo de manutenção são critérios relevantes. Ícones não devem substituir rótulos necessários para compreender ações.

Ilustrações e outros recursos autorais podem reforçar a identidade quando apropriados. Não há uma direção ilustrativa única decidida, nem exigência de que todos os estados vazios usem ilustrações.

### Movimento e estados interativos

Transições e microinterações devem esclarecer mudança de estado, continuidade, resposta e hierarquia. A personalidade pode aparecer em detalhes de movimento, mas sem prejudicar desempenho, previsibilidade ou preferências de movimento reduzido. Duração, easing e padrões específicos serão investigados.

## 6. Referências internas: aprender antes de substituir

O próprio STAPI é a primeira fonte de referências. Lucas indicou como pontos positivos o logotipo, o header, as páginas de documentação e termos e a interface de solicitação de inscrição em rota.

A investigação encontrou evidências que ajudam a compreender essas preferências. São interpretações fundamentadas em código, não validação de qualidade visual ou de usabilidade da versão atual.

| Referência | Princípios a investigar e transferir |
| --- | --- |
| Logotipo | Simplicidade, geometria equilibrada, caráter humano e uso de versões conforme o espaço. |
| Header | Composição, alinhamento, proporções, agrupamento, navegação, estados e coerência da marca. |
| Documentação, termos, privacidade e LGPD | Relação título-subtítulo, hierarquia editorial, largura de leitura, ritmo, avisos e organização de conteúdo principal e aside. |
| Links nas páginas legais | Identificação, sublinhado, estados e relação com o texto. A preferência de Lucas é específica dessas páginas, não dos links de todo o aplicativo. |
| Solicitação de inscrição | Separação de ida e volta, contexto das paradas, ajuda, resumo de escolhas, documentos novos ou reutilizados e relação entre conteúdo e ações. |

A investigação identificou uma proporção de colunas de 2:1 nas páginas legais. Valores `1.618` foram encontrados em outras composições, incluindo a área de documentos da inscrição e alguns painéis. Isso confirma parcialmente a lembrança de Lucas, sem estabelecer a intenção histórica ou um requisito futuro.

As referências também possuem limitações. Não devem ser copiadas integralmente nem tratadas como prova de que os problemas anteriores de usabilidade já foram resolvidos. O objetivo é recuperar o raciocínio que as torna interessantes e verificar quais relações podem ser generalizadas.

Ver [referências internas](research/internal-design-references.md), [síntese, seção 6](research/synthesis.md) e [observações visuais](research/visual-observations.md).

O pitch original e seu roteiro são fontes conceituais e históricas: apresentam o problema, a redução de tarefas repetitivas e a proposta inicial. A aparência dos slides foi baseada em um template do Canva e não deve ser utilizada como referência estética. A documentação de identidade visual de maio e sua revisão de novembro são as fontes pertinentes à origem da marca; os registros do STEP devem ser diferenciados dos assets atuais do STAPI. A decisão pelo nome STAPI ocorreu em 26/10/2026, conforme a cronologia documentada nos [fundamentos da marca](brand-foundations.md); a atualização de 27/11/2026 documenta essa mudança posteriormente.

## 7. Referências externas e contrapontos

A Apple, especialmente a linguagem de interface anterior ao Liquid Glass, é uma referência de atenção aos detalhes, hierarquia, equilíbrio e refinamento. A intenção é compreender o que funciona e por quê, não copiar a aparência da Apple, a sua tipografia ou o seu minimalismo como modelo obrigatório.

O Material Design é uma referência de sistematização, organização de componentes, documentação e estados. Sua expressividade não precisa ser reproduzida integralmente. Outras referências poderão ser pesquisadas, inclusive produtos de setores diferentes, desde que contribuam para resolver questões do STAPI.

Deve-se evitar tanto a aparência de um dashboard genérico produzido por vibe coding quanto a de um sistema administrativo montado às pressas a partir de estilos padrão. Cards aninhados sem função, hierarquias arbitrárias, arredondamento exagerado, ornamentos repetidos, linguagem robótica e tendências aplicadas indiscriminadamente são sinais a investigar, não uma lista mecânica de proibições.

## 8. Voz e comunicação

A voz da marca deve ser natural, clara, respeitosa, acolhedora e suficientemente informal para não parecer um sistema burocrático. Use “passageiro” para o público geral e “estudante” quando a condição estudantil for relevante. Os estudantes são prioritários, não exclusivos; a linguagem não deve presumir que todos estudam. A expressividade precisa ser adequada à situação e compreensível para quem possui pouca familiaridade tecnológica. Não exige humor, trocadilhos, emojis ou frases elaboradas em todos os momentos.

A mensagem deve estabelecer, conforme as informações disponíveis: o estado real, sua consequência e o próximo passo possível. Deve explicar uma causa somente quando ela é conhecida pelo sistema ou informada por uma fonte autorizada. Não deve pressupor capacidades de análise automática de documentos, diagnósticos, decisões administrativas ou funcionalidades inexistentes.

| Situação | Exemplo exploratório | Condição para uso |
| --- | --- | --- |
| Solicitação que precisa de revisão | **Ops! Você precisa revisar sua solicitação.** Confira as pendências antes de continuar. | Existe um estado real que permite a revisão e um caminho para consultá-la. |
| Justificativa específica | Seu comprovante precisa ser enviado novamente. | A pendência foi explicitamente registrada; a interface não deduz a causa. |
| Análise em andamento | Sua solicitação está em análise. | O estado realmente corresponde à análise. Não prometer prazo não confirmado. |
| Falha técnica | Não conseguimos concluir esta ação. Tente novamente. | A ação não foi concluída e tentar novamente é uma orientação segura. |
| Estado vazio de inscrições | Você ainda não está inscrito em nenhuma rota. | É possível afirmar que não há inscrições; não confundir ausência de registros com erro de carregamento. |
| Embarque | Embarque registrado. | O registro foi concluído, não apenas a leitura do QR Code. |

Esses exemplos são exercícios de tom, não textos aprovados ou requisitos de funcionalidade. A expressão “Ops!” é uma possibilidade sugerida por Lucas para situações apropriadas, não uma regra universal. Em situações graves ou delicadas, uma formulação direta e sóbria pode ser mais acolhedora.

A pesquisa futura deverá desenvolver terminologia e padrões de mensagens, considerando boas-vindas, ajuda, confirmações, indisponibilidade, falta de vaga, solicitações devolvidas, erros, estados vazios e ações destrutivas. O conteúdo jurídico existente não deverá ser alterado como parte desse exercício.

## 9. Clareza semântica e contextos de uso

A pesquisa identificou distinções de domínio que precisam ser respeitadas na linguagem visual:

- Documento guardado não equivale a requisito atendido.
- Inscrição em rota não equivale a presença em uma viagem.
- Identificação pelo QR Code não equivale a embarque registrado.
- A escolha de um painel de usuário não equivale à concessão de uma permissão.

A semântica dos componentes, os rótulos, as cores e os estados precisam refletir essas diferenças. Uma aparência consistente não é suficiente se comunicar uma condição incorreta. A investigação de produto deve orientar a representação, sem alterar suas regras nesta etapa.

Passageiros, motoristas e administradores compartilham uma linguagem visual, mas não necessariamente a mesma densidade, composição ou intensidade expressiva. A priorização das situações para exploração ainda precisa ser refinada. O controle operacional pode exigir rapidez e clareza; análises administrativas podem exigir maior densidade e comparação; consultas de passageiros devem privilegiar compreensão e autonomia. Essas são hipóteses de design a verificar, não resultados de testes representativos.

## 10. Aprendizados do STAPI Design

As duas gerações anteriores do STAPI Design foram iniciativas pessoais de Lucas para dar referências mais confiáveis aos agentes e evitar amplificar inconsistências das interfaces existentes. A primeira geração aproximava-se mais da linguagem predominante do aplicativo. A segunda representou uma evolução da forma de pensar os elementos, suas relações e sua utilização, com maior intenção de padronização.

A investigação encontrou no v0 uma demonstração extensa e um inventário Markdown. Na versão atual, encontrou um catálogo estático independente com 72 receitas, finalidade, estados, restrições, dependências, adaptação, evidências e integração. Há recursos de busca e consulta por item, mas também arquivos extensos, contradições documentais, divergências entre tokens e snippets dependentes do ambiente demonstrativo.

A adesão limitada foi relatada por Lucas. Não foi medida diretamente e não pode ser explicada apenas pelo tamanho de uma página. Descoberta, entendimento, custo de adaptação, participação da equipe e manutenção são hipóteses relevantes.

O futuro design system deverá combinar uma linguagem clara com meios convenientes de utilizá-la. A documentação progressiva deve permitir descobrir fundações, componentes, padrões, conteúdo e exemplos conforme a tarefa. Um desenvolvedor com pouca experiência em UI deve encontrar uma maneira confiável de construir uma interface consistente sem resolver sozinho dezenas de decisões de design. Um agente deve localizar as instruções relevantes sem carregar o acervo inteiro em seu contexto.

A documentação não substitui a reutilização técnica. Também não se deve escolher antecipadamente uma estrutura de pastas, um gerador, uma biblioteca ou uma solução de integração. Essas decisões precisam ser proporcionais à arquitetura e à capacidade de manutenção da equipe.

Ver [guia atual](research/stapi-design-current.md), [evolução](research/stapi-design-v0-and-evolution.md) e [questões Q10–Q13](research/open-questions.md).

## 11. Critérios de qualidade e limites

Uma proposta deve ser avaliada pela coerência com a marca, clareza, hierarquia, expressividade contextual, consistência, acessibilidade, compreensão dos estados, responsividade, manutenção e facilidade de adoção. Também deve demonstrar como suas decisões se relacionam entre si, em vez de apresentar elementos isoladamente bonitos.

A investigação registrou dificuldades históricas de descoberta de cadastro e inscrição, compreensão de seletores, percepção de etapas e preenchimento de campos. Isso fundamenta a necessidade de estudar tais relações, mas não comprova que as dificuldades persistam na revisão atual. A cobertura de motoristas, administradores, menores e acessibilidade permanece incompleta. Ver [testes históricos](research/user-testing-evidence.md).

A direção visual não autoriza retirar avisos acadêmicos, prometer operação real ou conformidade com a LGPD, alterar permissões, processar documentos reais, redesenhar fluxos produtivos ou implementar funcionalidades. Questões dessas naturezas devem ser registradas para etapas posteriores.

## 12. O que permanece aberto

A direção já é suficientemente clara para investigar alternativas, mas não determina as soluções. Permanecem abertos os refinamentos cromáticos, a tipografia, a iconografia, as escalas, os raios, as superfícies, os padrões de composição, o tom em situações específicas, as variantes de componentes, a arquitetura documental e técnica, a governança e a estratégia de adoção.

Lucas revisou e aprovou esta direção no nível conceitual. Isso não aprova antecipadamente microtextos, escalas, bibliotecas, tokens, variantes ou outras soluções específicas. A próxima investigação deve testar propostas contra esses princípios, não tratá-los como uma lista de estilos fixos.
