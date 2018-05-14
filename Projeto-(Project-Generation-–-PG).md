O objetivo da fase Projeto é transformar o modelo SOA em um projeto JAVA. Este projeto tem o esqueleto dos serviços, os participantes, e interfaces de serviços definidos no diagrama anterior, em código JAVA.

Nesta fase é possível verificar se as assinaturas dos métodos, os parâmetros e os tipos de retornos foram gerados de acordo com o esperado. Também é permitido ao analista de sistemas completar os métodos com o comportamento esperado tendo como base os requisitos funcionais do sistema, fornecidos pelo analista de requisitos. A figura 1 ilustra as tarefas executadas na fase Projeto.

![figura11](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura11.png)

A primeira tarefa desta fase consiste em criar um Projeto EMF, no Eclipse, a partir do Diagrama de Classe.

Um projeto EMF é um framework para modelagem e geração de código que constrói ferramentas e outras aplicações a partir de um modelo estruturado. A partir de uma especificação de modelo, descrita em XMI, o EMF provê as ferramentas e um ambiente de execução que apoia a produção de classes JAVA para o modelo.

![figura12](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura12.png)

O artefato genmodel, produzido durante a criação do projeto EMF, contém detalhes que são específicos à Plataforma Eclipse e à linguagem JAVA sendo considerado um modelo específico de plataforma. O genmodel é usado para geração de código JAVA. A figura acima mostra o XMI do arquivo genmodel gerado através da importação do Diagrama de Classes.

A figura abaixo mostra um trecho do código JAVA, gerado a partir do genmodel.

![figura13](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura13.png)