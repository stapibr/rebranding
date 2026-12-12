# Registros históricos de testes com usuários

## Objetivo e método

Este complemento localiza os registros de testes que ficaram fora da investigação inicial e delimita o que permitem afirmar. A consulta de 12 de dezembro de 2026 cobriu `stapi@e45efd6ec3eb29afd8042c0f86532aa55c969773`, em especial `README.md:54-62` e `doc/testes-usuario/testes-usuario.md:1-66`, e o corpo e os comentários das issues identificadas abaixo. Nenhum teste foi reexecutado, nenhum participante foi contatado e nenhuma issue foi alterada.

O fato observado é a existência e o conteúdo desses registros. Execução, condições e resultados históricos são relatos documentados da equipe, não observação direta desta investigação. Os links para comentários identificam os relatos mais precisamente que o estado aberto ou fechado de uma tarefa. Conteúdo de issues pode ser editado após a data da consulta; o documento Git está vinculado a uma revisão fixa.

## Síntese dos achados

Há evidência documental de sessões com usuários reais e de dificuldades concretas de descoberta, cadastro, verificação de e-mail, organização de informações, inscrição e seleção de paradas. Um relato inclui uso de Safari em iPhone e intervenção dos moderadores; outro descreve tarefas concluídas e tempo ativo por tarefa. O conjunto impede afirmar que o projeto não teve testes com usuários.

Essas fontes não permitem somar um total de participantes ou sessões independentes. A relação entre os dois relatos nas issues e as duas sessões do documento não está explicitada. Tampouco demonstram que os fluxos hoje analisados foram retestados, que toda melhoria foi aplicada ou que os guias de design tiveram sua adoção avaliada.

## UT01. Documento versionado de testes

[`stapi@e45efd6e: doc/testes-usuario/testes-usuario.md:1-66`](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/blob/e45efd6ec3eb29afd8042c0f86532aa55c969773/doc/testes-usuario/testes-usuario.md#L1-L66) se apresenta como consolidação de testes com usuários reais. O roteiro descrito envolve tarefa instruída e questionário de conclusão, facilidade, interface e sugestões. O README liga esse documento em sua lista de documentação (`README.md:54-62`). Ele já existia na revisão usada pela pesquisa inicial e não foi incluído naquela amostragem.

O documento registra duas sessões: uma de cadastro até verificação de e-mail e outra descrita como cadastro, login, entrada em rota, definição de rotina, perfil e carteirinha. Ambas têm conclusão declarada e avaliações de questionário. Os feedbacks registrados incluem falta de clareza na verificação de e-mail e informações próximas na tela de cadastro (`doc/testes-usuario/testes-usuario.md:16-52`). Não foram consultadas respostas individuais, formulários externos ou gravações para conferir esses resultados.

A lista de melhorias inclui indicação do limite de foto, estado durante processamento, envio de código, assunto do e-mail e espaçamento (`doc/testes-usuario/testes-usuario.md:56-66`). Essa seção reúne recomendações da equipe; sem associação por item à sessão e sem reobservação, não se deve atribuir toda recomendação diretamente a um participante ou tratá-la como defeito atual comprovado.

O histórico local mostra edições em 27 de novembro de 2026. Essa data é de commit, não uma data de execução das sessões, que o documento não informa. Também não há nesse arquivo identificação do commit testado, dispositivos, duração, caracterização dos participantes ou correspondência explícita com as issues.

## UT02. Relato de fluxo de passageiro na issue 320

O [comentário de resultado da issue 320](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/320#issuecomment-6691236906), publicado em 6 de novembro de 2026, descreve uma sessão datada de 4 de novembro. A tarefa original da issue é uma orientação para organizar testes, não seu resultado; a evidência de execução está no comentário.

O relato identifica um participante por código, declara conclusão de cadastro, login, perfil, inscrição e rotina, e informa tempos ativos excluindo carregamento. A inscrição em rota é descrita como a tarefa de maior dificuldade, com 5 min 15 s: hesitação para encontrar o ponto de entrada e tentativas para entender os seletores de rota e parada. Também registra recomendações de orientação e feedback de seleção.

Segundo o autor, a condução evitou indicar soluções de navegação, foram usados dados sintéticos para parte do cadastro e um e-mail válido para confirmação. O mesmo comentário informa que o questionário ainda não havia sido respondido no momento do relato. Isso limita o uso da sessão como evidência de satisfação autorrelatada. Os tempos são medições relatadas de uma sessão, não uma estimativa de desempenho da população ou da interface atual.

## UT03. Relato de cadastro na issue 343

O [comentário de resultado da issue 343](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/343#issuecomment-6798865550), publicado em 11 de novembro de 2026, descreve teste de 9 de novembro com um participante, em Safari num iPhone 11. O objetivo era observar cadastro e acesso às notificações.

Segundo o relato, o cadastro não foi concluído devido a erro 500; o teste de notificações foi impedido. Os responsáveis intervieram para mostrar o acesso ao cadastro. Foram registradas dificuldades para localizar esse acesso, perceber a mudança de etapa e seus campos e entender que o contato do responsável deveria ser de outra pessoa e era opcional.

A referência a uma divergência entre código e banco é o diagnóstico histórico do autor, não uma causa revalidada por esta pesquisa. O bloqueio e a intervenção limitam conclusões sobre autonomia e sucesso da tarefa. O fechamento da issue não muda o resultado descrito nem demonstra um reteste bem-sucedido.

## UT04. Encaminhamentos não equivalem a novos testes

A [issue 369](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/369) deriva explicitamente do teste da issue 320 e propõe evidência maior do acesso, orientação dos seletores e destaque de itens escolhidos. A [issue 382](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/382) deriva do relato da issue 343, mas distingue sugestões posteriores, como mostrar senha, e uma percepção de contraste feita fora daquele teste. Esses itens não podem ser contados como novas observações do participante.

A [issue 467](https://github.com/PI-InfoWeb-CNAT/2026-STAPI/issues/467) tem título de ajustes após testes, mas, na consulta, não tinha descrição ou comentários. Seu título e fechamento não comprovam quais testes ocorreram, o que foi corrigido ou se houve reteste. Não foi reconstruído o histórico de implementação dessas tarefas, pois o pedido é atualizar a base da pesquisa, sem corrigir o sistema.

## UT05. Limites e relação entre fontes

O documento versionado declara conclusão nas duas sessões descritas; o relato da issue 343 declara bloqueio do cadastro. Sem data e vínculo de sessão no documento, não é possível afirmar que se trata da mesma tentativa, de uma sessão posterior ou de registros diferentes. A divergência de resultado deve permanecer registrada; não é resolvida por presumir que a documentação mais recente substituiu o relato.

As sessões têm objetivos, intervenções e métodos relatados distintos. Não se deve somar participantes, combinar notas em média, transformar tempos em benchmark ou generalizar dificuldades a todos os públicos. Não foram identificados nesses registros idade dos participantes, cobertura de motoristas e administradores, pesquisa com prefeituras, avaliação específica dos guias de design, teste assistivo sistemático ou ligação inequívoca com o commit `e45efd6e`.

As datas de novembro precedem a revisão do aplicativo analisada. Os relatos são evidência histórica que deve ser comparada à evolução de cada fluxo antes de atribuir persistência de um problema ou eficácia de uma melhoria. O levantamento não fez essa validação posterior.

## Interpretações e implicações para a pesquisa visual

Os relatos históricos tornam descoberta de ações, percepção de etapa, instrução dos campos, contexto de paradas e ritmo entre informações temas apoiados em experiência documentada, além da leitura de código. Isso justifica investigá-los na etapa visual, sem decidir agora uma solução nem afirmar que as páginas apreciadas atualmente já resolveram essas dificuldades.

A existência de testes do aplicativo não comprova adesão ou facilidade de uso do STAPI Design por desenvolvedores e agentes. As lacunas de adoção descritas em DC e EV continuam específicas dos guias. Também não se deduz da idade esperada do público futuro que os testes registrados tenham incluído adolescentes.

## Questões em aberto

Quais sessões do documento correspondem às issues, em que versão cada tarefa ocorreu e quais mudanças foram retestadas? As notas e relatos disponíveis são suficientes para reconstruir essa correspondência sem acessar dados pessoais? Que tarefas e públicos ficaram sem avaliação? Essas lacunas estão reunidas em Q18 de [questões em aberto](open-questions.md).
