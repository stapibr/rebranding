# Revisão independente da Etapa B

## Parecer e independência

Revisão documental em 18/12/2026, por agente que não participou da preparação das evidências, da pesquisa especializada nem da síntese. Parecer favorável à entrega como base de pesquisa, com uma correção delimitada no protocolo de avaliação futura. Não há achado crítico nem necessidade de reabrir os fundamentos v1.0. Este parecer não autoriza a Etapa C nem aprova alternativas, fontes ou tokens.

Identificação do modelo informada pela coordenação: GPT-6.1-Sol, família OpenAI. A independência é de autoria, não de família de modelos; não foi verificado o identificador do provedor por introspecção técnica. Segundo a coordenação e o registro tipográfico, Gemini 4 Hydrogen iniciou o rascunho de tipografia, mas a execução foi interrompida pela cota do Antigravity; o coordenador verificou e reescreveu o relatório. Outra família estava indisponível. Isso não constitui revisão cruzada completa entre famílias nem execução da Etapa D.

## Material e método

Foram lidos integralmente os três documentos v1.0, o [recorte da primeira rodada](../../../planning/first-round-scope.md) e os sete documentos existentes desta entrega: índice, evidências e amostras, tipografia e espaço, semântica e acessibilidade, documentação e adoção, síntese e protocolo. A leitura confrontou as respostas P1–P5 com as tarefas, os conteúdos sintéticos, os limites de inferência e as condições propostas para comparação.

Antes da escrita, a branch era `main`; `git status --short` mostrava somente `?? exploration/`, sem diferenças rastreadas no stage ou fora dele. A única escrita deste revisor é este relatório. Não houve execução do aplicativo, desenho, protótipo, instalação, commit ou push.

A verificação externa foi limitada à dúvida material do achado R1: o [Understanding de 4.1.2, Name, Role, Value, nível A](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html), consultado em 18/12/2026, esclarece a necessidade de nome, papel e estados/valores dos controles determináveis programaticamente e de suas alterações disponíveis às tecnologias assistivas. É documento explicativo; a autoridade normativa permanece a WCAG 2.2 citada na pesquisa. Não foi reiniciada a pesquisa geral.

## Achado que exige ajuste

### R1 — Média: falta tornar explícita a verificação de papel e estado dos seletores operáveis

**Local:** [semântica e acessibilidade](semantics-and-accessibility.md), matriz N2/N3/N10/N12; [protocolo](comparison-protocol.md), preparação, ensaio de toque/teclado/foco e critérios de semântica; S1 da [base comum](evidence-and-samples.md).

**Evidência:** S1 prevê quatro escolhas com valores, e o protocolo admite suporte operável para avaliar semântica. A matriz verifica relações, labels, teclado, foco e correspondência entre label visível e nome acessível, mas não inclui uma verificação explícita do papel do seletor, do valor/estado selecionado e da atualização dessa informação. N12 cobre o texto no nome; isso não cobre sozinho os demais aspectos de 4.1.2. N5 trata a percepção visual da seleção, e a discussão de 4.1.3 trata outro caso, o de mensagens de status.

**Consequência:** uma futura amostra pode passar pelas verificações listadas com nome e foco corretos, mas expor de forma insuficiente qual controle é ou qual parada está selecionada. Isso deixa uma decisão relevante de P4 implícita justamente quando o suporte operável é recomendado para avaliar semântica. Não se está exigindo uma auditoria completa nem afirmando que exista falha no aplicativo ou em amostra ainda não produzida.

**Correção mínima:** acrescentar à matriz uma verificação de 4.1.2, nível A, restrita aos controles efetivamente representados, e referenciá-la no protocolo: conferir nome, papel e valor/estado atual antes e depois da seleção, com método e limite de suporte registrados. Controles HTML nativos usados conforme especificação podem fornecer essa semântica; não é necessário criar componente, impor ARIA ou testar transações do aplicativo. Em suporte estático, registrar como não avaliável. A correção é documental e deve integrar a preparação antes de qualquer avaliação operável futura.

## Pontos examinados sem problema material identificado

- **P1/P2:** os papéis não são confundidos com tamanhos fixos; proximidade, alinhamento, quebras e largura são tratados conjuntamente. O protocolo mantém conteúdo e condições comuns e controla a passagem entre composição, família e superfície. A ordem proposta pode sofrer interação com a fonte, mas o próprio texto exige registrar essa limitação.
- **P3 e domínio:** resumo não recebe sucesso, identificação não registra embarque e Pendente não vira erro ou diagnóstico. S1 preserva ida/volta e embarque/desembarque; S2 associa pessoa, paradas e presença; S3 mantém uma fila pendente sem inventar causas. As fontes técnicas estão localizadas em uma revisão específica, sem substituir os SHAs históricos ou alegar que seja a versão mais recente.
- **P4 e normas:** contraste textual e não textual, ampliação, reflow, espaçamento, alvos e foco têm níveis, métodos e exceções relevantes explícitos. O relatório distingue mínimos AA, patamares AAA, recomendações e pressões exploratórias; não exige 400% adicionais sobre 320 px nem converte medidas Apple em requisitos web. R1 é uma lacuna localizada, não invalidação dessa matriz.
- **P5 e manutenção:** finalidade, aplicação, gatilho de exceção, fonte e limite são recuperáveis; regra canônica e variantes não viram arquitetura imposta. A síntese reconhece custo de fontes, carregamento, dependências e atualização do domínio. A facilidade de adoção continua hipótese, sem ser confundida com a existência de documentação.
- **Prioridades e escopo:** passageiro e motorista no celular conduzem a comparação, com veículo parado em S2. Administração é contraponto, inclusive no móvel; não ganha frente própria. Nenhum relatório executa a Etapa C, escolhe stack ou altera o aplicativo. Nome, logotipo, identidade unificada e avisos de demonstração permanecem preservados.
- **Fontes e inferências:** as referências especializadas declaram o que foi consultado integralmente, por transcrição, resumo ou conteúdo indexado. Apple, Material e literatura perceptiva fornecem raciocínio transferível, sem provar adequação local. A lista tipográfica não é ranking de acessibilidade; cobertura de pacote, bytes e percepção seguem pendentes. Não identifiquei citação literal extensa nem preferência estética apresentada como resultado de teste na síntese.

## Limites e encerramento

Esta revisão avalia coerência e aplicabilidade documental. Não reproduziu as consultas ao código, não revalidou todos os links ou metadados externos, não inspecionou binários de fontes e não comprovou fidelidade de cada afirmação histórica às fontes originais. A procedência informada é suficientemente delimitada para a presente leitura, mas não equivale a uma auditoria independente dessas fontes.

Também não demonstra compreensão por passageiros ou motoristas, conforto de toque, rapidez, reconhecimento de marca, acessibilidade de artefatos ou facilidade real de adoção. Essas lacunas estão declaradas na entrega e não bloqueiam a conclusão de uma pesquisa documental. O ajuste R1 cabe em uma rodada ordinária de correção pelo coordenador, sem solicitação de nova rodada de pesquisa ou revisão independente. A resposta abaixo deve registrar sua decisão e o que mudou; não presumir aceite do achado antes desse registro.

## Resposta do coordenador

**R1 aceito e corrigido em uma rodada ordinária, em 18/12/2026.** O coordenador consultou a fonte específica e acrescentou N13 à matriz de semântica/acessibilidade: nome, papel, valor/estado, possibilidade de definição programática e disponibilidade de alterações, com método antes/depois da seleção. O protocolo passou a referenciar essa verificação nos controles efetivamente representados, sem prescrever ARIA ou componente customizado.

A correção mantém a distinção entre suporte estático e operável e não executa o ensaio. O relatório original do revisor foi preservado acima; a alteração foi conferida documentalmente pelo coordenador, sem alegar novo aceite do revisor ou iniciar segunda rodada. Não restou objeção material sem resposta. A indisponibilidade da família Google e os limites de validação empírica permanecem registrados, sem impedir o encerramento documental.

## Nota posterior do coordenador

Após nova tentativa expressamente solicitada por Lucas, a revisão complementar por Gemini foi concluída. O parecer acima e seus limites históricos permanecem preservados; o resultado e as respostas constam em [revisão complementar Gemini](gemini-review.md). A indisponibilidade registrada acima descreve a primeira tentativa, não o estado final da revisão entre famílias.
