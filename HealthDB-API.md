A _HealthDB API_ faz parte da [Client layer](Client-layer). O HealthDB oferece seus serviços por meio de uma API (_Application Programming Interface_). Essa API é o único meio de conexão com o HealthDB. Ou seja, a interação entre Cliente (software) e HealthDB está definida na HealthDB API. Em geral, um cliente, em execução em dado processo, usa essa API para requisitar a realização de operações pelo HealthDB, executado em processo distinto, possivelmente em outro computador acessível por uma rede. 

A HealthDB API, essencialmente, permite que um Cliente se identifique, estabeleça uma conexão com o HealthDB caso devidamente autorizado e, uma vez criada a conexão, possa submeter requisições em AQL e receber, como resposta, os dados requisitados. 

#### Ilustração 

Conforme o diagrama abaixo, um Cliente faz uso da interface _HealthDB API_, independente da implementação _HealthDB Driver_ que, de fato, juntamente com o _HealthDB API Server_, implementa o protocolo de comunicação com o HealthDB.

![hdb-client-api-general](https://cloud.githubusercontent.com/assets/1735792/22630126/0687140e-ebdb-11e6-89d9-6a6ccd35af01.png)

#### Design da HealthDB API
A _HealthDB API_ pode se beneficiar, para sua definição, de APIs como [JDBC](https://www.oracle.com/technetwork/java/overview-141217.html), por exemplo, assim como se inspirar nos recursos oferecidos pela [EHR API](https://specifications.openehr.org/releases/ITS-REST/latest/ehr.html). 

O uso de JDBC pode é atrativo para desenvolvedores Java que já escrevem código para interagir com bancos relacionais.
Em tempo, existem várias implementações de JDBC que interagem com ferramentas que não são bancos relacionais, por exemplo [Datadotworld](https://github.com/datadotworld/dw-jdbc), [Neo4j](https://github.com/neo4j-contrib/neo4j-jdbc), [Lucene](https://github.com/bbejeck/nosql-jdbc-driver) e [JDBC for Mongo](https://github.com/erh/mongo-jdbc), dentre outras.

O desafio aqui é oferecer um mapeamento "limpo" entre dados em conformidade com arquétipos (árvore) e tabelas. Um bom ponto de partida é o artigo _SQL Abstraction for NoSQL Databases_ ([Cdata](https://www.cdata.com/resources/sqltonosql/)), além do livro _Bridging Relational and NoSQL Databases_ ([Amazon](https://www.amazon.com/Bridging-Relational-Databases-Advances-Management/dp/1522533850)).

#### Componentes

Os componentes relevantes para a interação com o HealthDB são exibidos no diagrama abaixo, no qual vários clientes distintos, por meio da HealthDB API, tem acesso ao _driver_ que, por sua vez, transfere a intenção do cliente para o HealthDB, recebida no outro extremo pelo _HealthDB API Server_. 

![hdb-client-api-components](https://cloud.githubusercontent.com/assets/1735792/22630049/7eb6f982-ebd9-11e6-9a2f-62fecb0661eb.png)

#### Requisitos
- Considerar terminologia e recursos de [integração](http://www.enterpriseintegrationpatterns.com/patterns/messaging/) possivelmente relevantes nesse contexto.
- Desempenho.
- Segurança.
- Múltiplas conexões simultaneamente.
- Cada cliente pode criar uma única conexão por vez com o HealthDB.
- Cada conexão pode ser reutilizada de forma concorrente pelo Cliente.
- Cliente pode fechar uma conexão e abrir uma outra.
- Definir de forma exaustiva e detalhada as mensagens trocadas entre cliente e HealthDB.
- Interação deve ser ilustrada por meio de vários exemplos.
- Implementações devem ser disponibilizadas em: Java; JavaScript; C; C# e Swift.

#### Entregáveis
- Definição da HealthDB API
- Implementação da HealthDB API: hdbapi-client e hdbapi-server, respectivamente o componente empregado pelo cliente e pelo servidor.

![image](https://cloud.githubusercontent.com/assets/1735792/18794399/bd0cba04-8195-11e6-8763-f9afac71919d.png)

#### Links relevantes para JavaScript
- [asm.js](http://asmjs.org/)
- [Socket.io](http://socket.io)
- [WebAssembly](https://github.com/kyriosdata/db/wiki/WebAssembly)
