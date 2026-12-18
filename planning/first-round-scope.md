# STAPI — Recorte da primeira rodada de exploração visual

> **Estado:** proposta da Etapa A, para avaliação de Lucas — 17/12/2026. Este documento planeja a rodada; não aprova soluções visuais nem inicia a Etapa B.

## 1. Objetivo da primeira rodada

Investigar como uma mesma lógica de **hierarquia tipográfica, agrupamento e ritmo espacial** pode sustentar leitura, escolha e consulta operacional em diferentes densidades, preservando a identidade do STAPI. Cor e superfícies entram como apoio à hierarquia e à distinção entre ação e estado, sem abrir uma pesquisa completa de todas as fundações.

A direção principal são os documentos v1.0: [fundamentos da marca](../brand-foundations.md), [direção de design](../design-direction.md) e [briefing](../design-system-brief.md), especialmente sua seção 6. Não foi identificada contradição material entre eles que exija reabrir decisões de identidade. As lacunas relevantes são de prioridade e evidência, sobretudo [Q02, Q04, Q06 e Q09–Q13](../research/open-questions.md).

## 2. Diagnóstico sintético das necessidades

| Prioridade | Base disponível | Implicação para a rodada |
| ---------- | --------------- | ------------------------ |
| Hierarquia e relações espaciais compartilhadas | Títulos, espaçamentos e tratamentos locais convivem sem uma lógica autoral completa identificada; [VF, tipografia e espaço](../research/visual-foundations.md#tipografia-espaço-e-superfícies). | Investigar relações entre papéis antes de catalogar peças isoladas. |
| Transferir princípios das referências positivas | Abertura editorial, largura de leitura, agrupamento, ajuda e resumo de escolhas; [IR03–IR06](../research/internal-design-references.md). | Verificar o que funciona além das composições originais, sem copiar medidas ou impor proporções matemáticas. |
| Distinguir informação, ação e estado | Formulários, listas e feedback têm contratos dispersos; [componentes e padrões](../research/components-and-patterns.md). | Usar poucos componentes para testar fundações e diferenças justificadas por contexto. |
| Acomodar densidades e públicos | Passageiro, motorista e administração têm necessidades distintas; [síntese, seção 2](../research/synthesis.md#2-quais-contextos-a-interface-precisa-atender). | Comparar orientação e operação sem transformar consistência em uniformidade de layout. |
| Reduzir decisões locais e custo de adoção | Os guias oferecem receitas, mas há dependências, divergências e adesão limitada relatada; [direção, seção 10](../design-direction.md#10-aprendizados-do-stapi-design). | Exigir regras curtas, exemplos de aplicação e limites de variante, sem decidir arquitetura técnica. |

Os [testes históricos](../research/user-testing-evidence.md) apoiam investigar descoberta de ações, percepção de etapas e compreensão de seletores. Não demonstram persistência dos problemas na revisão atual nem cobrem adequadamente motoristas, administração ou acessibilidade. A inconsistência observada também não permite atribuir uma causa única à tecnologia, à IA ou à documentação.

## 3. Alternativas de recorte consideradas

### A. Hierarquia e ritmo entre contextos

- **Objetivo e perguntas:** descobrir quais relações tipográficas e espaciais permitem reconhecer prioridade, agrupamento e próximo passo em leitura, escolha e operação. O que permanece comum quando a densidade muda?
- **Fundações:** papéis tipográficos, legibilidade, largura, proximidade, alinhamento e ritmo; cor semântica e superfícies como apoio delimitado.
- **Contextos e componentes:** trecho orientativo, grupo de seleção e resumo do passageiro, lista do motorista e pequena fila administrativa; títulos, texto, campos, ações, linhas e estados.
- **Aprendizado:** uma lógica reutilizável de composição e seus limites, antes de expandir tokens ou inventário de componentes.
- **Dependências:** conteúdo e estados verificados, critérios de acessibilidade e condições equivalentes de comparação.
- **Riscos e limitações:** pode parecer pouco expressiva se a comparação ignorar reconhecimento de marca; não resolve toda a paleta, a interação ou o catálogo.
- **Esforço relativo:** médio e delimitável; exige coordenação entre tipografia e espaço, mas reaproveita as mesmas decisões nas amostras.

### B. Continuidade cromática e personalidade visual

- **Objetivo e perguntas:** investigar onde o reconhecimento do STAPI reside e como distinguir verde institucional, ação e êxito. Que relação entre tipografia, neutros e marca comunica acolhimento e profissionalismo?
- **Fundações:** cor, contraste, famílias tipográficas, geometria e superfícies.
- **Contextos e componentes:** assinatura existente em uma composição simples, chamada de ação, aviso e indicador de estado, aplicados em consulta do passageiro e operação.
- **Aprendizado:** limites do refinamento cromático e caminhos de expressão compatíveis com a marca preservada.
- **Dependências:** variantes oficiais e regras de aplicação, reconciliação localizada das cores atuais, avaliação de contraste e revisão autoral.
- **Riscos e limitações:** comparações podem privilegiar preferência estética; hierarquia e densidade continuariam sem resolução suficiente. Não basta apresentar paletas isoladas.
- **Esforço relativo:** médio a alto; cor e tipografia ampliam rapidamente as combinações e exigem contenção.

### C. Anatomia e estados de uma família de componentes

- **Objetivo e perguntas:** investigar uma família de entrada e revisão de dados. Como label, ajuda, seleção, erro e ação podem compartilhar uma anatomia e reduzir decisões de quem constrói a interface?
- **Fundações:** tipografia funcional, espaçamento interno, foco, estados semânticos e geometria de controles.
- **Contextos e componentes:** seleção de paradas pelo passageiro e entrada ou revisão administrativa; campo, seletor, resumo de erro e ações.
- **Aprendizado:** contratos de uso e variantes, com foco na conveniência de adoção por humanos e agentes.
- **Dependências:** regras dos campos e estados, requisitos de teclado e feedback, separação entre apresentação e domínio.
- **Riscos e limitações:** favorece formulários e administração; representa pouco a rotina do motorista e a leitura densa. Pode consolidar componentes antes de entender a composição que os organiza.
- **Esforço relativo:** baixo a médio se restrito à anatomia; alto se avançar para comportamento completo ou integração.

## 4. Recorte recomendado e justificativa

Recomenda-se **A — Hierarquia e ritmo entre contextos**, com o passageiro e o motorista como amostras centrais e uma fila administrativa curta como contraponto de densidade. Esse recorte preserva a prioridade histórica dos beneficiários e da operação, sem excluir a gestão.

A hipótese é que relações claras entre título, contexto, dado, ajuda, estado e ação ofereçam uma base mais transferível que a escolha inicial de uma paleta ou de componentes completos. Ela responde à dispersão observada e aproveita as qualidades das referências internas. Também permite variar densidade e intensidade expressiva mantendo uma linguagem comum, conforme a [direção, seções 3–5](../design-direction.md#3-direção-criativa).

Investigar prioritariamente papéis tipográficos, critérios de famílias candidatas, relações de peso/tamanho/entrelinha, largura de leitura, agrupamento, ritmo, alinhamento e adaptação ao conteúdo. Investigar cor, bordas e superfícies apenas onde ajudem a separar marca, ação, estado e grupos. Geometria serve como condição controlada; não se abrirá um estudo completo de raios. Nenhuma família, escala ou valor de token fica definido neste planejamento.

## 5. Perguntas de pesquisa

1. **P1 — Hierarquia:** que relações permitem localizar informação principal, contexto, ação e estado sem depender apenas de tamanho ou cor?
2. **P2 — Espaço e densidade:** que regras de proximidade, separação e largura preservam leitura e comparação quando conteúdo e densidade aumentam? Quando basta texto e divisor, e quando uma superfície ajuda?
3. **P3 — Identidade e semântica:** como a mesma lógica permanece reconhecível e humana no passageiro e na operação, distinguindo marca, ação e êxito sem ornamentação recorrente ou estados falsos?
4. **P4 — Robustez:** quais relações resistem a nomes longos, dados, texto ampliado, tela estreita e necessidades de foco e toque?
5. **P5 — Adoção:** quais regras comuns e exceções podem ser explicadas com poucas decisões, de modo que outra pessoa ou agente saiba escolher e justificar sua aplicação?

**Adiadas:** paleta e rampas completas; seleção final de fontes; biblioteca de ícones; escalas finais de geometria e elevação; movimento e ilustrações; voz para todo o produto; navegação global; uploads, modais e formulários completos; arquitetura documental e técnica, governança e migração. Adoção nesta rodada se limita à clareza das regras investigadas, sem pretender resolver Q10–Q13 integralmente. Recuperar a história do v0 e reconstruir todas as sessões antigas não são pré-requisitos.

## 6. Contextos e amostras representativas

As amostras abaixo são propostas para a comparação posterior da Etapa C. Na Etapa B, preparar apenas seus conteúdos, perguntas e condições; não produzir estudos visuais. São fragmentos isolados com dados sintéticos, sem reprodução ou substituição de telas.

| Amostra | Tarefa e densidade | Peças usadas como exemplos | O que observar |
| ------- | ------------------ | -------------------------- | -------------- |
| Passageiro: orientação e escolha | Entender instrução curta, distinguir ida/volta e conferir um resumo; densidade baixa a média. | Abertura título/subtítulo, texto com link, grupo de seletores com ajuda, resumo e ação. | Hierarquia editorial, relação label/ajuda/dado, contexto das escolhas e próximo passo. |
| Motorista: consulta operacional | Localizar passageiro e parada numa viagem; densidade média, leitura rápida. | Cabeçalho de contexto, linhas de lista, dados e identificação textual de estado. | Escaneabilidade, alinhamento, prioridade operacional e distinção entre identificação e embarque registrado. |
| Administração: comparação | Localizar solicitação e situação numa fila curta; densidade maior. | Cabeçalho de grupo, linhas ou tabela, metadados, estado e ação de consulta. | Comparação entre registros, limites da compactação e reutilização dos mesmos papéis visuais. |

O trecho orientativo aproveita princípios editoriais das páginas apreciadas, com conteúdo sintético não jurídico. A amostra administrativa é um teste de transferência, sem aprofundar análise documental ou regras de decisão. Não se presume uso exclusivo de desktop pela administração nem uso do motorista durante a condução.

Para cada amostra, preparar conteúdo normal e uma condição de pressão pertinente: nome/instrução longa ou estado que exija atenção. Reutilizar uma anotação de estado/feedback entre contextos, sem abrir outra família de estudos. Confirmar os estados no domínio antes de usá-los; ausência de conteúdo, falha, solicitação e conclusão não são equivalentes.

## 7. Critérios de comparação

| Critério | Evidência a reunir na rodada, após autorização |
| -------- | ---------------------------------------------- |
| Hierarquia e respeito ao tempo | Anotação da ordem pretendida de leitura, ação e estado; comparação do mesmo conteúdo nas mesmas condições. Revisão especializada não comprova rapidez real de uso. |
| Coerência entre densidades | Mapa dos papéis e relações comuns nas três amostras, com justificativa para cada exceção. |
| Identidade e expressão contextual | Revisão autoral de Lucas sobre continuidade, acolhimento e sobriedade; apontar quais decisões sustentam a percepção. |
| Clareza semântica | Correspondência entre estados apresentados, dados conhecidos e ação possível, conferida em fonte de domínio pertinente. |
| Legibilidade e acessibilidade | Critérios normativos atuais documentados na Etapa B; nas amostras futuras, registrar contraste, ampliação/reflow, foco e alvos. Teclado e leitura assistiva dependem do suporte escolhido; limites devem ser explícitos. |
| Viabilidade e adoção | Regra curta com finalidade, aplicação, exceção e exemplo; leitura crítica por alguém alheio à autoria para identificar decisões ainda deixadas ao acaso. Ensaio de uso, quando viável, fica para validação posterior. |

Não somar notas numa classificação automática. Registrar conflitos e impedimentos: uma alternativa que comunica conclusão inexistente ou prejudica acesso precisa de revisão, mesmo que seja visualmente preferida. Separar fonte normativa, observação, interpretação, preferência e hipótese. Não declarar conformidade ou compreensão dos públicos sem avaliação correspondente.

## 8. Dependências

- **Aprovação do recorte:** Lucas avalia foco, peso dos contextos e limites antes de qualquer pesquisa da Etapa B.
- **Base comum:** documentos v1.0 e relatórios existentes; cada investigação recebe apenas as seções pertinentes e as perguntas P1–P5 que atende.
- **Procedência:** conforme o [briefing, seção 2](../design-system-brief.md#2-contexto-e-fontes-de-trabalho), SHAs e caminhos históricos podem ter mudado. Se uma decisão depender do código atual, reconciliar somente a fonte necessária, registrando remoto, branch, commit e alterações locais, em consulta sem modificar o aplicativo. Não assumir integração de propostas do fork.
- **Domínio e marca:** confirmar conteúdo/estado das amostras nas fontes específicas; consultar variantes SVG oficiais apenas quando necessário à aplicação da marca. Não reconstruir o logotipo.
- **Comparação posterior:** acordar conteúdo, estados, larguras de observação e recursos autorizados antes da Etapa C. Escolher suporte pelo que precisa ser observado; nenhuma stack está fixada. Renderizar o aplicativo ou envolver usuários reais exige preparação e autorização próprias.

## 9. Plano sugerido para a Etapa B

Somente executar após a avaliação deste documento. As responsabilidades abaixo podem ser atribuídas a sessões ou agentes, sem quantidade fixa nem escolha antecipada de modelos.

| Ordem e responsabilidade | Pergunta e fontes a consultar | Saída e critério de encerramento |
| ------------------------ | ----------------------------- | -------------------------------- |
| 1. Coordenação e preparação de evidências | P1–P5: quais conteúdos e distinções as amostras precisam preservar? Usar síntese, IR, CP e testes históricos; consultar produto/código de forma localizada se necessário. | Matriz pergunta → conteúdo/estado → fonte → limite; encerrar quando cada amostra tiver conteúdo sintético e condição de pressão definidos, sem depender de funcionalidade inventada. |
| 2a. Tipografia e organização perceptiva | P1–P2/P4: quais princípios e critérios tipográficos respondem às tarefas? Consultar VF/IR, documentação oficial de tipografia/layout da Apple anterior ao Liquid Glass e Material Design, literatura pertinente de legibilidade/agrupamento e fontes primárias das famílias candidatas. | Síntese de princípios, critérios e lista curta justificada de candidatos, com português, numerais, licença e desempenho. Encerrar quando houver caminhos com diferenças relevantes e condições para compará-los, sem escolher fonte ou escala final. |
| 2b. Semântica visual e acessibilidade | P3–P4: como distinguir ação, estado e agrupamento com expressão contida? Consultar direção, VF/CP e, externamente, versões atuais das WCAG e orientações WAI pertinentes; usar fontes oficiais de sistemas públicos apenas se responderem a uma lacuna. | Requisitos verificáveis e limites para cor, superfícies, densidade, foco e adaptação. Encerrar quando cada condição tiver fonte, método de verificação e amostra afetada, sem expandir para auditoria completa ou paleta. |
| 2c. Clareza de regras e adoção | P5: que informação mínima evita escolhas locais? Consultar DC/EV e Q10–Q13; examinar documentação oficial de design systems apenas para comparar apresentação de regras e exceções. | Estrutura curta de registro de decisão e lista de custos/ambiguidades a avaliar. Encerrar quando um leitor puder identificar aplicação, exceções e dependências, sem selecionar ferramenta ou arquitetura. |
| 3. Síntese e crítica independente | Confrontar achados de 2a–2c com todas as amostras, princípios da marca e evidências contrárias. | Resposta provisória por pergunta, divergências e lacunas, mais protocolo de comparação para a Etapa C. Encerrar quando lacunas críticas estiverem resolvidas ou explicitamente bloquearem a comparação. |

Após a preparação comum, 2a–2c podem ocorrer em paralelo. Tipografia e espaço devem ser tratados juntos; sua síntese precisa incorporar as restrições de 2b e a simplicidade exigida por 2c. Não combinar conclusões independentes como se já formassem um sistema coerente.

Cada frente deve registrar pergunta, fonte/URL, versão ou data pertinente, achado, aplicação ao STAPI, contraponto e limite. Pesquisar novas referências somente enquanto houver uma dúvida sem resposta ou conflito material: evitar coleta aberta de inspiração. A etapa encerra por cobertura das perguntas, não por quantidade de referências.

Na crítica, um responsável diferente do autor pode questionar transferência entre densidades, acessibilidade, semântica e manutenção. Quando agentes forem mobilizados, há oportunidade de revisão entre famílias de modelos, sob o mesmo recorte e sem elaborar rebrandings independentes. Registrar objeção, evidência e resposta; divergências de preferência ou prioridade seguem para Lucas. Essa crítica prepara, sem substituir, a revisão das alternativas prevista na Etapa D.

**Entrega da Etapa B:** síntese modular das evidências e critérios, matriz das amostras e protocolo de comparação. Sem estudos visuais nessa entrega; alternativas visuais pertencem à Etapa C e precisam de conteúdo, condições e suporte previamente combinados.

## 10. Questões que exigem decisão do Lucas

1. **Aprovar ou ajustar a alternativa A:** priorizar hierarquia e ritmo antes de uma investigação cromática ou de componentes completos?
2. **Confirmar o peso dos contextos:** passageiro e motorista como núcleo, com administração como contraponto limitado, atende à prioridade pretendida para esta rodada?
3. **Autorizar o início da Etapa B:** após eventuais ajustes, liberar apenas a pesquisa dirigida descrita aqui. A aprovação conceitual dos documentos v1.0 não substitui esta decisão.

Na revisão, Lucas poderá esclarecer quais qualidades das referências internas mais valoriza (Q04); isso ajuda a crítica autoral, sem exigir reabrir os fundamentos. Não é necessário decidir agora tokens, fontes finais, biblioteca, stack ou todas as questões do acervo. Participação de João Pedro será pertinente se surgir uma dúvida material de domínio ou manutenção; não é pré-requisito automático para a pesquisa visual.

## 11. Critérios de conclusão da primeira rodada

**Encerramento da Etapa A:** este planejamento contém alternativas distintas, recomendação, perguntas rastreáveis, amostras limitadas, critérios, dependências e responsabilidades. A entrega documental pode ser concluída enquanto a avaliação de Lucas permanece pendente. Nenhuma atividade da Etapa B começa automaticamente.

**Conclusão futura da rodada de investigação e exploração:** após as autorizações correspondentes, haverá evidências suficientes para responder P1–P5, alternativas comparáveis nos contextos acordados, registro dos trade-offs e limites, crítica independente e revisão de Lucas. O resultado esperado é uma recomendação sobre relações reutilizáveis e exceções justificadas, com lacunas e decisões pendentes explícitas. Isso não equivale à consolidação do design system nem exige resolver todas as fundações. Se não houver evidência para recomendar, registrar o bloqueio e a menor investigação adicional necessária, sem multiplicar estudos sem pergunta.

**Fora do escopo de toda esta rodada:** modificar o aplicativo ou os repositórios STAPI Design; implementar design system, componentes ou migrações; redesenhar telas e fluxos; selecionar biblioteca de componentes ou fixar stack de prototipação; criar logotipos ou refazer identidade; revisar LGPD, regras de menores, permissões ou prontidão operacional; retirar avisos; acessar documentos reais ou conduzir testes com usuários sem autorização; produzir catálogo amplo, dezenas de estudos ou valores definitivos de tokens. Nome, logotipo e identidade nacional unificada permanecem estabelecidos. A primeira rodada informa escolhas posteriores; não as publica nem as implementa.
