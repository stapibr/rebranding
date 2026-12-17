# Revisão independente dos fundamentos STAPI v0.3 — Revisor B (Google)

- **Escopo revisado:** [brand-foundations.md](../../brand-foundations.md), [design-direction.md](../../design-direction.md) e [design-system-brief.md](../../design-system-brief.md) (versão consolidada v0.3, 17/12/2026, commit `5b8ab0a` em `stapibr/rebranding`).
- **Modelo e esforço efetivos:** `Gemini 4 Hydrogen` com esforço de raciocínio `High` (conforme metadados da sessão recebidos pelo agente; não há registro local de telemetria independente no repositório para confirmação adicional).
- **Independência e limites:** análise conduzida sem leitura de outros arquivos em `reviews/` e sem delegação. Verificações pontuais apoiaram-se em `research/` e em leitura somente consulta nos checkouts locais `stapi1`–`stapi5`, sem auditar o código inteiro do aplicativo nem executar renderização visual.

## 1. Resumo executivo

O conjunto v0.3 amadurece com solidez a transição entre a investigação preliminar de 12/12/2026 e a próxima etapa de pesquisa e exploração visual. Os três documentos preservam fielmente os invariantes do projeto, evitam transformar preferências pessoais em prescrições estéticas rígidas e mantêm fronteiras explícitas entre demonstração acadêmica, capacidade implementada e ambição futura.

Foram identificados **8 achados** (**1 de gravidade Alta**, **5 de gravidade Média** e **2 de gravidade Baixa**). Os dois pontos que exigem ajuste antes de disparar exploração autônoma por agentes são: (1) a redação que herda uma autorização passada de `commit`/`push` no repositório de rebranding e remete a `AGENTS.md` inexistente neste repositório (`GE-01`, Alta), e (2) o conjunto de lacunas operacionais de recorte inicial (`Q02`), formato comparável das amostras na Etapa C e omissão da coexistência municipal na direção e no briefing (`GE-02`, `GE-03`, Média). Corrigidos esses pontos e saneadas as referências opacas (`Astra`, `Muse`, anexos de conversa e SHA inválido em `GE-04`), o material fica pronto para iniciar a Etapa A.

## 2. Avaliação geral do conjunto (critérios A–F)

### A. Coerência

O trio é majoritariamente coerente entre si e respeita as decisões estabelecidas. Os contratos de domínio (`documento guardado` versus `requisito atendido`, `inscrição` versus `presença`, `QR` versus `embarque`, `painel` versus `permissão`) aparecem de forma consistente nos documentos de direção e briefing. Contudo, há quatro quebras pontuais de coerência: (i) a coexistência entre identidade nacional e identificação municipal aparece em [brand-foundations.md](../../brand-foundations.md#L144-L146), mas desaparece de [design-direction.md](../../design-direction.md) e [design-system-brief.md](../../design-system-brief.md); (ii) o briefing declara independência de modelo e ambiente, mas cita `"Astra"` e caminhos locais `~/code/...` e herda `"autorização anterior"` para commits/pushes (`design-system-brief.md`, linhas 72 e 166); (iii) há alternância não explicada entre `"gestores"`, `"administradores"` e `"organizadores"`; e (iv) a ressalva sobre links sublinhados nas páginas legais (`design-direction.md`, linha 124) tensiona a diretriz de acessibilidade contra dependência exclusiva de cor.

### B. Fundamentos

Critério muito bem atendido. [brand-foundations.md](../../brand-foundations.md) ancora o propósito educacional em fatos concretos da origem (deslocamento intermunicipal ao IFRN, grupos de mensagens, exposição indevida de CPFs), sem romantização nem valores inventados. A diferenciação entre público prioritário (`estudantes`) e termo geral (`passageiro`), o equilíbrio entre acolhimento e sobriedade sem infantilização ou burocratização, a proteção do nome e logotipo e a separação honesta entre qualidade visual pretendida e ausência de adequação jurídica/operacional estão claros e defensáveis.

### C. Liberdade criativa

Critério muito bem atendido. O conjunto resiste ativamente à tentação de congelar o acervo atual: explicita que `Inter` e `Liberation Sans`, razão áurea (`1.618`), famílias iconográficas, valores cromáticos específicos, proporções de coluna (`2:1`), ilustrações em estados vazios, expressão `"Ops!"` e referências como Apple anterior ao Liquid Glass ou Material Design servem para investigar raciocínio, não para copiar forma ou impor obrigação. A única restrição que merece ajuste fino é esclarecer o escopo da preferência por sublinhado em links fora das páginas legais (`GE-06`) e explicitar o núcleo hipotético da `"essência cromática"` (`GE-07`).

### D. Precisão e rastreabilidade

A maioria das citações ao código, ao catálogo atual (`72 receitas`), às proporções (`2:1` nas páginas legais e `1.618fr` em pontos específicos) e aos limites dos testes históricos (issues 320 e 343) confere com os registros verificáveis em `research/`. A grafia `"Sistema de Transporte Acadêmico Público Integrado"` em [brand-foundations.md](../../brand-foundations.md#L13) coincide com `README.md` e `doc/identidade-visual/doc-id-visual.md` em `stapibr/stapi` (enquanto [research/synthesis.md](../../research/synthesis.md#L5) usa `"Público e Integrado"`). Em contrapartida, há falhas concretas de rastreabilidade (`GE-04`): termos opacos (`Muse`, `Astra`), referência a arquivos de anexo de conversa em vez dos caminhos já versionados em `stapibr/stapi` (`doc/identidade-visual/doc-id-visual.md` e `doc/logo-projeto/`), citação à `issue #322` sem repositório e um hash histórico com 41 caracteres hexadecimais (`550b4bd470c7886c28867e05b0def2953a58029fe`).

### E. Metodologia do briefing

A estrutura em etapas A–F e os 13 critérios qualitativos (Seção 8, sem pontuação mecânica) formam um fluxo maduro e compatível com equipe pequena. Entretanto, três pontos prejudicam a execução prática por agentes e humanos: (i) `Q02` segue em aberto na Seção 9 sem um portão explícito na Etapa A para recortar a primeira rodada frente às 18+ categorias de componentes listadas em `5.5`; (ii) falta definir o suporte material das `"amostras comparáveis"` da Etapa C (ex.: protótipo HTML/CSS isolado versus Markdown), essencial para comparação visual justa na Etapa D (`GE-03`); e (iii) a Etapa E mistura validação de adoção do design system por devs/agentes com validação de compreensão de interface pelo usuário final apenas na pessoa dos autores (`GE-05`). Além disso, faltam regra de independência inicial e critério de parada na Etapa D.

### F. Organização

A divisão em três documentos com papéis distintos (porquê/identidade em `brand-foundations.md`, critérios visuais/de voz em `design-direction.md`, execução de pesquisa em `design-system-brief.md`) facilita leitura seletiva por assunto. O volume total (~625 linhas entre os três arquivos) é enxuto e produtivo. Ainda assim, há repetição desnecessária da cronologia de marca e do aviso do template Canva dentro de `design-direction.md` (linha 133), além de seis reiterações quase idênticas das vedações operacionais dentro do próprio `design-system-brief.md` (`GE-08`).

## 3. Achados

### GE-01 — Autorização passada de commits/pushes tratada como regra do briefing e remissão imprecisa a `AGENTS.md`

- **Gravidade:** Alta.
- **Localização:** [design-system-brief.md — Seção 4 ("Escopo operacional")](../../design-system-brief.md#L72): *"O repositório separado `stapibr/rebranding`, normalmente em `~/code/stapi-rebranding`, é o espaço documental de trabalho. A autorização anterior de Lucas para commits e pushes nesse repositório não se estende às fontes. Respeite os arquivos AGENTS.md, o estado existente e as autorizações da tarefa que efetivamente estiver sendo executada."*
- **Problema:** O trecho traz para um documento permanente de briefing uma autorização pontual concedida em conversa passada (registrada em [research/sources.md](../../research/sources.md#L57) como *"dentro da autorização expressa do pedido"* de 12/12/2026), criando conflito com o cabeçalho do próprio arquivo ([design-system-brief.md](../../design-system-brief.md#L3): *"Não é uma ordem de execução nem uma autorização de implementação"*) e com a frase imediatamente seguinte sobre respeitar as autorizações da tarefa efetiva. Além disso, `stapibr/rebranding` não possui arquivo `AGENTS.md` (existente apenas nos checkouts do aplicativo), e os caminhos absolutos `~/code/stapi1`–`~/code/stapi5` e `~/code/stapi-design` vinculam o briefing à organização de pastas de uma única máquina.
- **Impacto:** Induz agentes futuros a executar `git commit` e `git push` em `stapibr/rebranding` sem permissão explícita na tarefa corrente, ou a procurar um `AGENTS.md` inexistente e aplicar regras exclusivas do aplicativo Django ao repositório documental.
- **Evidência:**
  - Fato observado: texto literal em [design-system-brief.md](../../design-system-brief.md#L3) e [design-system-brief.md](../../design-system-brief.md#L72); registro da autorização pontual anterior em [research/sources.md](../../research/sources.md#L57); ausência de `AGENTS.md` verificada em `/home/lukennhas/code/stapi-rebranding` e presença confirmada em `/home/lukennhas/code/stapi1/AGENTS.md`.
  - Interpretação: agentes autônomos tendem a tratar declarações normativas na seção de "Escopo operacional" como autorização pré-aprovada de Git.
- **Correção mínima:** Reescrever o parágrafo deixando explícito que tanto `stapibr/rebranding` quanto as fontes exigem autorização da tarefa em curso para operações Git mutantes, esclarecer que `AGENTS.md` se aplica aos checkouts do aplicativo quando consultados, e qualificar os caminhos `~/code/...` como referências exemplares do ambiente atual.
- **Trade-off:** Exige confirmar permissão de commit/push em cada nova rodada em `stapibr/rebranding`, em troca de eliminar risco de publicação não autorizada e manter o briefing portável entre máquinas.

### GE-02 — Coexistência da identificação municipal/institucional omitida da direção de design e do briefing

- **Gravidade:** Média.
- **Localização:** [brand-foundations.md — Seção 8 ("Identidade nacional unificada")](../../brand-foundations.md#L144-L146): *"A identificação da instituição, como o nome do município ou outros elementos institucionais apropriados, poderá coexistir com a identidade do STAPI sem substituí-la. A apresentação concreta desses elementos permanece aberta."* Comparar com [design-direction.md — Seções 5, 6 e 12](../../design-direction.md#L55-L62) e [design-system-brief.md — Seção 3, Seção 5 e Seção 9](../../design-system-brief.md#L44).
- **Problema:** Os fundamentos estabelecem uma restrição dupla — rejeitar *white-label* e, ao mesmo tempo, acomodar identificação institucional (nome do município ou equivalente) coexistindo com a marca STAPI. Na tradução para [design-direction.md](../../design-direction.md) e [design-system-brief.md](../../design-system-brief.md), apenas a proibição de *white-label* foi preservada (linha 44 do briefing); a necessidade de investigar como e onde a identificação do município coexiste não entra nas linhas `5.4`, `5.5` nem em `Seção 9`.
- **Impacto:** Pesquisas e estudos de cabeçalho, autenticação, carteirinha de identificação e documentos podem consolidar composições fechadas apenas para a marca STAPI, gerando retrabalho quando a convivência com a identidade da prefeitura for incorporada.
- **Evidência:**
  - Fato observado: presença explícita em [brand-foundations.md](../../brand-foundations.md#L146) e ausência de menção a município/instituição coexistente em [design-direction.md](../../design-direction.md#L197-L201) ("O que permanece aberto") e em [design-system-brief.md](../../design-system-brief.md#L100-L114).
  - Interpretação: como agentes recebem o briefing e a direção como guia prático de execução, o requisito tende a passar despercebido nas amostras iniciais.
- **Correção mínima:** Acrescentar a coexistência da identificação municipal/institucional em [design-direction.md](../../design-direction.md#L199) (ou na Seção 5) e incluí-la explicitamente como caso de borda/espaço de composição em `5.4`/`5.5` de [design-system-brief.md](../../design-system-brief.md#L102-L114).
- **Trade-off:** Adiciona uma variável de composição ao cabeçalho e peças de identificação, evitando porém retrabalho arquitetural posterior na ambição multi-municipal.

### GE-03 — Recorte prioritário (`Q02`) solto frente à amplitude de `5.5` e formato material das amostras indefinido na Etapa C

- **Gravidade:** Média.
- **Localização:** [design-system-brief.md — Seção 5.5](../../design-system-brief.md#L110-L114), [Seção 6 — Etapa A e Etapa C](../../design-system-brief.md#L144-L158), [Seção 7](../../design-system-brief.md#L180) e [Seção 9](../../design-system-brief.md#L219) (*"- Q02: quais contextos e tarefas terão maior peso nas primeiras amostras?"*).
- **Problema:** A linha `5.5` lista 18+ categorias de componentes/estados e 6 exemplos de domínio sem prioridade de rodada, enquanto `Q02` fica apenas listada ao final (Seção 9), sem figurar como decisão de abertura da Etapa A — embora [brand-foundations.md](../../brand-foundations.md#L99) já estabeleça que o sistema nasceu prioritariamente para passageiros e motoristas. Além disso, a Etapa C exige *"amostras comparáveis"* (composição simples, formulário, listagem densa, estado vazio, alerta, feedback), enquanto a Seção 7 pede *"Markdown modular"* e [design-direction.md](../../design-direction.md#L185) veda escolher biblioteca/estrutura antecipadamente; não está definido em que formato executável ou visual (ex.: HTML/CSS estático isolado, capturas renderizadas ou apenas texto) essas amostras devem ser entregues para comparação.
- **Impacto:** Agentes podem dispersar esforço tentando especificar todas as famílias e perfis de uma vez ou produzir amostras em formatos heterogêneos entre modelos (um em prosa Markdown, outro em HTML/Tailwind renderizado), impedindo avaliar contraste, hierarquia e ritmo na Etapa D.
- **Evidência:**
  - Fato observado: lista extensa em [design-system-brief.md](../../design-system-brief.md#L110-L114), ausência de `Q02` e de formato de amostra em [Etapa A](../../design-system-brief.md#L144-L146) e [Etapa C](../../design-system-brief.md#L156-L158), e regra de prioridade em [brand-foundations.md](../../brand-foundations.md#L99).
  - Interpretação: a falta de um recorte mínimo de primeira onda e de suporte comum para amostras cria atrito direto entre modelos revisores.
- **Correção mínima:** Determinar na Etapa A a definição do recorte prioritário da primeira rodada (`Q02`, ancorado na prioridade de passageiros e motoristas já declarada nos fundamentos) e fixar um formato leve e neutro para as amostras da Etapa C (por exemplo, arquivos HTML/CSS estáticos isolados e capturáveis, sem vincular arquitetura final do produto).
- **Trade-off:** Introduz uma definição curta antes de iniciar a Etapa B/C, trocando abertura absoluta de formato por comparabilidade real entre alternativas visuais.

### GE-04 — Referências opacas (`Astra`, `Muse`), fontes externas não mapeadas ao repositório e SHA-1 de 41 caracteres

- **Gravidade:** Média.
- **Localização:** [design-system-brief.md — Seção 6, linha 166](../../design-system-brief.md#L166) (*"Não há obrigação de utilizar Astra na primeira etapa"*); [design-system-brief.md — Seção 2, linha 29 e Seção 5.4, linha 102](../../design-system-brief.md#L29); [brand-foundations.md — Seção 11, linhas 179 e 185–193](../../brand-foundations.md#L179-L193) (*"interpretação do Muse"*, `doc-id-visual.new.md`, `issue #322`, `550b4bd470c7886c28867e05b0def2953a58029fe`).
- **Problema:** Cinco lacunas concretas de rastreabilidade prejudicam a leitura autônoma do conjunto: (1) `"Astra"` é citado sem definição em nenhum arquivo do repositório, contradizendo a frase anterior (*"A metodologia é agnóstica quanto ao modelo"*); (2) `"Muse"` aparece em [brand-foundations.md](../../brand-foundations.md#L179) sem contextualização nem link para [research/context-update.md](../../research/context-update.md#L5), único local que o identifica como assistente pessoal de Lucas; (3) `design-system-brief.md:29` manda considerar arquivos nomeados por anexos de conversa (`identidade-visual.old.zip`, `doc-id-visual.new.md`) e `design-system-brief.md:102` diz *"quando disponíveis"* para a revisão 1.4 e os 9 SVGs em `doc/logo-projeto/`, quando na verdade a revisão 1.4 (`doc/identidade-visual/doc-id-visual.md`) e os 9 SVGs (`doc/logo-projeto/*.svg`) já estão versionados no repositório do aplicativo (`stapibr/stapi`); (4) a `issue #322` é citada sem qualificação de repositório (`PI-InfoWeb-CNAT/2026-STAPI`); e (5) o hash histórico `550b4bd470c7886c28867e05b0def2953a58029fe` possui 41 caracteres hexadecimais (um SHA-1 Git tem 40).
- **Impacto:** Consome contexto de agentes procurando `"Astra"`, `"Muse"` ou arquivos supostamente ausentes, e dificulta a auditoria futura por novos integrantes ou revisores externos.
- **Evidência:**
  - Fato observado: busca integral em `/home/lukennhas/code/stapi-rebranding` (excluindo `reviews/`) confirmou zero ocorrências de `"Astra"` fora de `design-system-brief.md:166`; contagem direta confirmou 41 caracteres em `550b4bd470c7886c28867e05b0def2953a58029fe`; inspeção de `/home/lukennhas/code/stapi1`–`stapi5` confirmou presença dos 9 SVGs (mais 2 PNGs) em `doc/logo-projeto/` e da revisão 1.4 em `doc/identidade-visual/doc-id-visual.md`.
- **Correção mínima:** Substituir `"Astra"` por formulação genérica (*"modelos mais caros ou profundos"*); explicar brevemente `"Muse"` em [brand-foundations.md](../../brand-foundations.md#L179) com link para [research/context-update.md](../../research/context-update.md#L5) (ou remover o nome próprio); mapear `doc-id-visual.new.md` e `doc/logo-projeto/` como já acessíveis no checkout de `stapibr/stapi`; qualificar a `issue #322` com repositório/URL; e corrigir ou anotar o hash de 41 dígitos.
- **Trade-off:** Pequeno ajuste editorial sem reabrir conteúdo, tornando o conjunto efetivamente independente de memória conversacional.

### GE-05 — Etapa E mistura avaliação de adoção técnica com compreensão de usuário final apenas com os autores

- **Gravidade:** Média.
- **Localização:** [design-system-brief.md — Seção 6 ("Etapa E — Validação humana e refinamento")](../../design-system-brief.md#L170-L172): *"Solicite avaliação de Lucas sobre identidade, expressividade e qualidade percebida; envolva João Pedro quando decisões de adoção, integração ou manutenção exigirem sua participação. Sempre que viável e autorizado, avalie compreensão e adoção com tarefas representativas. Por exemplo, localizar uma receita, montar um formulário, identificar sua variante correta ou distinguir estados de uma solicitação."*
- **Problema:** O parágrafo mistura na mesma atividade tarefas de **adotante técnico do design system** (*"localizar uma receita, montar um formulário, identificar sua variante correta"*) com tarefas de **usuário final da interface** (*"distinguir estados de uma solicitação"*), mantendo apenas Lucas e João Pedro no circuito de avaliação. Como Lucas idealizou e revisou as versões anteriores e João Pedro concentra o backend ([brand-foundations.md](../../brand-foundations.md#L160)), avaliar neles compreensão de estados ou descoberta de receitas não valida o público com pouca familiaridade tecnológica ([brand-foundations.md](../../brand-foundations.md#L103)) nem agentes/iniciantes sem contexto prévio ([design-direction.md](../../design-direction.md#L183)).
- **Impacto:** Risco de declarar eficácia de adoção ou clareza de estados com base na familiaridade dos próprios autores, repetindo o ponto cego que limitou a adesão do STAPI Design anterior ([research/synthesis.md](../../research/synthesis.md#L93)).
- **Evidência:**
  - Fato observado: formulação combinada em [design-system-brief.md](../../design-system-brief.md#L170-L172) e restrição a testes reais sem preparação em [design-system-brief.md](../../design-system-brief.md#L74).
  - Interpretação: separar ensaio de adoção (agente limpo / dev fora do contexto) de revisão autoral reduz viés de confirmação sem violar o escopo atual.
- **Correção mínima:** Dividir a verificação da Etapa E em dois eixos claros: (a) ensaio prático de descoberta e uso do design system por agente isolado (sem histórico da criação) ou pessoa sem contato prévio com o catálogo; (b) revisão conceitual/técnica com Lucas e João Pedro, registrando explicitamente que validação de compreensão pelo público-alvo real permanece condicionada a testes autorizados futuros.
- **Trade-off:** Acrescenta um ensaio controlado com agente/leitor externo, sem exigir recrutamento prematuro de participantes finais.

### GE-06 — Restrição sobre sublinhado em links pode induzir perda de pista não cromática fora das páginas legais

- **Gravidade:** Média.
- **Localização:** [design-direction.md — Seção 6 ("Referências internas")](../../design-direction.md#L124): *"Links nas páginas legais | Identificação, sublinhado, estados e relação com o texto. A preferência de Lucas é específica dessas páginas, não dos links de todo o aplicativo."*
- **Problema:** A observação esclarece corretamente que o estilo específico das páginas legais (descrito em [research/internal-design-references.md](../../research/internal-design-references.md#L31)) não obriga todo link do sistema. Porém, ao não distinguir **links inline em texto corrido** de **links de navegação ou componentes estruturados** (header, menus, cards), o texto pode levar agentes a eliminar sublinhado em links dentro de parágrafos de ajuda, avisos ou mensagens de erro, entrando em conflito com a regra de não depender exclusivamente da cor ([design-direction.md](../../design-direction.md#L67) e [design-system-brief.md](../../design-system-brief.md#L90)).
- **Impacto:** Na investigação da linha `5.5` (que inclui `links`) e `5.7` (acessibilidade), existe risco de propor links textuais identificáveis apenas por cor fora da área legal.
- **Evidência:**
  - Fato observado: restrição genérica em [design-direction.md](../../design-direction.md#L124) frente à regra de não exclusividade cromática em [design-direction.md](../../design-direction.md#L67) e [design-system-brief.md](../../design-system-brief.md#L126).
- **Correção mínima:** Acrescentar na linha 124 (ou na linha `5.5` do briefing) que a especificidade refere-se ao tratamento editorial de `legal/`, preservando a exigência de distinguir links em texto corrido sem depender apenas de cor nas demais telas.
- **Trade-off:** Preserva a liberdade de estilizar links de navegação sem sublinhado enquanto protege um requisito básico de acessibilidade.

### GE-07 — Ambiguidade terminológica no papel administrativo e na hipótese de "essência cromática"

- **Gravidade:** Baixa.
- **Localização:** [brand-foundations.md](../../brand-foundations.md#L21) (*"organizadores"*), [brand-foundations.md](../../brand-foundations.md#L65) (*"gestores"*), [brand-foundations.md](../../brand-foundations.md#L95) (*"Gestores e administradores"*), [brand-foundations.md](../../brand-foundations.md#L142) (*"essência cromática"*); [design-direction.md](../../design-direction.md#L65) e [design-direction.md](../../design-direction.md#L173) (*"administradores"*); [design-system-brief.md](../../design-system-brief.md#L52) e [design-system-brief.md](../../design-system-brief.md#L114) (*"análises administrativas"*).
- **Problema:** Os documentos alternam *"gestores"* e *"administradores"* sem declarar se nomeiam o mesmo perfil (`administradores` no aplicativo, conforme [research/synthesis.md](../../research/synthesis.md#L29)) ou funções diferentes. De modo análogo, *"essência cromática"* é usado como critério de preservação preferencial sem enumerar quais características atuais compõem a hipótese mínima sob análise (o verde institucional isolado, o quarteto semáforo + azul, ou também a base clara neutra).
- **Impacto:** Pode introduzir variação de rótulos nos estudos de voz (`5.6`) e avaliações subjetivas conflitantes sobre o que viola ou preserva a essência cromática (`5.2`).
- **Evidência:**
  - Fato observado: coexistência dos termos nas linhas citadas e questão aberta `Q05` em [research/open-questions.md](../../research/open-questions.md#L27-L29).
- **Correção mínima:** Esclarecer que *"gestores"* e *"administradores"* são tratados como o mesmo perfil nesta etapa (adotando um termo preferencial para interface) e explicitar em `5.2` as candidatas que definem a hipótese de *"essência cromática"* a ser avaliada.
- **Trade-off:** Pequena clarificação de vocabulário que não restringe escolhas finais da pesquisa.

### GE-08 — Repetição de cronologia histórica e vedações operacionais reduz economia de contexto

- **Gravidade:** Baixa.
- **Localização:** [design-direction.md — Seção 6, linha 133](../../design-direction.md#L133) (repete pitch/Canva, STEP vs. STAPI e datas 26/10 vs. 27/11 já detalhadas em [brand-foundations.md](../../brand-foundations.md#L33-L41) e [design-direction.md](../../design-direction.md#L57-L61)) e [design-system-brief.md — linhas 3, 47–48, 70, 74, 122, 176 e 225](../../design-system-brief.md#L70) (seis reiterações das mesmas restrições operacionais/LGPD dentro do mesmo documento).
- **Problema:** Embora avisos de escopo na abertura dos documentos cumpram papel legítimo de segurança, repetir a cronologia de datas do nome em `design-direction.md` e reproduzir as mesmas proibições operacionais em quase todas as seções de `design-system-brief.md` dilui o sinal do texto e aumenta o custo de atualização futura.
- **Impacto:** Pequeno acréscimo de ruído para agentes que carregam seções específicas e maior risco de divergência caso o estágio do projeto mude no futuro.
- **Evidência:**
  - Fato observado: comparação direta entre as linhas citadas nos três documentos.
- **Correção mínima:** Manter a cronologia completa apenas em `brand-foundations.md` (com link curto em `design-direction.md:133`) e concentrar as proibições operacionais de `design-system-brief.md` no cabeçalho e nas Seções 3–4, removendo repetições redundantes nas seções metodológicas.
- **Trade-off:** Pressupõe que agentes executores leiam a Seção 4 ("Escopo operacional") antes de executar qualquer etapa, requisito já declarado na Seção 2.

## 4. Pontos fortes a preservar

- **Honestidade epistêmica e separação de estágios:** a distinção rigorosa entre aspiração de marca, demonstração acadêmica deliberada, evidência de código e ausência de certificação jurídica/operacional ([brand-foundations.md](../../brand-foundations.md#L148-L156)) protege o projeto contra promessas indevidas.
- **Preservação do controle criativo sem engessamento:** o tratamento explícito de fontes, razão áurea, valores cromáticos, ícones, ilustrações, `"Ops!"` e referências externas como hipóteses e instrumentos de raciocínio — nunca como dogmas — dá liberdade real à etapa de pesquisa.
- **Ancoragem histórica precisa sem mitificação:** o registro da evolução STEP → STAPI, incluindo a explicação exata da votação no WhatsApp (4 votos entre 4 votantes, 1 abstenção por concordar com qualquer opção, em [brand-foundations.md](../../brand-foundations.md#L39)) e os avisos sobre reescrita com `git filter-repo` ([design-system-brief.md](../../design-system-brief.md#L33-L35)), é exemplar.
- **Semântica de domínio integrada ao design:** as quatro distinções operacionais de [design-direction.md](../../design-direction.md#L166-L169) e a regra de não inventar diagnósticos nem automatização inexistente em mensagens de erro ([design-direction.md](../../design-direction.md#L147-L156)) atacam problemas reais da interface.
- **Critérios qualitativos não mecânicos:** a Seção 8 de [design-system-brief.md](../../design-system-brief.md#L195-L213) orienta avaliação por conflitos e trade-offs em vez de pontuações artificiais, em sintonia com a Seção 10 sobre qualidade acima de volume de tokens ou agentes.

## 5. Lacunas materiais

Além dos pontos já detalhados nos achados (`GE-02` sobre identificação municipal, `GE-03` sobre priorização `Q02` e formato das amostras, e `GE-05` sobre separação de validação na Etapa E), há duas lacunas operacionais leves no desenho do processo:

- **Critério de independência e parada na Etapa D:** [design-system-brief.md](../../design-system-brief.md#L160-L166) orienta revisão cruzada entre famílias de modelos, mas não estabelece quando o revisor deve operar de forma cega/independente nem um limite máximo de rodadas antes de escalar divergências a Lucas.
- **Tradução prática das condições móveis e de conectividade em critério de amostra:** [brand-foundations.md](../../brand-foundations.md#L103) e [design-system-brief.md](../../design-system-brief.md#L128) destacam conectividade limitada, uso móvel e baixa familiaridade tecnológica, mas as amostras sugeridas na Etapa C ([design-system-brief.md](../../design-system-brief.md#L158)) não explicitam a obrigatoriedade de testar ao menos um fluxo crítico em restrição móvel/estreita (ex.: seleção de paradas ou estado de solicitação) já nessa rodada comparativa.

## 6. Prontidão para exploração

Os fundamentos conceituais (`brand-foundations.md` e `design-direction.md`) estão **conceitualmente sólidos**, e o conjunto está **quase pronto** para iniciar a pesquisa e exploração visual, desde que sejam resolvidos os **bloqueadores operacionais antes da execução autônoma por agentes**:

### Bloqueadores (resolver antes de disparar Etapa A/B)

1. Corrigir a cláusula de autorização de Git/commits e a remissão a `AGENTS.md` em [design-system-brief.md](../../design-system-brief.md#L72) (`GE-01`).
2. Definir na Etapa A a prioridade inicial `Q02` e o formato comparável das amostras da Etapa C ([design-system-brief.md](../../design-system-brief.md#L144-L158), `GE-03`).
3. Incluir a coexistência da identificação municipal/institucional no escopo de exploração da direção e do briefing (`GE-02`), para evitar retrabalho estrutural nas primeiras amostras de cabeçalho e identificação.
4. Remover `"Astra"`, contextualizar ou remover `"Muse"` e apontar os caminhos reais dos SVGs e da revisão 1.4 no repositório do aplicativo (`GE-04`).

### Melhorias opcionais / pós-largada (não impedem iniciar a Etapa A)

- Separar explicitamente os dois perfis de validação na Etapa E (`GE-05`) e adicionar regra de parada/independência na Etapa D.
- Esclarecer a distinção entre links inline e links estruturais em [design-direction.md](../../design-direction.md#L124) (`GE-06`).
- Uniformizar `gestores`/`administradores`, explicitar as hipóteses da `"essência cromática"` (`GE-07`) e enxugar repetições internas de cronologia e avisos (`GE-08`).
