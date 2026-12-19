# Evidências e amostras da Etapa B

## Autoridade e método

Pesquisa documental dirigida em 18/12/2026. O pedido de Lucas aprova o recorte A, a prioridade mobile-first de passageiros e motoristas e a execução da Etapa B; supera as pendências de autorização ainda descritas no [planejamento histórico](../../../planning/first-round-scope.md). Os três documentos v1.0 foram lidos integralmente e permanecem inalterados. Nenhuma amostra foi renderizada, implementada ou testada com usuários. Os conteúdos abaixo são sintéticos e não constituem microtextos aprovados.

A pergunta comum é como reutilizar relações tipográficas e espaciais, preservando necessidades diferentes. P1–P5 mantêm o sentido aprovado: hierarquia; espaço e densidade; identidade e semântica; robustez; adoção. Fontes externas e suas datas estão nos relatórios especializados. Esta base foi preparada antes da pesquisa externa.

## Evidências internas selecionadas

| Item | Evidência e procedência | Natureza e limite | Consequência |
| ---- | ----------------------- | ----------------- | ------------ |
| E1 | [IR03–IR04](../../../research/internal-design-references.md): abertura, largura limitada, alinhamento, links e ritmo editorial. | Observação histórica de código; preferência relatada por Lucas, sem validação da composição atual. | Transferir relações entre papéis; não importar colunas, medidas ou proporções. |
| E2 | [IR05–IR06](../../../research/internal-design-references.md): ida/volta, embarque/desembarque, ajuda e resumo. | Código histórico; não prova compreensão. | Manter quatro escolhas identificáveis mesmo quando empilhadas. |
| E3 | [UT01–UT05](../../../research/user-testing-evidence.md): dificuldades históricas de descoberta, etapas e seletores. | Relatos documentados; versões e sessões não reconciliadas, sem cobertura suficiente de motoristas/acessibilidade. | Investigar próximo passo e associação de ajuda; não declarar persistência nem solução. |
| E4 | [VF05–VF14](../../../research/visual-foundations.md) e [CP03–CP09](../../../research/components-and-patterns.md): hierarquias e feedback locais, mecanismos compartilhados parciais. | Inventário histórico, sem auditoria de frequência ou pixels. | Papéis comuns e exceções explícitas antes de catálogo. |
| E5 | [DC06–DC21](../../../research/stapi-design-current.md), [EV](../../../research/stapi-design-v0-and-evolution.md), [Q10–Q13](../../../research/open-questions.md). | Busca e contratos existem; adesão limitada é relato, causas não medidas. | Documentos localizáveis, curtos, com dependências e uma regra canônica. |
| E6 | [Direção v1.0, §§3–5 e 9](../../../design-direction.md). | Diretriz aprovada, não resultado experimental. | Expressividade contextual; marca, ação e estado são papéis diferentes. |

## Verificação pontual do domínio

Consulta somente leitura em `/home/lukennhas/code/stapi1`, remoto `https://github.com/stapibr/stapi.git`, branch `main`, HEAD `6ab4823aac5639c1a2fbbe4b005455686ecaa139`, checkout limpo na consulta. Não foi escolhido como checkout de implementação nem recebeu alterações. Trata-se de revisão acessível em 18/12/2026, não certificação da última versão publicada. Os SHAs históricos dos relatórios não foram substituídos.

- D1: [solicitação, estados e tipos](https://github.com/stapibr/stapi/blob/6ab4823aac5639c1a2fbbe4b005455686ecaa139/src/core/models/SolicitacaoInscricaoRota.py#L7-L20): `pendente` e `devolvida` existem; não inventar diagnóstico ou prazo.
- D2: [presença](https://github.com/stapibr/stapi/blob/6ab4823aac5639c1a2fbbe4b005455686ecaa139/src/core/models/Presenca.py#L4-L11) e [apresentação](https://github.com/stapibr/stapi/blob/6ab4823aac5639c1a2fbbe4b005455686ecaa139/src/templates/visualizar_viagem/index.html#L606-L644): Pendente, A bordo e Desembarcado são distintos. [Registro de embarque](https://github.com/stapibr/stapi/blob/6ab4823aac5639c1a2fbbe4b005455686ecaa139/src/core/services/PresencaService.py#L395-L449) altera presença e horário após validações. Identificar alguém não comprova registro.
- D3: [viagem](https://github.com/stapibr/stapi/blob/6ab4823aac5639c1a2fbbe4b005455686ecaa139/src/core/models/Viagem.py#L4-L9): Agendada, Em andamento, Concluída e Cancelada. A amostra operacional usa Em andamento, com veículo parado e sem presumir interação durante condução.
- D4: [formulário e resumo](https://github.com/stapibr/stapi/blob/6ab4823aac5639c1a2fbbe4b005455686ecaa139/src/templates/solicitar_rota/index.html#L341-L475) e [resumo/envio](https://github.com/stapibr/stapi/blob/6ab4823aac5639c1a2fbbe4b005455686ecaa139/src/templates/solicitar_rota/index.html#L542-L587) confirmam quatro paradas e envio de solicitação. O fragmento não representa formulário completo nem permite envio sem requisitos/documentos.

## Conteúdo comum para comparação futura

### S1 — Passageiro: orientação, escolha e resumo

Tarefa: distinguir as paradas de ida e volta e conferir o resumo antes do envio de uma solicitação. Densidade baixa a média; prioridade central no celular. Ordem pretendida: contexto da rota → orientação → grupos Ida e Volta → resumo → próximo passo. A orientação permanece disponível; não introduzir uma etapa nova.

- Título: “Confira suas paradas”. Contexto: “Rota Lagoa Serena — Campus Central” (localidade fictícia).
- Orientação normal: “Escolha onde embarcar e desembarcar na ida e na volta. Confira as quatro paradas no resumo.”
- Ajuda por campo: “Onde você entra no ônibus na ida”; “Onde você sai do ônibus na ida”; equivalentes explicitamente nomeados para volta.
- Ida: Embarque “Praça da Matriz”; Desembarque “Campus Central”. Volta: Embarque “Campus Central”; Desembarque “Praça da Matriz”.
- Resumo: “Confira antes de enviar”, seguido dos quatro pares completos de rótulo e valor. Ação de referência: “Enviar solicitação de inscrição”, apenas como próximo passo do fluxo existente, sem simular envio.
- Pressão: substituir “Praça da Matriz” por “Praça Professora Maria da Conceição — acesso pela Rua São João” em todas as ocorrências; orientação passa a “Escolha as paradas de embarque e desembarque nos dois sentidos. Na volta, confira novamente onde você entra e onde sai do ônibus antes de enviar sua solicitação.”

Não acrescentar sucesso ao resumo: revisão de escolhas não é inscrição aceita. A amostra se restringe ao trecho de paradas; documentos, elegibilidade e validação continuam fora do fragmento. O “texto com link” previsto na Etapa A fica explicitamente adiado neste corpus: nenhum destino de ajuda foi verificado para esse fragmento. A distinção entre link editorial e ação não poderá ser considerada avaliada; sua inclusão posterior exige destino e conteúdo comuns às alternativas, sem inventar funcionalidade.

Para a futura verificação operável de N13, o estado normal continua com as quatro escolhas acima. Acrescenta-se um estado inicial de ensaio, sem seleção, com o texto “Selecione uma parada”; ele não define validação ou regra nova do produto. O elenco sintético fixo será: embarque na ida e desembarque na volta — “Praça da Matriz” e “Escola Municipal”; desembarque na ida e embarque na volta — “Campus Central” e “Terminal Acadêmico”. Na pressão, a parada longa substitui “Praça da Matriz” também nas opções. Essas opções são conteúdo do fragmento, não uma alteração da rota real.

Percurso comum de ensaio: conferir os quatro controles sem seleção; selecionar os valores normais; mudar o embarque na ida para “Escola Municipal”; conferir controle e resumo; restaurar “Praça da Matriz” (ou sua substituição longa na pressão). Não executar envio, validação de elegibilidade ou persistência. A apresentação integral do valor longo e a eventual limitação de controle nativo seguem o protocolo; reticências não podem ser presumidas em todo navegador sem observação.

### S2 — Motorista: consulta operacional com veículo parado

Tarefa: localizar pessoa e respectivas paradas em uma viagem. Densidade média; prioridade central no celular. Ordem pretendida: viagem/sentido → pessoa procurada → embarque/desembarque → estado associado à pessoa. O estado pode ganhar prioridade quando necessário à tarefa; isso deve ser anotado, sem inferir urgência de todo Pendente.

Contexto: “Lagoa Serena — Campus Central · Ida · 18/12/2026 · 06:30 · Em andamento”. Registros sintéticos, na mesma ordem em todas as alternativas:

| Pessoa | Embarque | Desembarque | Estado |
| ------ | -------- | ----------- | ------ |
| Ana Beatriz da Silva | Praça da Matriz | Campus Central | Pendente |
| José Luís de Araújo | Escola Municipal | Campus Central | A bordo |
| João Vítor dos Santos | Praça da Matriz | Terminal Acadêmico | Desembarcado |

Pressão: substituir o nome da primeira pessoa por “Ana Beatriz da Conceição Albuquerque de Oliveira” e seu embarque pela parada longa de S1. Preservar os demais dados para isolar quebra de linha, associação e varredura. Não acrescentar contagem, diagnóstico, GPS, busca funcional, ações de registro ou alerta de atraso. A lista é recorte de consulta, não novo painel operacional.

### S3 — Administração: contraponto limitado

Tarefa: localizar uma solicitação e sua situação; maior densidade, sem frente administrativa própria. Contexto “Solicitações de inscrição · Lagoa Serena — Campus Central”. Ordem pretendida: identificação da solicitação/pessoa → tipo e situação → data → consulta.

| Identificador sintético | Pessoa | Tipo | Situação | Recebimento | Ação de referência |
| ----------------------- | ------ | ---- | -------- | ----------- | ------------------ |
| 1041 | Ana Beatriz da Silva | Inscrição inicial | Pendente | 18/12/2026 · 08:10 | Consultar solicitação |
| 1042 | José Luís de Araújo | Renovação | Pendente | 18/12/2026 · 08:25 | Consultar solicitação |
| 1043 | João Vítor dos Santos | Inscrição inicial | Pendente | 18/12/2026 · 08:40 | Consultar solicitação |

Pressão: nome longo de S2 no primeiro registro e tipo “Regularização de suspensão” no terceiro (D1). Não misturar estados de uma fila sem comprovar seu filtro: todas permanecem Pendentes. Datas e IDs são dados ilustrativos, não novos campos ou regras. “Consultar solicitação” descreve a tarefa de acesso ao detalhe, sem fixar um novo contrato de interação. Não acrescentar decisões, motivos ou prazos.

## Matriz pergunta → amostra → evidência → observação futura

| Pergunta | S1 passageiro | S2 motorista | S3 contraponto | Base e limite |
| -------- | ------------- | ------------ | -------------- | ------------- |
| P1 | Distinguir direção, label, ajuda, valor e ação. | Associar estado e paradas à pessoa correta. | Distinguir situação e ação de consulta. | E1–E4; não mede rapidez real. |
| P2 | Proximidade dentro de direção maior que entre direções; resumo separado. | Linhas e alinhamento preservam comparação após quebra. | Comparar sem compactar alvos e texto indiscriminadamente. | E1–E2/E4; relações candidatas, sem medidas finais. |
| P3 | Resumo não parece sucesso. | Marca não comunica embarque. | Pendente não vira diagnóstico. | E6/D1–D4; reconhecimento depende de revisão autoral. |
| P4 | Orientação e parada longas, texto ampliado. | Nome longo e paradas completas no celular. | Reflow mantém associação de campos. | E3 e domínio; ver requisitos externos no relatório específico. |
| P5 | Regra explica agrupamento e resumo. | Variante justifica densidade e prioridade. | Exceção explica comparação, sem novo sistema. | E5; ainda não há ensaio de adoção. |

## Condições compartilhadas e lacunas

Normal proposta: viewport de 390 CSS px, texto padrão e fonte disponível. Pressão comum proposta: 320 CSS px; ampliação de texto a 200%; reflow equivalente a 320 CSS px conforme WCAG; sobrescritas de espaçamento; carregamento de fonte ausente ou atrasado. São condições de avaliação futura, não tokens nem simulação de aparelho específico. Cada ensaio deve isolar a variável e depois combinar texto longo com tela estreita e ampliação, registrando a configuração exata. O protocolo detalha as diferenças entre zoom e alteração de texto.

Hipóteses: papéis e relações comuns reduzem arbitrariedade; menos superfícies podem melhorar varredura; uma família pode reduzir custo; expressividade editorial contida pode sustentar identidade. Nenhuma foi demonstrada com públicos do STAPI. Não há base para escolher fonte final, cronometrar população, prometer operação offline ou declarar conformidade. A baixa conectividade fundamenta observar fallback de fonte e integridade de conteúdo, sem inventar sincronização ou funcionalidades.
