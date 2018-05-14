A fase SRM tem como objetivo detalhar as atividades do Diagrama de Atividades acrescentando os requisitos funcionais do sistema que apoiam o processo. A figura abaixo mostra as tarefas que compõem essa fase.
 
![figura5](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura5.png)
 
Esta fase é iniciada com a importação do XMI do Diagrama de Atividades, gerado na fase anterior. A tarefa “Importar o XMI do Diagrama de Atividades” tem como objetivo gerar um Diagrama de Atividades a partir de um XMI para que possa ser visualmente manipulado pelo Analista de Sistemas. Durante a execução da tarefa “Detalhar Atividades”, o analista deve quebrar as atividades do diagrama em subatividades e/ou passos, reduzindo assim o nível de abstração do processo. 
 
Embora o Diagrama de Atividades, produto da primeira transformação, pertença à camada de sistemas, ele apresenta um nível elevado de abstração – equivalente ao projeto arquitetural de alto nível, isto é, sem restrições de plataforma. Contudo, a mudança de contexto permite decompor as atividades a um nível que não é possível com a notação BPMN. 
 
O Diagrama de Atividades representa o processo de negócio expresso por uma sequência de atividades. Expressar o modelo de negócio em atividades, por si só, já traz algumas vantagens em relação ao BPMN:
 
1. O analista de sistemas tem mais domínio sobre a notação UML do que a notação BPMN, pois a UML é amplamente utilizada nas organizações;
2. A notação UML é uma linguagem padrão utilizada para descrever a estrutura de projetos de software, e desta maneira permite a inclusão de informações relevantes no desenvolvimento do sistema, que estão fora do escopo da modelagem de processos com BPMN;
3. A apresentação em Diagrama de Atividades remove do modelo itens desnecessários, simplificando a notação e facilitando a modelagem dos requisitos de sistema.

O detalhamento das atividades é realizado a partir da especificação dos requisitos do sistema. O processo DERIVA recomenda o levantamento de requisitos com base no processo de negócio modelado na fase anterior. Estes requisitos serão utilizados para detalhar, a nível de sistema, o funcionamento das atividades. 
 
![figura6](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura6.png)

Por exemplo, no Diagrama de Atividades da figura acima (B), considere as atividades “Solicitar Trancamento” e “Verificar Solicitação”, que foram derivadas diretamente do processo de negócio da figura acima (A). Nesse caso, devido a alta granularidade da atividade, não é possível saber quantos serviços são utilizados pelo Sistema para que a atividade de negócio “Solicitar Trancamento” seja concluída. O mesmo se aplica para a atividade “Verificar Solicitação”, a qual poderá trocar mais mensagem internamente ou com outros papéis para concluir a tarefa de negócio “Verificar Solicitação”.

Desta forma, esta modelagem retrata bem a colaboração ao nível de negócio, mas não é suficiente para retratar a troca de mensagens dos serviços ou mesmo a totalidade das atividades envolvidas no nível do sistema. Para tanto, um conhecimento especializado se faz necessário. Desta forma, é possível expandir este relacionamento de forma a explicitar as trocas de mensagens e atividades executadas ao nível do sistema. Isto pode ser visualizado na figura abaixo.

![figura7](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura7.png)

Os requisitos, que direcionam o detalhamento das atividades de negócio, são levantados durante a fase de identificação dos requisitos e podem estar presentes sob a forma de um Documento de Visão do Sistema, Casos de Uso e etc. A tarefa “Detalhar Atividades”, pode ser executada em paralelo com o levantamento de requisitos podendo ser executada a medida em que a especificação do sistema vai amadurecendo.

O objetivo é produzir um Diagrama de Atividades com um nível de abstração mais próximo possível de um modelo específico de plataforma, mas que se mantenha independente de plataforma. O diagrama modificado é então inspecionado com o objetivo de corrigir quaisquer erros que possam ter sido inseridos durante a modelagem dos requisitos, com o intuito de preservar a semântica do Diagrama de Atividades.