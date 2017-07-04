#### Contexto
A _storage engine_ empregada pelo HealthDB não é predefinida, de fato, pode ser "substituída", desde que implemente as funcionalidades definidas pelo _Storage Engine Connector_. Esse conector, portanto, reúne um conjunto de serviços exigidos pelo HealthDB e cuja implementação pode variar. 

#### Contexto
Clientes do HealthDB requisitam requisições, em boa parte dos casos, por meio de consultas AQL. O compilador de AQL realiza várias operações e, ao final, gera "código" executável correspondente à consulta em questão. Esse "código" é definido aqui por meio de funções, em linguagem própria, aqui chamada de linguagem de máquina do HealthDB. Essa HealthDB Virtual Machine (HVM) não exige uma implementação específica da _Storage Engine_, o que admite o uso de um SGBD Relacional, NoSQL ou outra ferramenta como _Storage Engine_. 

#### Objetivo
Definir a "linguagem de máquina do HealthDB", uma linguagem "executável" cuja execução cabe ao componente _Storage Engine_, possivelmente por meio de um adaptador responsável por eventuais "conversões".

#### Requisitos
- Parsing "trivial".
- Conversão binária para texto, fornecido abaixo, trivial.

#### Funções
- ``scan <what> <criteria> <do>``
- ``create <archetype>``
- ``store <x> as <id>``
- ``select block <id>``
- ``ehr <id>`` (seleciona o EHR identificado)
- `` archetype <id>`` (seleciona o arquétipo identificado)
- ``criteria <criterio>``