# Tipografia e organização espacial

## Escopo e procedência

Frente 2A de P1/P2/P4, pesquisada em 18/12/2026 com a [base comum](evidence-and-samples.md). Passageiro e motorista com veículo parado são centrais; administração verifica transferência. Sem renderização, escolha final de família, tokens ou teste com usuários. Inter e Liberation Sans são referências históricas, não decisões futuras.

O Gemini produziu um rascunho, mas a execução foi interrompida por cota do Antigravity. O coordenador conferiu fontes e reescreveu este relatório antes da revisão independente. Foram retiradas estimativas de KB/economia percentual, prescrições de implementação e extrapolações de estudos que não sustentavam mínimos universais. Permanecem apenas achados rastreáveis abaixo; não se atribui ao rascunho uma conclusão autônoma validada.

## Achados e consequências

### T1 — Papéis antes de tamanhos

**Perguntas:** P1/P4. **Fonte:** [Material 3, Applying type](https://m3.material.io/styles/typography/applying-type), documentação contínua consultada em 18/12/2026; conteúdo oficial indexado consultável, embora a abertura direta da documentação Material dependa de JavaScript. **Evidência:** diferencia funções de texto e relaciona tamanho, entrelinha e espaçamento. A referência a papéis descreve propósito, não os níveis HTML. É orientação de sistema externo, não norma para o STAPI.

**Aplicação possível:** nomear título, contexto, orientação, label, ajuda, dado, estado e ação; podem compartilhar tamanho e ainda diferir por peso, posição e agrupamento. Em S1, dar prioridade à escolha e ao resumo; em S2, à pessoa e aos dados operacionais. **Onde falha/limite:** importar todo o inventário Material produz papéis sem necessidade; transformar ajuda em texto minúsculo para reproduzir uma escala compromete a tarefa. Não há teste local que determine quantos estilos bastam. **Comparação futura:** explicar a função de cada texto e quais sinais a distinguem, com número de diferenças proporcional às tarefas.

### T2 — A hierarquia precisa adaptar composição, além de ampliar letras

**Perguntas:** P1/P4. **Fonte:** [Apple, Get started with Dynamic Type, WWDC24, sessão 10074](https://developer.apple.com/videos/play/wwdc2024/10074/), 2024, transcrição consultada em 18/12/2026, especialmente capítulos 3:11 e 6:00. É referência datada anterior ao Liquid Glass. **Evidência:** estilos semânticos preservam hierarquia durante ampliação; arranjos horizontais podem se tornar verticais; altura fixa e limite de linhas podem cortar texto.

**Aplicação possível:** S1 mantém direção e função de cada parada ao empilhar; S2 admite altura variável de registros e paradas completas. **Onde falha/limite:** as APIs e medidas da Apple pertencem a plataformas nativas; não copiar SF Pro, pontos, interface ou Dynamic Type como solução para web. Empilhamento também aumenta rolagem. **Comparação futura:** anotar se crescimento de texto preserva associações e acesso, sem impor que todo grupo mude de orientação no mesmo ponto. Os requisitos web e seus níveis estão no relatório de acessibilidade.

### T3 — Proximidade e região comum são pistas diferentes

**Perguntas:** P1/P2. **Fonte:** [Wagemans et al., 2012, A century of Gestalt psychology in visual perception: I](https://pubmed.ncbi.nlm.nih.gov/22845751/), DOI `10.1037/a0029333`; resumo e [seção 3.2.3 indexada no artigo](https://pmc.ncbi.nlm.nih.gov/articles/PMC3482144/) consultados em 18/12/2026. **Evidência:** revisão da literatura distingue agrupamento por proximidade/semelhança e região comum; elementos dentro de uma fronteira podem ser percebidos como grupo. Não determina gaps ou superfícies para interfaces.

**Aplicação possível:** manter label, ajuda e escolha mais próximos que grupos diferentes; avaliar se divisor separa registros de S2 ou se uma região comum esclarece uma associação perdida. **Onde falha/limite:** experimentos perceptivos com estímulos simples não demonstram melhora em formulários móveis; múltiplas regiões aninhadas podem criar competição. **Comparação futura:** observar qual pista sustenta o grupo após quebras longas. Superfície não é necessária por princípio; é uma hipótese para uma fronteira específica.

### T4 — Tamanho nominal não descreve sozinho a legibilidade

**Perguntas:** P1/P4. **Fonte:** [Legge e Bigelow, 2011, Does print size matter for reading?](https://pubmed.ncbi.nlm.nih.gov/21828237/), DOI `10.1167/11.5.8`, registro/resumo indexado consultado em 18/12/2026; abertura integral PMC bloqueada por verificação de navegador. **Evidência utilizada:** tamanho e forma dos símbolos são variáveis relevantes para legibilidade; a revisão trata tamanho e desempenho de leitura. Não se extrai daqui um piso em CSS px ou ganho para os públicos do STAPI.

**Aplicação possível:** comparar altura aparente, aberturas e distinção de glifos, além do número declarado para o tamanho. **Onde falha/limite:** mesma medida CSS não produz a mesma presença visual entre famílias, e leitura contínua não equivale à consulta de uma parada. Sem distância, tela e avaliação correspondente, converter resultados angulares em mínimos móveis seria indevido. **Comparação futura:** começar em condição nominal equivalente e registrar ajustes ópticos de forma explícita, sem favorecer uma candidata reduzindo conteúdo ou encolhendo corpo para caber.

### T5 — Comprimento de linha, entrelinha e tracking dependem do papel

**Perguntas:** P1/P2/P4. **Fontes:** [Material 2, Understanding typography](https://m2.material.io/design/typography/understanding-typography.html), referência histórica oficial indexada, e [Material 3, Applying type](https://m3.material.io/styles/typography/applying-type), consulta em 18/12/2026. **Evidência:** M2 relaciona comprimento de linha à leitura de texto em inglês; M3 relaciona entrelinha e tamanho e alerta para texto apertado ou linhas pouco coesas. São orientações, não faixas normativas brasileiras.

**Aplicação possível:** restringir expansão de instruções em tela larga e evitar colunas que estreitem desnecessariamente S1 no celular. Dar espaço suficiente a acentos e linhas quebradas; avaliar títulos multilinha separadamente de parágrafos e labels. Tracking deve ser examinado com a família e o tamanho, sem apertar nomes ou expandir todo texto para parecer expressivo. **Onde falha/limite:** impor um mínimo universal de caracteres por linha pode exigir letras menores ou largura impossível em 320 CSS px. Entrelinha de título curto não é automaticamente adequada a uma parada longa. **Comparação futura:** registrar comprimento observado e retorno de linha; distinguir conforto presumido de desempenho medido. Não fixar ratio, `ch`, tracking ou entrelinha nesta etapa.

### T6 — Ritmo e densidade podem variar sem perder associação

**Perguntas:** P2/P4. **Fontes:** [GOV.UK Spacing](https://design-system.service.gov.uk/styles/spacing/), consulta em 18/12/2026, e [IR03–IR06](../../../research/internal-design-references.md), evidência histórica de código. **Evidência:** GOV.UK diferencia relações espaciais adaptáveis e estáticas; IR registra ritmo editorial e separação de ida/volta. Não há escala STAPI aprovada ou prova de eficácia das medidas históricas.

**Aplicação possível:** preservar diferença entre espaço dentro de um grupo e entre grupos, mantendo alinhamento e margem de leitura coerentes. S2/S3 podem reduzir separações de contexto sem reduzir indiscriminadamente corpo, foco ou alvos. **Onde falha/limite:** espaço demais afasta a ajuda; compactação demais mistura registros; grade matemática não resolve toda quebra. **Comparação futura:** anotar que relação mudou e por quê, quantas quebras surgiram e se a associação permanece. Não importar unidade de 5, 4 ou 8 px, nem proporção áurea.

### T7 — Numerais precisam responder à comparação, não dominar toda a tipografia

**Perguntas:** P1/P2/P4. **Fontes:** [Material 2, Understanding typography](https://m2.material.io/design/typography/understanding-typography.html), seção de figuras tabulares indexada, e [Inter, documentação primária](https://rsms.me/inter/), consulta em 18/12/2026. **Evidência:** numerais tabulares ajudam alinhamento em tabelas ou valores que mudam; Inter documenta esse recurso e zero cortado.

**Aplicação possível:** avaliar alinhamento de datas/horários e IDs em S2/S3; manter nomes em texto proporcional. **Onde falha/limite:** numerais tabulares podem ampliar ocupação e não melhoram todo trecho de prosa. Ausência da feature `tnum` não demonstra sozinha que os dígitos tenham larguras diferentes: podem ser tabulares por padrão. Não foi inspecionado o binário de Liberation Sans nem se conclui que seja incapaz de alinhar números. **Comparação futura:** verificar larguras e recurso efetivo nos arquivos escolhidos; observar `0/O`, `1/I/l`, `06:30`, `18/12/2026` e `1041–1043`, sem impor zero cortado como identidade obrigatória.

### T8 — Carregamento e fallback fazem parte da robustez

**Perguntas:** P4/P5. **Fonte:** [MDN, font-display](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@font-face/font-display), consulta em 18/12/2026. **Evidência:** estratégias de carregamento têm períodos distintos de bloqueio, troca e falha; a disponibilidade da fonte afeta sua apresentação. É documentação técnica, sem prescrever uma estratégia universal.

**Aplicação possível:** observar S1/S2 com fonte indisponível ou atrasada e manter texto legível; registrar mudanças de quebra, altura e posição após troca. **Onde falha/limite:** uma família variável não é necessariamente menor que poucos arquivos estáticos; duas famílias não dobram necessariamente a transferência. Peso, subset, cache e entrega precisam de medição própria. Nenhum tamanho de pacote ou CLS foi medido. **Comparação futura:** contabilizar arquivos, pesos, cobertura e bytes reais quando houver suporte autorizado, sem fixar hospedagem ou obrigar uma técnica de ajuste métrico agora.

## Papéis e relações a observar

| Papel | Relação proposta para investigar | Falha material a procurar |
| ----- | -------------------------------- | ------------------------- |
| Título e contexto | Orientar antes dos detalhes; diferenciação proporcional à tarefa. | Abertura ocupa o celular e rebaixa escolhas ou informação operacional. |
| Label, ajuda e valor | Ajuda próxima da escolha; função e direção explícitas; valor fácil de localizar. | Ajuda parece pertencer ao campo vizinho ou fica pequena demais para leitura. |
| Pessoa, parada e estado | Identificação estável, associação persistente e altura flexível. | Quebra de linha liga o estado à pessoa errada. |
| Ação e estado | Ação indica possibilidade; estado descreve condição real. | Resumo parece sucesso ou estado parece controle. |
| Metadados e comparação | Menor saliência sem apagar informação necessária; alinhamento quando útil. | Compactação exige memorizar cabeçalhos ou truncar nomes. |

Essas relações não atribuem um tamanho a cada papel nem definem componentes. Em português, acentos e palavras longas exigem verificar linhas reais; não se afirma superioridade linguística de uma candidata com base apenas em seu estilo.

## Lista curta de caminhos tipográficos

Critério de inclusão: diferença relevante para continuidade, leitura de interface ou desambiguação, com distribuição documentada. Não é ranking de acessibilidade nem seleção final. As fontes abaixo foram consultadas em 18/12/2026; a versão do arquivo a usar futuramente deverá ser congelada no ensaio. Não há necessidade de comparar todas simultaneamente.

| Caminho | Características e disponibilidade comprovadas | Aplicação possível e contraponto |
| ------- | --------------------------------------------- | -------------------------------- |
| Inter como família única | [Site primário](https://rsms.me/inter/) declara pesos 100–900, itálico, tamanhos ópticos, numerais tabulares e OFL 1.1; distribuição variável e download disponíveis. | Continuidade com títulos históricos e possibilidade de reunir corpo/dados; neutralidade e caráter reconhecível precisam de revisão autoral, sem presumir anonimato. |
| Source Sans 3 como família única | [Adobe](https://github.com/adobe-fonts/source-sans) documenta finalidade de UI, OFL 1.1 e formatos estáticos/variáveis, inclusive WOFF2; [metadados Google Fonts](https://raw.githubusercontent.com/google/fonts/main/ofl/sourcesans3/METADATA.pb) registram latim/latim estendido, normal/itálico e eixo 200–900, fonte de origem `272b22b02e097e8eff1372111f88b5ab6063499f`. | Contraponto de desenho para orientação e listas; acolhimento e eficiência são hipóteses, não vantagens demonstradas sobre Inter. Numerais e cobertura do pacote final ainda precisam de conferência específica. |
| Atkinson Hyperlegible Next como família única | [Braille Institute](https://www.brailleinstitute.org/freefont/) documenta diferenciação de caracteres, sete pesos, itálicos e versão variável introduzida em 2025; [metadados](https://raw.githubusercontent.com/google/fonts/main/ofl/atkinsonhyperlegiblenext/METADATA.pb) registram latim/latim estendido, eixo 200–800 e origem `7925f50f649b3813257faf2f4c0b381011f434f1`; [licença do pacote Google Fonts](https://raw.githubusercontent.com/google/fonts/main/ofl/atkinsonhyperlegiblenext/OFL.txt) é OFL 1.1. | Investigar desambiguação em S2 e sua compatibilidade expressiva com S1. A intenção de projeto para baixa visão não comprova superioridade para toda pessoa, tarefa ou tamanho. Conferir licença do pacote efetivamente obtido; a página do instituto também oferece distribuição com termos próprios. |

OFL permite uso sem cobrança de licença por utilização nos termos aplicáveis; obrigações de distribuição e nomes reservados precisam acompanhar o pacote escolhido. Isso não torna custo de uso zero: há entrega, cache, cobertura, fallback, manutenção e avaliação. Não se assume que os assets atuais do aplicativo correspondam à distribuição atual dessas famílias.

Latim/latim estendido e inventários documentados tornam as candidatas pertinentes ao português, mas não equivalem a verificar todos os glifos de um subset final em cada peso. Antes de comparar visualmente, conferir cobertura e usar este corpus textual, sem produzir um espécime nesta etapa: “Ônibus · João · Conceição · Luís · São João · Embarque · Desembarque · Solicitação · Praça · Á À Â Ã É Ê Í Ó Ô Õ Ú Ü Ç · 0O 1Il · 06:30 · 18/12/2026 · 1041–1043”. Incluir as strings completas normais e de pressão de S1/S2 e uma sequência numérica para S3.

Uma pilha do sistema pode servir como controle de disponibilidade sem download de fonte; o desenho e os pesos variam conforme plataforma. Não é candidata automaticamente sem personalidade nem solução uniforme. Pareamento permanece hipótese secundária: só abrir se uma família única não sustentar a expressão pretendida, explicando ganho e custo real. Não foi selecionada uma segunda família expressiva apenas para ampliar a lista.

## Recomendações provisórias e limites

Priorizar composição e papéis antes de trocar famílias. Comparar diferenciação de tamanhos mais editorial versus diferenciação mais contida com peso/alinhamento, mantendo os mesmos conteúdos e acesso. A lista curta fornece escolhas para uma passagem controlada de tipografia, sem exigir combinação de todas com cada superfície e densidade. O [protocolo](comparison-protocol.md) especifica condições futuras; nenhum ensaio foi executado.

Permanecem em aberto tamanho, pesos utilizados, entrelinha, tracking, largura e ritmo finais; cobertura/binários e custo real da entrega; percepção autoral e compreensão dos públicos. A literatura perceptiva justifica investigar relações, sem produzir regras universais. Os requisitos web de ampliação, reflow, contraste, foco e toque devem ser lidos em [semântica e acessibilidade](semantics-and-accessibility.md), com seus níveis e exceções; não são substituídos por medidas Apple ou Material.
