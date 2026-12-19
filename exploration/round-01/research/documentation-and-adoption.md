# Documentação e adoção das relações visuais

## Pergunta e alcance

P5: como tornar regras de hierarquia e composição localizáveis e aplicáveis por desenvolvedores e agentes, sem exigir decisões locais arbitrárias? Esta é uma proposta documental leve, não escolha de ferramenta, arquitetura, biblioteca ou governança. Pesquisa em 18/12/2026; a [base comum](evidence-and-samples.md) distingue fatos internos e hipóteses.

## Achados dirigidos

| ID e pergunta | Evidência e fonte | Aplicação possível | Onde funciona mal e limite | Consequência para comparação |
| ------------- | ----------------- | ------------------ | -------------------------- | ---------------------------- |
| A1 · P5 | [DC06–DC08 e DC16](../../../research/stapi-design-current.md): busca, finalidade e contratos coexistem com adaptação de snippets. [EV01–EV06](../../../research/stapi-design-v0-and-evolution.md): evolução de página extensa para catálogo. Fontes históricas de 12/12/2026. | Começar pelo problema e papel visual, com ligação direta à regra e dependências. | Índice sem vocabulário de tarefa continua difícil; modularidade sozinha não prova descoberta. | Pedir ao leitor que localize a regra necessária, sem carregar acervo inteiro; registrar dúvidas, sem declarar adoção medida. |
| A2 · P5/P2 | [GOV.UK: componentes](https://design-system.service.gov.uk/components/), documentação contínua consultada em 18/12/2026: orientação de uso e exemplos acompanham as peças. | Relacionar a regra de agrupamento a S1, S2 e S3, em vez de apenas listar medidas. | Exemplos extensos podem parecer contratos prontos; a integração GOV.UK não existe no STAPI. | Exemplo deve declarar dados, papel e limite; copiar sua aparência não é critério de qualidade. |
| A3 · P5/P4 | [GOV.UK: critérios de contribuição](https://design-system.service.gov.uk/community/contribution-criteria/), consulta em 18/12/2026: necessidade, consistência, versatilidade e contexto testado são critérios distintos. | Separar hipótese, recomendação, decisão aprovada e avaliação realizada; informar o alcance da evidência. | Uma equipe pequena não deve importar o processo institucional completo; revisão especializada não representa usuários. | Cada alternativa explicita o que foi observado e o que continua sem teste. |
| A4 · P5/P2 | [GOV.UK: espaçamento](https://design-system.service.gov.uk/styles/spacing/), consulta em 18/12/2026: distingue espaçamento responsivo, estático e ajustes. | Documentar quais relações mudam com densidade ou largura e quais preservam associação. | Copiar a escala, breakpoint ou exceções do GOV.UK não fundamenta valores STAPI. | Registrar exceções como mudanças de relação por necessidade; não como coleção de classes por página. |
| A5 · P5/P1 | [GOV.UK: escala tipográfica](https://design-system.service.gov.uk/styles/type-scale/), referência explícita à v6.0.0 e posteriores, consulta em 18/12/2026: relaciona tamanhos/entrelinhas, usos e comportamento responsivo. | Explicar papel e relação antes do valor; corpo não precisa diminuir só porque a tela diminuiu. | Medidas adequadas a outro serviço não selecionam nossa escala ou fonte. | O leitor deve saber diferenciar título, contexto, label, dado, ajuda, ação e estado sem inferir pelo nome de um tamanho. |
| A6 · P5/P3 | [GOV.UK: Tag](https://design-system.service.gov.uk/components/tag/), consulta em 18/12/2026: explicita uso para situação e diferencia de interação. | Documentar a distinção entre Pendente e Consultar; aparência de estado não oferece ação inexistente. | Não importar a recomendação de omitir situações em contextos onde isso gere ambiguidade operacional. | Exemplo e contraexemplo devem demonstrar uma confusão concreta, sem inventar regra do domínio. |

Os achados externos são métodos de documentação e boas práticas específicas desses sistemas, não requisitos normativos para o STAPI. Não há estudo nesta etapa que demonstre melhora da adoção decorrente desta proposta. A repetição e as contradições DC20–DC21 justificam uma regra canônica; não provam que esse seja o único problema da adesão anterior.

## Unidade proposta de registro futuro

Um registro curto por relação reutilizável, recuperável por nome estável e termos de tarefa. Não se fixa estrutura de diretórios. A primeira leitura deve responder “serve para minha situação?”; detalhes, evidências e exceções ficam no mesmo registro ou em links diretos, sem duplicar regras concorrentes.

| Campo | O que registrar |
| ----- | --------------- |
| Identificação e situação | Nome da relação; pergunta P1–P5; hipótese, recomendação ou decisão aprovada; data/revisão. |
| Finalidade | Qual confusão ou esforço pretende reduzir. |
| Aplicação | Condições em que usar; papéis presentes; ordem de leitura e relações de proximidade, peso, largura e alinhamento. |
| Exceção | Gatilho observável, relação alterada, relação preservada e custo. Sem gatilho, não criar variante. |
| Evidência | Fonte primária, data/versão, amostra e distinção entre norma, observação, preferência e hipótese. |
| Exemplo e contraexemplo | Conteúdo sintético equivalente; explicar qual relação ajuda e qual confusão o contraexemplo introduz. Nesta etapa, somente descrição textual. |
| Limitação | O que não foi testado; casos onde a regra falha; dependência de domínio, implementação ou recursos. |
| Verificação | Como avaliar nome longo, texto ampliado, estreitamento, semântica e adoção. Referenciar o protocolo, sem repetir todos os requisitos. |

## Exemplo textual de registro, ainda provisório

**Relação: manter ajuda junto à escolha que explica.** Finalidade: evitar trocar embarque e desembarque ou sentidos. Aplicação S1: o grupo Ida contém seus rótulos, ajudas e valores; Volta explicita novamente os papéis. A distância entre ajuda e campo deve ser menor que a separação entre campos ou grupos que não lhe pertencem. Evidência: E2/E3 da base comum e orientação de agrupamento em tipografia e espaço; benefício no STAPI permanece hipótese.

Exceção S2: lista de consulta não precisa repetir instruções de preenchimento; nomes dos campos e associações continuam necessários após empilhamento. Exemplo: “Embarque na ida — Praça da Matriz”, com sua ajuda associada. Contraexemplo: ajudas das quatro escolhas juntas no fim, sem associação explícita. Limite: proximidade visual não substitui relação programática; não determina anatomia final de campo nem valida funcionamento assistivo.

**Relação: compactar contexto sem tornar o dado principal secundário.** Aplicação S2/S3: reduzir espaço entre registros apenas até onde nome, parada/situação e ação continuem associados e operáveis. Exceção: comparação administrativa pode alinhar dados em colunas em largura suficiente; no celular mantém identificação de cada campo. Contraexemplo: reduzir toda a tipografia para caber na tabela. Limite: quantidade ideal de registros visíveis permanece sem evidência de campo; nenhuma altura de linha final está aprovada.

## Consulta e custo de manutenção

Recomenda-se um índice por tarefa (“conferir paradas”, “consultar passageiro”, “comparar solicitações”) e por papel (“ajuda”, “estado”, “dado”), apontando às mesmas regras. Regra comum e variante devem ligar-se mutuamente. Isso é organização da informação, não especificação de mecanismo de busca ou gerador.

O ganho esperado é reduzir regras repetidas e interpretações implícitas. O custo é manter links, exemplos e evidência quando o domínio muda. Não espelhar medidas em várias receitas nem declarar sincronização automática com o aplicativo. A fonte de autoridade do domínio permanece distinta da decisão de apresentação. O status de uma demonstração não comprova integração.

Uma futura leitura crítica ou ensaio de adoção deve pedir: localizar a regra de S1; explicar por que S2 admite outra densidade; identificar o que não pode mudar em S3; apontar a fonte de um requisito e uma exceção. Registrar caminho de consulta, ambiguidades e decisões sem resposta. Não executar esse ensaio agora. Clareza editorial pode ser revisada nesta Etapa B; facilidade real de uso ainda exige avaliação própria.
