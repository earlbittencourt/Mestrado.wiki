O objetivo principal da fase Preparação é transformar o modelo de processo de negócio  BPMN em um Diagrama de Atividades. A figura abaixo ilustra as tarefas executadas na nesta fase.

![figura3](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura3.png)

A primeira tarefa dessa fase é “Verificar o estado do processo”, a qual orienta o analista de negócio a verificar o estado da modelagem do processo a ser utilizado. Nesta etapa dois cenários são relevantes: (i) o processo está mapeado; (ii) processo ainda não se encontra mapeado. Caso ocorra o cenário (ii), é necessário realizar a modelagem do processo de negócio AS-IS.

Para o cenário (i), cabe ao analista de negócio decidir se utiliza o processo AS-IS ou se utiliza o processo TO-BE. Caso o processo TO-BE seja utilizado é necessário que ele seja modelado previamente. O processo DERIVA recomenda que a modelagem seja efetuada dentro do ambiente do Eclipse, mas ela pode ser realizada com ferramentas externas.

Caso opte por realizar a modelagem do processo em uma ferramenta de modelagem externa, o analista deverá exportar o modelo e importá-lo no ambiente Eclipse. Será necessário verificar a integridade do modelo importado e realizar adequações, caso precise.

A tarefa “Validar modelo” orienta o analista na atividade de validação do modelo e deverá ser executada sempre que o processo de negócio tenha sido modelado fora do ambiente Eclipse. 

![figura4](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura4.png)

Por fim, é aplicado sobre o processo de negócio a transformação BPMN2DA para transformar o modelo BPNN em um Diagrama de Atividades da UML. A tarefa “Executar a transformação BPMN2DA.qvt” orienta o analista a realizar essa transformação. A figura acima mostra um exemplo de um processo de negócio e do Diagrama de Atividades gerado após a execução da transformação [BPMN2DA.qvto](https://github.com/earlbittencourt/Processo-DERIVA/blob/master/Mestrado/transforms/BPMND2_2_DA_Transformation.qvto).

Do lado esquerdo da figura acima é apresentado um exemplo de um processo de negócio, em BPMN, que apresenta um cenário que trata do processo utilizado pela secretária de um Hospital Público para acessar o histórico médico de um paciente, no Registro Central de Saúde, antes de uma cirurgia. Este processo é utilizado como modelo de entrada da transformação e do lado direito é apresentado um exemplo de Diagrama de Atividades, gerado como saída da transformação.

As setas pontilhadas indicam quais elementos do modelo de entrada geram elementos no modelo de saída. A piscina Hospital Público no BPMN deu origem a partição Hospital Público no Diagrama de Atividades.