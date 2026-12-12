# Questões em aberto

## Contexto e objetivo

Este registro separa decisões futuras de lacunas de evidência. Nenhum item determina a estética ou autoriza implementação. As questões derivam do briefing e dos [relatórios especializados](README.md); as prioridades abaixo são organização da pesquisa, não um roadmap aprovado.

## Para a redação dos fundamentos de marca

### Q01. Produto pretendido e situação atual

O briefing aponta um produto real futuro, enquanto as páginas legais ainda descrevem demonstração acadêmica. Que descrição de estágio deve acompanhar a comunicação externa? A definição depende dos responsáveis pelo produto e de sua situação operacional; não pode ser extraída apenas dos templates. Ver PA e IR-03–IR-04.

### Q02. Públicos e situações prioritárias

Quais tarefas e situações terão maior peso na próxima exploração: passageiro consultando paradas e viagem, motorista em operação ou administração analisando documentos? Há combinações de papéis no código, mas não há pesquisa de frequência, contexto ou dificuldade. A resposta exige contato com os públicos e dados sintéticos representativos para futuras avaliações. Ver PA02–PA03.

### Q03. Acolhimento, expressividade e voz

Que tom funciona em boas-vindas, erro, falta de vaga, documento recusado, indisponibilidade e confirmação? A home já possui frases por período e perfil; sua existência não comprova adequação para todos os públicos. A direção humana e profissional é relatada, mas os limites precisam de exemplos e revisão dos responsáveis, depois de pesquisa e experimentação. Ver síntese, seção 9.

### Q04. O que explica a preferência pelas referências internas?

A leitura identificou largura editorial, hierarquia, links, apoio lateral e contexto de formulário. Ainda falta observar com o responsável quais características sustentam a percepção de refinamento. A preferência não valida toda a tela ou suas medidas. O uso literal de `1.618` foi localizado fora das páginas legais, sem confirmação da intenção histórica. Ver IR03–IR06.

## Para a exploração do futuro design system

### Q05. Preservar essência cromática com quais critérios?

Nome e logo estão preservados pelo briefing; a preferência cromática admite refinamento fundamentado. O aplicativo e o catálogo já têm mapeamentos semânticos diferentes. Quais relações atuais carregam reconhecimento de marca e quais são decisões técnicas ou locais? Isso exige explorar alternativas e avaliar aplicações, sem escolher agora uma rampa. Ver VF01–VF04 e DC20.

### Q06. Tipografia, ícones e relações espaciais

Inter, Liberation Sans e Material Symbols descrevem partes do acervo atual. Outras fontes permanecem em uma prévia histórica. Quais critérios de legibilidade, expressão, cobertura, desempenho e manutenção orientarão a escolha futura? Que relações entre títulos, texto, campos e superfícies funcionam em diferentes densidades? Nenhuma família, escala ou valor foi decidido. Ver VF05–VF14, DC09–DC10 e EV07–EV09.

### Q07. Componentes de domínio e peças gerais

Quais diferenças entre card de rota, listagem operacional, navegação e formulário precisam de variantes próprias? Quais representam duplicação sem necessidade? O código mostra includes úteis e muitas montagens locais, mas não determina a fronteira ideal de abstração. A avaliação posterior deve preservar contratos, permissões, SSR e simplicidade para a equipe. Ver CP01–CP09.

### Q08. Estados e fallback

Qual comportamento mínimo deve permanecer quando JavaScript falha, um arquivo não pode ser reutilizado, uma solicitação volta para correção ou não há viagem disponível? Toasts, erros e diálogos têm padrões diferentes. Falta avaliar percepção e operação em estados reais de teste, sem prometer correções nesta etapa. Ver CP06–CP09.

### Q09. Acessibilidade e uso móvel

Quais fluxos precisam primeiro de avaliação com teclado, leitores de tela, zoom, cores forçadas, toque e conectividade limitada? A evidência atual é de mecanismos no código e capturas estáticas de guias. Ela não certifica contraste de todos os pares, foco, reflow ou operação em dispositivo físico. Ver VF09–VF11 e VO01–VO03.

## Para a futura adoção por humanos e agentes

### Q10. Encontrar um padrão com pouco contexto

Que termos iniciantes e agentes usam para procurar uma tarefa? A busca atual trabalha nome, grupo e finalidade, mas sua eficácia não foi medida. Um estudo posterior pode observar localizar uma receita, reconhecer seu status, identificar dependências e adaptar um exemplo. Esse teste avaliaria o mecanismo sem presumir que o problema é apenas o tamanho da página. Ver DC06–DC08 e EV01–EV06.

### Q11. Custo de adaptação

Quanto trabalho permanece entre copiar o snippet e obter uma interface correta no Django? O catálogo depende de estilos, wrapper e handlers próprios, e os contratos reais ficam em outro repositório. A próxima iniciativa precisa investigar onde a adaptação gera dúvidas ou decisões estéticas extras, principalmente para pessoas com pouca experiência em UI. A unidade definitiva de documentação e reutilização permanece aberta. Ver DC16 e CP04–CP08.

### Q12. Manutenção da fonte de verdade

Quem mantém a correspondência entre receita, tokens, estados e implementação quando o aplicativo muda? O material atual não demonstra sincronização automática, e há contradições documentais. Governança, atualização e critérios de aceitação pertencem a uma decisão futura, apoiada pela rotina da equipe. Ver DC20–DC21 e fontes.

### Q13. Adoção relatada e adoção medida

A limitação de adesão foi relatada pelo responsável. Quais barreiras são de descoberta, compreensão, conveniência de integração, participação da equipe ou manutenção? Os repositórios não permitem escolher uma causa única. É preciso observar tarefas e conversar com quem usou ou deixou de usar os guias. Ver EV e a análise por público em DC.

## Lacunas do acervo e da verificação

### Q14. História da cópia v0

Existe uma revisão versionada que corresponda exatamente ao manifesto disponível? Sem essa correspondência, não é possível atribuir branch, datas ou sequência de decisões ao snapshot local. A comparação direta permanece válida para os bytes registrados. Recuperar histórico só se justifica caso responda a uma dúvida relevante. Ver fontes e EV.

### Q15. Cobertura visual do aplicativo

Header, páginas legais, inscrição, renovação, documentos e operação de viagem ainda precisam de observação renderizada com dados sintéticos em ambiente autorizado. A preparação não foi feita nesta etapa para manter a consulta proporcional. As capturas dos guias não substituem a observação do produto. Ver observações visuais.

### Q16. Material demonstrativo e propostas futuras

Quais protótipos antigos e propostas do catálogo ainda ajudam a compreender necessidades, e quais devem apenas permanecer como registro? Declarações automáticas não são prioridade atual nem funcionalidade comprovada. Aparência pronta não define uma entrega futura; qualquer inclusão depende de decisão de produto posterior. Ver PA05–PA07 e DC04–DC05.
