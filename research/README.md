# Índice da investigação

## Objetivo

Permitir consulta por tarefa e assunto, sem exigir a leitura de todos os relatórios. A [síntese](synthesis.md) é o principal ponto de entrada para quem não tem acesso aos repositórios locais.

## Encontrar um assunto

- **Produto e fluxos:** [produto e arquitetura](product-and-architecture.md). Perfis combinados, navegação, famílias de páginas, fluxos ligados ao backend, demonstrações estáticas e distinção entre QR e embarque.
- **Valores e fundamentos atuais:** [fundações visuais](visual-foundations.md). Paleta e aliases, adoção, tipografia, espaçamento, forma, ícones, estados, movimento e responsividade no código.
- **Construção e reutilização:** [componentes e padrões](components-and-patterns.md). Includes, botões, campos, cards, feedback, modais, uploads e diferenças de fallback SSR.
- **Referências apreciadas:** [referências internas](internal-design-references.md). Logo, header, páginas de leitura, hierarquia editorial, links, paradas, documentos e verificação das proporções 2:1 e 1,618.
- **Como o guia atual funciona:** [STAPI Design atual](stapi-design-current.md). Receitas, busca, cópia, status, dependências, contratos e divergências de documentação.
- **Evolução e adoção:** [v0 e comparação histórica](stapi-design-v0-and-evolution.md). O que mudou, o que permaneceu e os limites da evidência sobre adesão humana.
- **O que foi visto renderizado:** [observações visuais](visual-observations.md). Capturas dos guias e fronteira entre observação e leitura de código.

- **Testes já realizados no projeto:** [registros históricos de testes](user-testing-evidence.md). Documento versionado, relatos nas issues, dificuldades observadas pelos autores e limites de correspondência e cobertura.
- **Esclarecimentos posteriores:** [complemento de contexto](context-update.md). Relatos do responsável, interpretações do Muse e consequências para a leitura da pesquisa.

## Conferir e continuar

- [Síntese consolidada](synthesis.md): responde às dez perguntas centrais e contextualiza a próxima etapa.
- [Questões em aberto](open-questions.md): decisões futuras, lacunas e maneiras de obter evidência.
- [Índice de evidências](evidence-index.md): símbolos e caminhos principais, agrupados por assunto.
- [Metodologia](methodology.md): responsabilidades, métodos, amostragem e limites das afirmações.
- [Fontes e revisões](sources.md): commits, checkouts, identidade do snapshot v0 e procedência dos relatos.
- [Verificação da entrega](verification.md): validação documental e preservação das fontes.

## Exemplos de consulta curta

Para entender o seletor de paradas, comece em IR-05–IR-06 no relatório de referências e confira CP-08 para os hooks de upload. Para descobrir se um componente existe no app, consulte PA e o caminho ligado à receita; o status do catálogo não basta. Para examinar uma cor, comece em VF-01–VF-03 e confira DC-20 antes de presumir equivalência com o guia.

Os identificadores PA, VF, CP, IR, DC e EV pertencem aos respectivos relatórios. VO identifica capturas do supervisor; UT identifica registros históricos de testes, e CR identifica os relatos complementares. Use os commits de [fontes](sources.md) para reproduzir uma leitura; a branch corrente pode ter evoluído depois desta pesquisa.
