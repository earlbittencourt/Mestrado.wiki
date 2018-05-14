# Processo DERIVA

O processo DERIVA é baseado na abordagem MDD e realiza a derivação de serviços candidatos, a partir de processos de negócio, através de uma cadeia (semi) automática de transformações, onde os modelos de processos são transformados em modelos menos abstratos até alcançar a geração de código do serviço. 

O ciclo de vida do processo DERIVA compreende cinco fases, descritas a seguir:

1. [Preparação (Business Layer to System Layer – BL2SL)](https://github.com/earlbittencourt/Mestrado/wiki/Prepara%C3%A7%C3%A3o-(Business-Layer-to-System-Layer-%E2%80%93-BL2SL)), fase em que ocorre a transformação do diagrama BPMN em um Diagrama de Atividades UML;
2. [Especificação (System Requirement Modeling – SRM)](https://github.com/earlbittencourt/Mestrado/wiki/Especifica%C3%A7%C3%A3o-(System-Requirement-Modeling-%E2%80%93-SRM)), etapa onde é realizado o detalhamento do diagrama de atividades com possível adição de requisitos funcionais do sistema; 
3. [Derivação (Service Derivation – SD)](https://github.com/earlbittencourt/Mestrado/wiki/Deriva%C3%A7%C3%A3o-(Service-Derivation-%E2%80%93-SD)), que é a fase em que ocorre a geração da SOA através da transformação do Diagrama de Atividades;
4. [Inspeção (SOA Model Inspection – SoaMI)](https://github.com/earlbittencourt/Mestrado/wiki/Inspe%C3%A7%C3%A3o-(SOA-Model-Inspection-%E2%80%93-SoaMI)), ponto onde é realizada a inspeção dos serviços candidatos que foram derivados na fase anterior;
5. [Projeto (Project Generation – PG)](https://github.com/earlbittencourt/Mestrado/wiki/Projeto-(Project-Generation-%E2%80%93-PG)), etapa em que a geração de um projeto em JAVA ocorre a partir do modelo SOA transformado. 

Neste processo são considerados três níveis de abstração: a camada de negócio, o modelo arquitetural e a implementação. A camada de negocio compreende a fase BL2SL, o modelo arquitetural compreende as fases SRM, SD e SOAMI e a implementação compreende a fase PG. 

 ![Figura 1](https://github.com/earlbittencourt/Mestrado/blob/master/Cap3/figura1.png)
 
A passagem de um nível de abstração para o outro é apoiada por duas transformações: (i) BPMN2DA.qvt (BPMN to Activity Diagram) que transforma modelo de processo de negócio em um Diagrama de Atividades, e (ii) DA2DC.qvt (Activity Diagram to Class Diagram) que transforma o diagrama de atividades em um diagrama de classe com a semântica de SOA. Ambas as regras estão definidas no processo DERIVA.

As transformações do nosso processo são baseadas em heurística que serviram de base para a codificação dos mapeamentos que compõem as regras BPMN2DA e DA2DC. Uma heurística pode ser entendida como um conjunto de regras e/ou padrões de comportamentos observáveis usados para identificar relações entre elementos de metamodelos diferentes. Uma ou mais heurísticas podem ser usadas para descrever uma regra de mapeamento. Uma regra de mapeamento pode ser entendida como a descrição do mapeamento entre os elementos de metamodelos diferentes. Essas regras são usadas para a codificação das regras de transformação M2M.

Para realizar as transformações da fase BL2SL para a fase SD foram estabelecidos dois grupos de heurísticas: o primeiro para identificação de atividades a partir de um processo de negócio em BPMN, e o segundo para identificação de serviços candidatos a partir do diagrama de atividades da UML.

A cadeia de transformação semi-automatiza o processo DERIVA através de um conjunto de três transformações que geram modelos com diferentes níveis de abstração, desde o modelo de sistema até a geração do código fonte.

O diagrama BPMN serve de entrada para a fase BL2SL, a qual é responsável pela transformação do modelo de negócio em um modelo de sistema representado através do Diagrama de Atividades (DA). Essa fase facilita o reuso dos processos gerenciais já existentes na organização.

O Diagrama de Atividades produzido pela fase BL2SL é consumido nas fases SEM e SD, as quais são responsáveis por detalhar as atividades do DA e transformá-lo em um Diagrama de Classe (DC) com semântica de SOA. O DC obtido será consumido pelas fases SOAMI e PG para gerar o código dos serviços derivados.

O ambiente de desenvolvimento, apresentado na base da figura acima, integra as ferramentas de modelagem e engenhos de transformações no ambiente Eclipse. Este ambiente utiliza apenas ferramentas livres que podem ser substituídas por outras de mesmo fim. Por exemplo, embora o ambiente Eclipse possibilite a criação de diagramas BPMN também é possível modelar este diagrama em outra ferramenta de modelagem (ex. Bizagi) para posteriormente reutilizá-lo no processo DERIVA. Entretanto é necessário observar a compatibilidade entre os arquivos XMI gerados pelas diversas ferramentas disponíveis no mercado. Frequentemente a falta de padronização na exportação do XMI dos diagramas – BPMN e UML – dificulta a utilização de ferramentas diferentes, motivo pelo qual o processo DERIVA foi especificado inteiramente no ambiente Eclipse.

O processo pode, ainda, ser estendido através da introdução de regras de transformação mais detalhadas ou específicas para um subdomínio mais restrito.