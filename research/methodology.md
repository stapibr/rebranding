# Metodologia e cobertura

## Contexto

Esta etapa reúne conhecimento sobre o produto existente e duas iniciativas internas de padronização. A investigação subsidia documentos futuros de marca e direção criativa. Não define a identidade futura nem constitui uma auditoria completa de software, acessibilidade ou segurança.

## Objetivo

Identificar o que está implementado, como interfaces e padrões se relacionam e quais aprendizados podem orientar uma linguagem compartilhada. O trabalho privilegia evidências localizáveis, amostragem representativa e distinção entre implementação, demonstração e intenção.

## Restrições

Os repositórios de origem foram usados para leitura. Não houve implementação, correção, instalação de dependências, execução de testes, migrations, acesso a bancos, uploads ou configurações sensíveis. A documentação produzida não escolhe fontes, ícones, paleta ou valores definitivos para o futuro design system. A autorização de escrita e publicação ficou limitada ao repositório de rebranding.

As instruções pessoais e de projeto foram lidas para orientar o trabalho; seu conteúdo privado não é reproduzido como regra pública desta documentação. Registros locais de experimentos não versionados não foram promovidos a decisão institucional ou copiados para os relatórios.

## Distribuição da investigação

Seis agentes especializados, solicitados por Lucas e configurados com `gpt-6-luna` e raciocínio `high`, produziram os relatórios. O supervisor, `gpt-6.1-sol` com raciocínio `high`, inspecionou fontes, revisou os textos, conferiu seletivamente evidências e escreveu a consolidação. Os agentes não receberam autorização para subdelegar ou publicar.

- PA: produto, arquitetura e inventário funcional, com foco em rotas, templates e contratos relevantes à experiência.
- VF: fundações visuais, separando tokens declarados, valores do framework e aplicação efetiva.
- CP: componentes e padrões, com exemplos equivalentes e problemas de manutenção.
- IR: logo, header, páginas de leitura e inscrição em rota como referências positivas relatadas.
- DC: geração atual do STAPI Design, documentação, receitas e relação com o aplicativo.
- EV: geração v0 e comparação com a atual, sem presumir adoção pela equipe.

A execução foi dividida em duas levas de três especialistas para limitar sobreposição e consumo simultâneo. A frente histórica aproveitou o relatório da geração atual. Arquivos separados permitiram compartilhar contexto sem transcrições extensas e sem edições concorrentes do mesmo relatório.

## Métodos

1. Inspeção de instruções, identidade Git, estado dos cinco checkouts e revisões disponíveis.
2. Registro de hashes dos arquivos versionados das fontes e dos 47 arquivos da cópia v0 antes da investigação.
3. Descoberta estrutural com buscas dirigidas e leitura com números de linha; cruzamento seletivo entre URL, template, view, Form e service.
4. Amostragem de páginas públicas, formulários de entrada, áreas dos três perfis, fluxos de inscrição/documentos, rotina e manutenção administrativa.
5. Comparação de fonte de tema, estilos globais, marcação local e documentação dos guias. Arquivos compilados e recursos de terceiros não foram contados como decisões autorais da interface.
6. Captura estática delimitada dos guias atual e v0, com recursos embutidos em cópias temporárias. As adaptações e os limites estão em [observações visuais](visual-observations.md).
7. Revisão pelo supervisor das conclusões com maior consequência para a síntese, incluindo fronteiras de implementação, proporções de leitura e diferenças entre instruções e mecanismos de reutilização.
8. Validação documental, revisão de dados sensíveis e comparação final das fontes com o registro inicial.

## Classificação das afirmações

- Fato observado: verificável no código, documentação ou captura identificada. Uma instrução escrita é fato sobre o documento; sua aplicação exige outra evidência.
- Relato do responsável: informação fornecida por Lucas, incluindo preferências e problemas de adoção.
- Interpretação: leitura analítica sustentada pelos exemplos; avaliações de refinamento e facilidade de uso pertencem aqui.
- Hipótese: possibilidade ainda sem evidência suficiente, indicada como tal.
- Questão em aberto: decisão ou lacuna que fica para pesquisa, experimentação ou validação posterior.

Em cada família funcional, implementado significa que a leitura encontrou ligação entre interface e backend correspondente. Não significa validação de produção, teste executado ou cobertura integral de todos os estados. Um protótipo com dados plausíveis continua sendo protótipo.

## Exemplos de leitura e seus limites

Encontrar `aria-expanded` e tratamento de Escape comprova a existência desses mecanismos. Não comprova toda a navegação por teclado ou compatibilidade com leitor de tela. Encontrar um token de cor comprova sua declaração; exemplos em templates são necessários para demonstrar adoção. Uma receita classificada como integrada pode representar uma funcionalidade existente com visual diferente do aplicativo.

A percepção de refinamento das páginas de leitura é interpretada a partir de hierarquia, largura de leitura, ritmo e composição. A lembrança de razão áurea precisa ser confrontada com os valores implementados. Não se toma uma preferência estética como prova de perfeição.

## Limitações gerais

Esta investigação não conduziu novas sessões com usuários, medição de uso, avaliação em produção ou testes com tecnologia assistiva ou dispositivo físico. Isso não significa ausência de testes no histórico do STAPI: registros existentes foram recuperados na consulta complementar descrita abaixo. A análise não mede a capacidade real de adesão de pessoas ou agentes. A cobertura por código identifica possibilidades e riscos, mas não certifica responsividade, contraste de todos os estados ou funcionamento de interações.

Os materiais legais descrevem uma demonstração acadêmica. O responsável esclareceu posteriormente que essa comunicação é deliberada por preocupações com LGPD, e que o foco presente é visual. A possibilidade de produto futuro não torna os avisos um defeito ou um compromisso imediato de operação. Esta investigação não valida o efeito jurídico desses textos nem os atualiza.

## Consulta complementar e correção de cobertura

Após o encaminhamento de relatos pelo responsável, o supervisor leu o documento de testes já ligado no README e consultou issues por buscas dirigidas no GitHub. Foram lidos o corpo e os comentários das issues 320, 343, 369, 382 e 467. Nenhuma issue foi alterada e não houve nova delegação ou execução de testes.

A leitura inicial omitiu esse acervo. O [levantamento complementar](user-testing-evidence.md) separa registros encontrados, resultados relatados, limites metodológicos e inferências futuras. Não soma sessões sem identificação inequívoca, não usa fechamento de issue como prova de correção e não confunde testes do aplicativo com avaliação de adoção dos guias.

O [complemento de contexto](context-update.md) mantém os relatos atribuídos a Lucas separados das interpretações do Muse. Não houve auditoria jurídica ou escolha de política de idade, nem confirmação definitiva de equipe e responsabilidades futuras.

As revisões e a natureza incompleta do histórico v0 constam em [fontes](sources.md). A [síntese](synthesis.md) mantém as decisões futuras abertas e o [registro de questões](open-questions.md) separa lacunas de decisões ainda não tomadas.
