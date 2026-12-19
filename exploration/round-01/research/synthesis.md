# Síntese crítica — hierarquia visual do STAPI

## Estado e investigação

Etapa B de pesquisa dirigida, em 18/12/2026, a partir do recorte A aprovado por Lucas. Recomendações provisórias para futura avaliação; nenhuma alternativa visual foi produzida ou comparada. Os fundamentos v1.0 permanecem: estrutura minimalista, identidade expressiva, experiência humana e comunicação clara, com nome, logotipo e identidade nacional preservados.

A investigação reuniu evidência interna selecionada, verificação pontual de domínio, pesquisa externa de tipografia/espaço, semântica/acessibilidade e documentação/adoção. A [base comum](evidence-and-samples.md) foi preparada antes da pesquisa externa e contém três fragmentos sintéticos com condições normais e de pressão. Passageiros e motoristas no celular são o núcleo; administração é somente contraponto de densidade. Não houve levantamento geral repetido, auditoria do aplicativo, renderização ou novos testes com usuários.

## Evidências que mais importam

A referência interna mais promissora é relacional: abertura clara, leitura com largura controlada, agrupamento de ida/volta e resumo das quatro paradas. A preferência de Lucas e o código histórico sustentam investigá-la, sem provar compreensão nem tornar suas medidas obrigatórias. Os testes históricos justificam atenção à descoberta e à associação de instruções, mas não permitem atribuir problemas à versão atual. Ver E1–E4 da base comum.

A distinção semântica é anterior ao refinamento: conferir escolhas não conclui inscrição; reconhecer uma pessoa não registra embarque; Pendente não é erro nem diagnóstico. A verificação pontual na revisão oficial acessível permite construir os fragmentos sem inventar estados. Isso impede premiar visualmente uma composição que comunica uma conclusão inexistente.

A acessibilidade fornece condições verificáveis, não uma escala visual pronta. A [WCAG 2.2, Recommendation de 12/12/2024](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) é a referência normativa consultada; WCAG 3.0 continua Working Draft na consulta. Os níveis, exceções e métodos estão em [semântica e acessibilidade](semantics-and-accessibility.md). Não há declaração de conformidade ou obrigação jurídica determinada nesta pesquisa.

Os guias anteriores mostram que ter exemplos e busca não elimina adaptação, inconsistências ou manutenção. A proposta de [documentação e adoção](documentation-and-adoption.md) aproveita finalidade, aplicação, exceção e procedência; sua eficácia ainda é hipótese. Os critérios de contribuição do [GOV.UK](https://design-system.service.gov.uk/community/contribution-criteria/) ajudam a distinguir consistência, versatilidade e contexto testado, sem importar seu processo completo.

A [sessão Apple WWDC24 sobre Dynamic Type](https://developer.apple.com/videos/play/wwdc2024/10074/), anterior ao Liquid Glass, oferece um princípio transferível: preservar papéis durante ampliação e permitir que o layout mude para acomodar o texto. A transcrição foi consultada; as APIs nativas não são solução prescrita para o STAPI web. Também não se deve transformar faixas de comprimento de linha do Material para textos em inglês em mínimos obrigatórios para português em tela estreita.

## Respostas provisórias a P1–P5

### P1 — Hierarquia

Distinguir papéis por sinais combinados: posição, proximidade, alinhamento, peso, proporção, redação e semântica, com cor como apoio. O título orienta o conjunto, o dado responde à tarefa, a ajuda explica uma escolha, a ação indica algo possível e o estado descreve uma condição real. Tamanho sozinho não sustenta essas diferenças, e cada papel não precisa de um tamanho exclusivo. A fundamentação e os critérios tipográficos estão em [tipografia e espaço](typography-and-space.md).

Em S1, direção → função da parada → valor deve continuar legível após empilhamento. Em S2, nome e estado não podem se desprender das paradas. Em S3, situação não deve parecer botão de consulta. A prioridade pode mudar por tarefa: um estado operacional relevante pode superar contexto, mas não deve receber urgência automática por ser Pendente. Limite: revisão especializada descreve relações; compreensão e velocidade do público ainda não foram medidas.

### P2 — Espaço e densidade

Reutilizar relações de proximidade, separação e alinhamento; variar o quanto de contexto e espaço cada tarefa requer. Dados relacionados devem parecer mais próximos entre si que de outro registro ou direção. A quebra de nome não pode romper essa relação. Largura de leitura e entrelinha são avaliadas com conteúdo e família reais, sem transformar razão áurea ou número de caracteres em regra universal para celular.

Começar com texto, espaço e divisores onde houver sequência homogênea. Investigar superfície quando delimita conjunto independente, ação própria ou aviso relevante; não transformar toda linha em card. S1 admite abertura orientativa e resumo; S2 pede varredura por pessoa; S3 pode favorecer comparação por campos em largura suficiente. A transferência é dos papéis e associações, não da mesma grade. Limite: mais respiro pode melhorar agrupamento e também aumentar rolagem; a quantidade adequada ainda precisa de comparação.

### P3 — Identidade e semântica

A personalidade pode aparecer na cadência dos títulos, contraste de pesos, proporção, composição, linguagem respeitosa e precisão operacional, com continuidade da marca existente. A abertura do passageiro admite mais expressão; a lista do motorista expressa cuidado por clareza e estabilidade. Não é necessário repetir ornamento ou superfícies verdes para demonstrar autoria.

Marca, ação e estado devem ser descritos como papéis distintos, mesmo que compartilhem valores de cor. O resumo não recebe significado de êxito; A bordo só descreve presença correspondente; Pendente continua nomeado. O [GOV.UK Tag](https://design-system.service.gov.uk/components/tag/) oferece um contraponto útil sobre diferenciar estado de interação, sem exigir sua aparência. Limite: reconhecer algo como STAPI e julgar acolhimento exige revisão autoral futura de Lucas; pesquisa documental não certifica personalidade percebida.

### P4 — Robustez

Projetar para conteúdo variável desde a comparação, com nomes e paradas completos, telas estreitas, ampliação, reflow e sobrescritas de espaçamento. A hierarquia deve sobreviver ao aumento de altura dos registros, sem depender de uma única linha, altura fixa ou truncamento de informação necessária. Fallback de fonte precisa manter conteúdo e papéis compreensíveis em conexão limitada; não implica operação offline.

Alvos e foco devem continuar operáveis quando a densidade aumenta. O mínimo AA de alvo não é uma meta universal de conforto, e as exceções normativas não justificam compactar indiscriminadamente. Avaliar separadamente texto ampliado, zoom/reflow e pressão combinada. A [matriz de métodos](semantics-and-accessibility.md) e o [protocolo](comparison-protocol.md) delimitam o que exige suporte operável. Limite: nenhuma dessas condições foi executada nesta etapa.

### P5 — Adoção

Documentar a relação, sua finalidade, condições de aplicação, exceção, evidência, exemplo e limitação. Papéis e vocabulário estáveis devem permitir consultar “ajuda junto à escolha” ou “estado da presença” sem ler um catálogo inteiro. Uma regra comum aponta às variantes; variantes explicam o gatilho e o que permanece comum. Não multiplicar decisões por tela nem copiar medidas em várias fontes.

O custo de uma proposta inclui arquivos/fontes, dependências de carregamento, quantidade de papéis e variantes e esforço para manter exemplos coerentes com domínio. S1–S3 devem caber em poucas explicações reaproveitáveis; se cada fragmento exigir um sistema de exceções, a alternativa precisa ser simplificada. Limite: não há ensaio de adoção nem arquitetura técnica definida; documentação sozinha não resolve conveniência de reutilização.

## Caminhos que merecem comparação posterior

Investigar contraste entre uma composição com diferenciação tipográfica mais editorial e outra com diferenciação de tamanhos mais contida e maior uso de peso/alinhamento. Ambas preservam corpo legível, papéis explícitos e associações; a diferença não é “expressiva versus acessível”. Não são layouts desenhados nem alternativas finais, e não devem virar uma combinação completa de todas as variáveis.

A primeira pode conferir maior personalidade e orientação a S1, mas consumir espaço em S2. A segunda pode favorecer continuidade e varredura, mas deixar a abertura anônima ou diluir prioridades se for homogênea demais. Cada caminho deve passar pelos dois contextos centrais antes de usar S3 como teste de transferência.

Comparar família tipográfica em uma passagem controlada, após estabelecer uma relação de composição promissora; observar se diferenças de largura, altura aparente, numerais e pesos alteram o resultado. A lista curta reúne Inter, Source Sans 3 e Atkinson Hyperlegible Next: continuidade, alternativa para UI e desambiguação são os motivos de investigação, respectivamente; não há superioridade demonstrada. As restrições de licença, cobertura, pesos, entrega e verificação do pacote estão no relatório tipográfico. Uma família única é hipótese de menor custo, não obrigação; combinar famílias só merece avanço se o ganho expressivo for identificável e resistir à leitura móvel e ao fallback.

Para agrupamento, confrontar divisor versus superfície somente onde a fronteira seja ambígua. Não abrir pesquisa de paleta completa, ícones, movimento, ilustrações, raios ou anatomia detalhada. Preservar as condições equivalentes do protocolo e evitar transformar preferências Apple/Material em um estilo copiado.

## Conflitos e trade-offs examinados

| Tensão | Resposta provisória | O que ainda observar |
| ------ | ------------------- | -------------------- |
| Expressão editorial e espaço móvel | Conter o impacto da abertura conforme a tarefa, mantendo relações comuns. | Título longo compete com escolhas e dados operacionais? |
| Densidade e leitura/toque | Compactar composição e repetição antes de reduzir texto e alvos. | Quebra preserva associação? Ação continua separada e alcançável? |
| Consistência e necessidades diferentes | Compartilhar papéis e significado; justificar variação de alinhamento e ritmo. | A exceção de S3 ajuda comparação ou só reproduz tabela desktop? |
| Menos superfícies e fronteiras claras | Divisor é ponto de partida, superfície responde a uma função. | Remover contêiner produz ambiguidade entre pessoas/direções? |
| Fonte própria e conectividade | Considerar licença, disponibilidade, pesos e fallback junto da expressão. | Custo real do arquivo e deslocamento após carga ainda não medidos. |
| Regra curta e precisão normativa | Manter regra concisa com link ao requisito e suas exceções. | A simplificação apagou um limite relevante ou criou falsas obrigações? |

Não surgiu conflito que exija alterar fundamentos v1.0. Há diferenças de ênfase entre orientação editorial e operação densa; resolvê-las com uma única altura, tamanho ou grade seria uma conclusão sem evidência. A revisão independente foi favorável e apontou uma lacuna média: explicitar nome, papel e valor/estado dos controles, incluindo sua atualização. O coordenador aceitou R1 e acrescentou N13 e sua referência no protocolo em uma única rodada ordinária; não restou objeção material sem resposta. O parecer e os limites constam em [revisão independente](independent-review.md). A nova tentativa autorizada por Lucas permitiu a [revisão complementar Gemini](gemini-review.md), favorável com quatro ressalvas. As respostas registram controles experimentais propostos, conteúdo de seleção de S1, critérios para acesso integral e rolagem móvel e limites do suporte estático; não houve segunda rodada ordinária de pesquisa ou execução visual.

## Hipóteses abertas e limitações

Permanecem abertas a família final, as proporções/tamanhos, o ritmo por densidade, o quanto de expressão autoral é reconhecido, quando a superfície supera o divisor e se as regras propostas reduzem decisões locais. A pesquisa oferece critérios para essas escolhas, não resultados visuais ou de usabilidade. O “texto com link” de S1 permanece adiado por ausência de destino de ajuda verificado; diferenciação entre link editorial e ação não está coberta pelo corpus e não poderá ser dada como avaliada. Não houve medição de arquivos tipográficos finais, teste em aparelhos reais, leitores de tela, observação de motoristas ou estudo de adoção.

Os testes históricos são insuficientes para extrapolar públicos ou versões. Apple e Material têm pressupostos próprios de plataforma e conteúdo; sua autoridade não prova adequação ao STAPI. Normas de acessibilidade identificam requisitos aplicáveis, mas não esgotam legibilidade, conforto ou experiência humana. Questões gerais de privacidade, prontidão operacional, migração e governança ficam fora da rodada.

## DECISÕES NECESSÁRIAS

1. **Antes da Etapa C, avaliar o protocolo e autorizar ou adiar a exploração.** Alternativas: manter a pesquisa como base documental; ou autorizar comparação delimitada com S1/S2 e S3 secundária. Recomendação: avaliar esta entrega e, se satisfatória, autorizar a comparação das relações descritas e avaliar os controles propostos no protocolo (Inter na primeira passagem, tratamento cromático comum e 1024 CSS px como contraponto de S3), sem fonte/tokens definitivos.
2. **Ao autorizar a Etapa C, acordar suporte e alcance de avaliação.** Alternativas: triagem com imagens estáticas, que exige aceitar uma Etapa C reduzida e manter a maior parte de P4 pendente; ou suporte responsivo e operável isolado, com dados sintéticos, para verificar também foco, teclado e semântica. Recomendação: o segundo quando viável, sem conectar o aplicativo ou escolher a stack do futuro design system. A ferramenta concreta permanece a combinar.

Não é necessário escolher agora fonte, escala, paleta ou arquitetura. Nenhuma decisão adicional bloqueia o encerramento documental da Etapa B. A Etapa C não começa por consequência desta recomendação.
