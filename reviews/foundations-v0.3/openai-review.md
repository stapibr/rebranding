# Revisão independente A — Fundamentos STAPI v0.3

## 1. Resumo executivo

O conjunto está apto a orientar pesquisa e exploração visual. Os três documentos oferecem direção suficiente sem antecipar fontes, ícones, tokens ou componentes definitivos. Preservam as decisões de Lucas, distinguem a ambição de produto da demonstração atual e limitam adequadamente a autorização de trabalho. Não identifiquei bloqueadores para iniciar a exploração nem necessidade de redefinir a marca.

Registrei **um achado: 0 de gravidade Alta, 1 Média e 0 Baixa**. Ele trata da apresentação de uma hipótese causal como diagnóstico estabelecido na direção de design. A correção recomendada é localizada e não depende de nova auditoria ou pesquisa visual. As ressalvas presentes no restante do conjunto reduzem o risco, mas não qualificam diretamente aquela afirmação.

**Revisor:** A OpenAI. **Modelo efetivo informado pelo ambiente desta execução:** `gpt-6.1-sol`, esforço de raciocínio `high`. Essa identificação vem das informações de execução fornecidas ao agente; não houve verificação independente da infraestrutura do provedor. **Data:** 17/12/2026. **Revisão documental de referência:** commit `5b8ab0ab96dfa8cf84245c8a4159deb23181761a` do repositório de rebranding.

Li integralmente os três documentos v0.3 e consultei seletivamente a pesquisa existente para verificar contexto e sustentação. Esta revisão foi independente: não consultei outros pareceres em `reviews/`, não deleguei e não recebi conclusões prévias de outro revisor. Não executei o briefing, auditei o aplicativo ou escolhi soluções visuais.

## 2. Avaliação geral do conjunto

### Avaliação dos três documentos

**Fundamentos da marca:** não identifiquei problema material. A finalidade educacional, a origem intermunicipal e as necessidades dos passageiros fundamentam o posicionamento sem reduzir o produto a gestão administrativa. O texto inclui motoristas e gestores, preserva estudantes como prioridade sem torná-los o único público e separa terminologia de elegibilidade. Propósito, missão e valores são explicitamente formulações editoriais aprovadas conceitualmente, não resultados de pesquisa ou promessas públicas. A história detalhada tem função de preservar autoria e intenção; não recomendo removê-la apenas pela extensão.

**Direção de design:** está pronta para orientar alternativas. O equilíbrio entre estrutura minimalista, identidade expressiva e experiência humana é desenvolvido em decisões observáveis de composição, densidade, conteúdo e estados. Flat, geometria equilibrada e continuidade cromática permanecem diretrizes com espaço para justificativas. O único achado desta revisão está na explicação causal da inconsistência existente, não na direção criativa aprovada.

**Briefing de pesquisa:** está pronto para uma etapa de alinhamento e recorte. A separação entre invariantes, diretrizes e decisões pesquisáveis evita confundir investigação com autorização de implementação. Amostras comparáveis, revisão cruzada, aprovação humana e consolidação posterior formam um processo viável. O texto não exige investigar todos os assuntos com a mesma profundidade nem produzir um número arbitrário de alternativas. A priorização de tarefas ainda aberta deve ser resolvida no recorte da execução; não é necessário que este documento escolha as primeiras amostras antecipadamente.

### Critérios A–F

| Critério | Avaliação |
| -------- | --------- |
| A — Coerência | Nome, logotipo, públicos, identidade unificada e estágio do produto são tratados de maneira consistente. Não encontrei contradição que impeça a exploração. Os documentos distinguem aprovação conceitual e aprovação de soluções. |
| B — Fundamentos | Há propósito, contexto histórico e personalidade suficientes para orientar escolhas. A diferenciação é contextual e intencional, sem alegações não demonstradas de exclusividade no mercado. Não falta um novo valor ou manifesto. |
| C — Liberdade criativa | O acervo é referência para raciocínio, não catálogo obrigatório. Fontes existentes, razão áurea, famílias de ícones e aparência de referências externas não são impostas. As restrições expressas correspondem às decisões estabelecidas. |
| D — Precisão e rastreabilidade | A distinção entre relato, implementação, hipótese e ambição é forte. O briefing incorpora corretamente a cautela com a reescrita do Git. Há uma exceção localizada de linguagem causal, descrita em OA-01. A documentação histórica primária não foi revalidada nesta revisão. |
| E — Metodologia | O briefing diferencia pesquisa, propostas, revisão, aprovação e consolidação; protege fontes e dados; admite trabalho proporcional e aborda adoção por humanos e agentes. A validação proposta não é apresentada como comprovação de conformidade do produto inteiro. |
| F — Organização | Marca, direção e execução possuem funções distinguíveis. A repetição de invariantes e limites é útil para consulta independente. Os links de pesquisa permitem aprofundamento por assunto; não encontrei dependência circular que impeça compreender o conjunto ou repetição que exija reorganização estrutural. |

## 3. Achados

### OA-01 — A causa das inconsistências é afirmada com mais certeza do que as evidências permitem

- **Gravidade:** Média.
- **Localização:** [design-direction.md, seção 2 — Por que evoluir a linguagem visual](../../design-direction.md#2-por-que-evoluir-a-linguagem-visual), linhas 13–15.
- **Trecho preciso:** “Sem uma direção compartilhada suficientemente estruturada, soluções locais se acumularam e produziram diferenças” e “É a ausência de critérios de design que orientem as possibilidades oferecidas por essas ferramentas.”
- **Problema:** o texto passa da constatação de decisões distribuídas e diferenças entre interfaces para uma explicação causal afirmativa. Não atribui essa explicação a um relato identificado nem a qualifica como interpretação. A inspeção de código e documentação sustenta dispersão e incoerências, mas não estabelece por si só por que surgiram ou persistiram.
- **Impacto:** a futura pesquisa pode partir de um diagnóstico já encerrado e concentrar a resposta na criação de critérios adicionais. Isso pode reduzir a atenção ao custo de aplicar os critérios, aos mecanismos de reutilização e à manutenção, mesmo quando já havia orientação escrita. O risco importa especialmente porque a próxima iniciativa pretende superar limitações de adoção das anteriores.
- **Evidência verificável — fatos documentais:** a [síntese, seção 4](../../research/synthesis.md#4-quais-inconsistências-mais-importam), linhas 51–59, caracteriza a dispersão estrutural como interpretação sustentada por exemplos. A [síntese, seção 8](../../research/synthesis.md#8-quais-obstáculos-dificultam-adoção), linhas 93–97, registra ausência de medição da adoção e apresenta obstáculos como avaliações interpretativas. A [metodologia, limitações gerais](../../research/methodology.md#limitações-gerais), linha 59, declara que a investigação não mediu adesão real. A própria [direção de design, seção 10](../../design-direction.md#10-aprendizados-do-stapi-design), linhas 179–185, reconhece documentação existente e múltiplas hipóteses para adoção limitada.
- **Interpretação do revisor:** essas evidências não refutam a hipótese de uma direção insuficientemente compartilhada. Também não permitem tratá-la como causa comprovada. Inconsistência visual e adoção limitada não são o mesmo fenômeno; a segunda evidencia por que convém manter aberta a investigação do mecanismo que liga orientação e prática.
- **Correção mínima:** qualificar apenas a explicação causal da seção 2 como interpretação da investigação ou hipótese de trabalho. Preservar a constatação de decisões distribuídas, as diferenças observadas e o objetivo de construir uma direção comum; acrescentar que disponibilidade de critérios, aplicação e manutenção são dimensões a investigar. Não é necessário reescrever o diagnóstico inteiro nem entrevistar a equipe antes de explorar.
- **Trade-off:** a formulação fica menos categórica, mas ganha precisão e evita que a solução seja pressuposta pela descrição do problema. A seção 10 e a linha de investigação 5.8 do briefing já oferecem contrapesos; por isso, este achado não bloqueia o início da pesquisa.

## 4. Pontos fortes a preservar

- **Intenção histórica sem aprisionamento estético:** pitch, documentação original e marca atual recebem papéis diferentes. O template do pitch não é promovido a referência visual e as intenções do logotipo não são convertidas em raios ou formas obrigatórios.
- **Honestidade operacional:** documento guardado, requisito atendido, inscrição, presença, identificação e embarque são separados. Os exemplos de mensagens possuem condições explícitas de uso, evitando inventar causas, diagnósticos ou conclusões.
- **Acolhimento contextual:** humanidade não depende de humor ou ilustrações constantes. Erro, recusa e operação densa admitem expressão mais sóbria sem perder identidade.
- **Continuidade com liberdade:** há preferência cromática, preservação da marca e critérios formais, mas alternativas fundamentadas continuam possíveis. As referências Apple e Material não substituem a pesquisa nem definem a aparência final.
- **Sustentabilidade como parte do resultado:** descoberta, adaptação, documentação progressiva e reutilização técnica fazem parte do briefing. O conjunto reconhece que existência de documentação não demonstra adoção.
- **Limites da evidência:** testes históricos não são somados indevidamente nem apresentados como validação atual. A reescrita do Git é explicitada e não há obrigação de repetir a auditoria geral para reconciliar uma evidência localizada.

## 5. Lacunas materiais e limites de confirmação

Não identifiquei lacuna de fundamento que exija suspender a exploração. Há pendências relevantes para decisões posteriores, já reconhecidas pelo conjunto:

- **Recorte das primeiras amostras:** a [Q02](../../research/open-questions.md#q02-públicos-e-situações-prioritárias) permanece aberta. A execução deve escolher tarefas e situações suficientes para comparar alternativas, em vez de tomar a lista de linhas de investigação como um inventário a esgotar. Isso cabe à etapa A do briefing.
- **Aplicação da marca preservada:** não examinei os PDFs, ZIP histórico, revisão 1.4 original, conversas privadas ou nove SVGs oficiais. Não confirmo independentemente sua cronologia, autoria ou geometria. A [base documental dos fundamentos](../../brand-foundations.md#base-documental), linhas 183–193, identifica essas fontes e seus limites; o [briefing, seção 2](../../design-system-brief.md#2-contexto-e-fontes-de-trabalho), linha 29, já prevê consulta dirigida. Antes de aprovar estudos que dependam da geometria ou aplicação do logotipo, será necessário acessar os assets oficiais, sem reconstruí-los pela descrição.
- **Validade técnica atual:** não reconciliei os antigos SHAs com o histórico reescrito nem conferi os checkouts do aplicativo. As referências técnicas foram avaliadas como registros da investigação de 12/12, conforme o briefing determina. Uma proposta que dependa de contrato atual precisará dessa verificação localizada.
- **Validação futura:** compreensão, acessibilidade e adoção não foram demonstradas por esta revisão. As lacunas de públicos, versões e retestes já estão registradas em [Q09, Q15 e Q18](../../research/open-questions.md); não se tornam impedimentos para começar estudos isolados com dados sintéticos.

Esses limites não justificam reabrir nome, logotipo, públicos ou finalidade educacional. Também não tornam adequação jurídica ou prontidão operacional pré-requisitos desta etapa visual.

## 6. Prontidão para exploração e fontes consultadas

**Bloqueadores encontrados: nenhum.** Recomendo o ajuste de precisão OA-01 antes de consolidar a v1.0. A pesquisa dirigida pode começar com a v0.3, preservando seu caráter de exploração e registrando a causa das inconsistências como hipótese. Não proponho nova rodada geral de pesquisa, reescrita dos três documentos ou escolha antecipada de soluções. Além desse ajuste, não encontrei melhoria opcional suficientemente relevante para abrir outro achado.

**Fontes consultadas integralmente:** [fundamentos da marca](../../brand-foundations.md), [direção de design](../../design-direction.md), [briefing](../../design-system-brief.md), [síntese](../../research/synthesis.md), [complemento de contexto](../../research/context-update.md), [questões em aberto](../../research/open-questions.md), [metodologia](../../research/methodology.md), [fontes e revisões](../../research/sources.md), [README do repositório](../../README.md) e [verificação da investigação](../../research/verification.md). A configuração `.markdownlint-cli2.jsonc` foi lida para validar somente este relatório.

**Consultas dirigidas:** trechos do [índice de evidências](../../research/evidence-index.md), do [guia atual](../../research/stapi-design-current.md), da [evolução das gerações](../../research/stapi-design-v0-and-evolution.md) e de [componentes e padrões](../../research/components-and-patterns.md), para conferir a classificação das afirmações e os registros de adoção, dependências e reutilização. Não consultei referências externas, pois este parecer não depende de fixar requisitos normativos ou verificar fatos externos novos. Não consultei o relatório Gemini ou qualquer outro parecer da rodada.
