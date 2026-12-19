# Protocolo proposto de comparação — Etapa C

## Estado e finalidade

Preparação documental da Etapa B, em 18/12/2026. Nenhuma comparação visual foi executada. Este protocolo está pronto para avaliação de Lucas e depende de nova autorização para a Etapa C. Avaliar relações tipográficas e espaciais para passageiros e motoristas no celular; administração funciona apenas como contraponto de transferência.

A fonte única de conteúdo é [evidências e amostras, S1–S3](evidence-and-samples.md). As alternativas futuras devem usar os mesmos dados, ordem de registros, estados e condições. Mudanças textuais que melhorem uma alternativa devem ser aplicadas às demais antes da comparação. Não omitir conteúdo difícil nem abreviar nomes para favorecer uma composição.

## Perguntas e variáveis

Começar pelo contraste que responde à síntese: composição mais editorial versus mais contida na diferenciação de tamanhos, preservando papéis e acesso. A lista tipográfica orienta candidatos; não exige testar todas as combinações de fonte, composição e superfície. Primeiro isolar relações de tamanho/peso/espaço com família controlada; depois observar se uma família candidata altera legibilidade, quebra e expressão. Anotar qualquer interação que invalide essa separação.

Manter conteúdo, geometria acessória e papéis cromáticos controlados no ensaio tipográfico. Para investigar divisor versus superfície, manter a tipografia e comparar apenas a separação do grupo pertinente. Não gerar uma matriz combinatória completa. Não transformar um tamanho, proporção matemática ou aparência de referência externa em premissa de vitória.

### Controles propostos para o ensaio

Para tornar a futura execução reproduzível, propõe-se Inter como família de controle da primeira passagem, em todas as alternativas e contextos; é controle experimental pela continuidade histórica, sem escolha da fonte final. A segunda passagem poderá substituir a família para investigar seus efeitos. Congelar versão, arquivos, pesos disponíveis e fallback no registro comum antes de produzir a primeira amostra; se não estiverem disponíveis, resolver o controle antes de comparar, sem substituição diferente em cada alternativa.

O tratamento cromático de controle será base neutra para conteúdo, resumo e estados estáticos, com um mesmo acento para ação principal; a marca preserva sua aplicação oficial quando incluída. Antes da produção, registrar os pares exatos de texto/fundo, borda, seleção, ação e foco e conferir contraste. Sem esse registro comum, a comparação não começa. Esses controles não constituem paleta definitiva e não proíbem cor semântica posterior: A bordo e Desembarcado são estados reais, que precisam de distinção textual, sem serem confundidos com a ação de registrar embarque.

Para S3, propõe-se 1024 CSS px como contraponto de largura maior, além dos mesmos 320 e 390 CSS px móveis. É condição de observação, não breakpoint do produto. A altura do viewport também será registrada e igual entre alternativas. Esses controles integram a proposta submetida à avaliação de Lucas; alterá-los posteriormente exige registro comum e condições equivalentes.

## Preparação antes de produzir amostras

Lucas deverá autorizar a Etapa C e acordar o suporte e o alcance: representação estática permite avaliar composição; suporte responsivo permite observar reflow; HTML operável com dados sintéticos permite avaliar teclado, foco e semântica, sem conectar o aplicativo. Recomenda-se, quando autorizado, suporte responsivo isolado com semântica e controles suficientes para observar robustez. Imagens estáticas servem somente à triagem visual ou a uma Etapa C explicitamente reduzida: não executam o protocolo completo de P4, incluindo ampliação real, reflow, sobrescritas, carregamento e operação assistiva. Essa redução deve ser acordada com Lucas, e os itens não avaliáveis permanecem pendentes. Isso não escolhe framework nem arquitetura do futuro sistema.

Antes da execução, registrar ferramenta/renderizador, navegador e versão quando houver, sistema, viewport e altura, escala de texto, zoom, fontes e revisões dos arquivos, fallback, papéis de cor e cobertura possível. Definir como capturar resultados equivalentes e inspecionar dimensões em CSS px. Recursos estáticos não demonstram teclado, anúncio dinâmico ou árvore acessível: marcar essas verificações como não avaliadas, nunca como aprovadas.

Não será necessário iniciar o aplicativo para fragmentos isolados. Qualquer uso do aplicativo ou participação de usuários exige preparação e autorização próprias. Não usar dados reais. A assinatura oficial, se incluída futuramente, deve vir do asset verificado e manter proporções; nenhuma geometria de marca será reconstruída.

## Condições equivalentes

| Ensaio futuro | Condição | O que registrar |
| ------------- | -------- | --------------- |
| Normal móvel | 390 CSS px, conteúdo normal S1/S2; aplicar também S3 como contraponto. | Ordem de leitura pretendida e observada pelo revisor; agrupamento, próximo passo e associações. |
| Estreito | 320 CSS px, inicialmente texto padrão. | Quebras, ausência de perda/rolagem bidimensional indevida e permanência de rótulos. |
| Texto longo | Conteúdo de pressão de cada amostra em ambas as larguras. | Altura variável, nomes completos, estados ligados ao registro correto e ações sem corte. |
| Texto ampliado | Aumento de texto a 200%, documentando método e viewport. | Ausência de perda de conteúdo/função; não confundir com zoom de página que também muda viewport efetivo. |
| Reflow | Área equivalente a 320 CSS px de largura, por exemplo 1280 CSS px com zoom de página a 400%, em conteúdo de rolagem vertical. | Método e largura efetiva; S2/S3 devem permitir consulta sem rolagem horizontal a 320–390 CSS px, como objetivo desta rodada além da análise de exceções da WCAG 1.4.10; não exigir 400% adicional sobre 320 px como se fosse o critério. |
| Espaçamento de texto | Sobrescrever simultaneamente entrelinha 1,5 vezes, espaço após parágrafo 2 vezes, letras 0,12 vezes e palavras 0,16 vezes o tamanho da fonte, conforme 1.4.12. | Sem corte, sobreposição ou perda; não são valores iniciais obrigatórios do design. |
| Combinação de pressão | Nome/parada longos em largura estreita e texto ampliado, com configuração exata. | Falhas de associação e acesso que os testes isolados não revelaram; ensaio exploratório além de mínimos normativos. |
| Fonte ausente/atrasada | Mesmo conteúdo com fallback e carregamento controlado. | Conteúdo legível durante espera, mudança de quebra e reposicionamento; não inferir operação offline do produto. |
| Toque, teclado e foco | Se suporte permitir: percorrer todos os controles, foco/ativação e alvos. | Medidas, separação, ordem, visibilidade e ausência de ocultação; hover não substitui acesso móvel. |
| Transferência de densidade | S3 no móvel e a 1024 CSS px, sem expandir tarefa administrativa. | Se comparação melhora e se papéis/relações permanecem reconhecíveis. |

Os números são condições de teste propostas e referências normativas identificadas no [relatório de acessibilidade](semantics-and-accessibility.md), sem fixar tokens. As tabelas Markdown de S2/S3 apenas organizam o corpus; não prescrevem tabela visual ou rolagem lateral. Nesta rodada, a exceção normativa para conteúdo bidimensional não será usada para aceitar rolagem horizontal nesses dois fragmentos móveis. Não representar telas pequenas apenas por miniaturas de desktop. Orientação de tela pode variar quando pertinente ao suporte; nenhuma restrição de orientação deve ser presumida necessária.

## Critérios e evidências

### Hierarquia e legibilidade — P1/P2/P4

Para S1, o revisor deve localizar direção, função de cada parada, ajuda e resumo; a ação não pode parecer conclusão. Para S2, deve apontar pessoa, embarque, desembarque e estado sem trocar registros; registrar se uma quebra dificulta voltar ao alinhamento. Para S3, comparar tipo e situação sem depender de posição memorizada. Essas tarefas de revisão especializada não comprovam desempenho dos públicos nem justificam cronômetros de sucesso universal.

Anotar o papel de cada texto e quais sinais o distinguem: posição, peso, proporção, espaço, alinhamento e redação. Verificar se a ajuda é legível, se metadados necessários não foram apagados visualmente e se títulos longos ocupam espaço desproporcional. Observar diacríticos, sequências numéricas e formas ambíguas no corpus tipográfico. Evitar reduzir corpo para compensar fonte larga; registrar o trade-off e comparar em condição equivalente.

Em S1, eventual corte visual no valor de um seletor nativo fechado não recebe aprovação nem reprovação automática: verificar o navegador e o suporte real. Só admitir essa limitação no ensaio quando o valor selecionado completo estiver visível de forma persistente junto ao contexto da escolha (por exemplo, no resumo identificado por direção/função), todas as opções puderem ser consultadas integralmente para escolher e o nome/valor acessível permanecer correto. Não depender apenas de hover, tooltip ou abertura posterior para recuperar o valor atual. Se essas condições não forem demonstradas, registrar impedimento de acesso à informação e rever a apresentação. Isso não exige criar seletor customizado nem declara conformidade pela existência do resumo.

### Semântica, identidade e superfícies — P3/P4

Registrar pares reais de contraste de texto, controles, estados e foco, incluindo fundos e estados de interação. Confirmar sentido por texto e estrutura quando cor estiver ausente; escala de cinza é diagnóstico limitado, não teste suficiente de deficiência de visão de cores. Distinguir cor institucional, ação disponível, seleção e registro concluído. Estados reais obedecem D1–D4 da base comum.

Comparar divisor e superfície por função: fronteira entre registros, conjunto com ação própria ou aviso que precisa de destaque. Uma superfície extra precisa explicar qual associação ou prioridade tornou mais clara; não recebe vantagem por parecer mais elaborada. Não medir contraste de todo divisor decorativo como se fosse necessariamente limite de controle.

Lucas fará revisão autoral futura de continuidade, humanidade e expressão contextual, apontando decisões concretas de tipografia, proporção e composição. Reconhecimento visual não possui validação nesta etapa. Contraste e acesso são condições de revisão; preferência estética não compensa estado falso ou perda de conteúdo.

Para controles efetivamente representados, verificar também nome, papel e valor/estado atual antes e depois da seleção, conforme N13 / WCAG 2.2, SC 4.1.2, nível A, no [relatório de acessibilidade](semantics-and-accessibility.md). Registrar possibilidade de definir o valor e disponibilidade das alterações a tecnologias assistivas, dentro do suporte escolhido. Controles nativos podem fornecer essa semântica sem ARIA adicional; representação estática permanece não avaliável nesse aspecto.

### Adoção — P5

Para cada alternativa, produzir uma regra curta no formato de [documentação e adoção](documentation-and-adoption.md), com uma exceção justificável entre contextos. Um leitor independente deve conseguir explicar finalidade e gatilho da variante. Registrar decisões ainda implícitas, dependências e quantidade de fontes/configurações que exigem manutenção, sem presumir que menos arquivos sempre custam menos.

## Registro sem pontuação estética artificial

Usar uma ficha por alternativa e condição: pergunta → observação → evidência/captura ou medida → interpretação → limitação → consequência. Categorias úteis: impedimento verificável; trade-off; preferência autoral; hipótese não avaliada. Não somar notas nem produzir ranking automático.

Impedimento: conteúdo cortado, estado semanticamente falso, associação perdida ou requisito aplicável não atendido. Corrigir antes de preferir essa alternativa. Trade-off: mais respiro aumenta rolagem; maior diferenciação de títulos reduz espaço para dados; numerais tabulares ajudam comparação mas podem ocupar mais largura. Preferência autoral: caráter mais acolhedor percebido por Lucas, com justificativa. Hipótese: varredura mais rápida sem medição representativa.

Exceção entre contextos: registrar necessidade, relação que muda, relação preservada, evidência e custo. Exemplo: S3 usa alinhamento em colunas em largura suficiente, S2 prioriza associação por pessoa no celular; ambos mantêm rótulos e estado explícito. Se a justificativa for apenas “fica mais bonito nesta tela”, a exceção continua sem fundamento funcional, embora possa ser apresentada como preferência autoral para avaliação.

## Saída esperada e limites

A comparação deverá permitir recomendar relações e explicar desvantagens, sem selecionar automaticamente fonte, paleta, tokens ou biblioteca. Não declarar conformidade do aplicativo a partir dos fragmentos. Foco, leitura assistiva e anúncios dinâmicos exigem suporte operável; rapidez, compreensão e adoção exigem avaliações apropriadas e autorizadas. Se um suporte não responde à pergunta, registrar a lacuna e decidir o menor recurso adicional antes de continuar.

Ao fim da Etapa B, somente este protocolo e a síntese são submetidos à avaliação. Produção visual, ferramenta final e início da Etapa C continuam pendentes de decisão de Lucas.
