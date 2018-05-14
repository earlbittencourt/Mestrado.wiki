O objetivo principal da fase Derivação é realizar a derivação dos serviços candidatos, a partir do Diagrama de Atividades. A arquitetura SOA resultante dessa derivação é apresentada sob a forma de um Diagrama de Classes. A figura abaixo ilustra as tarefas executadas na fase de derivação.

![figura8](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura8.png)

A primeira tarefa desta fase, “Executar a transformação DA2DC.qvt”, consiste na execução da regra de transformação [DA2DC.qvt](https://github.com/earlbittencourt/Processo-DERIVA/blob/master/Mestrado/transforms/DA_2_DC_Transformation.qvto). Essa tarefa possui três artefatos de entrada: o XMI do Diagrama de Atividades, a regra de transformação DA2DC.qvt e o metamodelo da UML. O resultado desta tarefa é o XMI do diagrama de classes com semântica do SOA.

O Diagrama de Classes gerado retrata a camada de serviços e encontra-se no limiar entre o modelo independente de plataforma e o modelo dependente. A figura abaixo mostra um exemplo de um Diagrama de Atividades e do Diagrama de Classes gerado após a execução da transformação DA2DC.qvt.

![figura9](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura9.png)

Neste exemplo podemos observar que as Partições do Diagrama de Atividades foram mapeadas para Participantes (representados aqui através de classes).