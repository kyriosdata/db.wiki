#### Módulos

O HealthDB oferece seus serviços por meio de uma API (_Application Programming Interface_). Essa API é o único meio de conexão com o HealthDB. Uma opção detalhada para essa API é a proposta [openEHR EHR REST API](http://openehr.org/releases/ITS/latest/ehr_restapi.html). 

Conforme ilustrado no diagrama abaixo, um Cliente (Java) faz uso da interface _HealthDB API_ (versão Java), independente da implementação _HealthDB API Client_ (versão Java). O diagrama ainda inclui os principais instrumentos empregados pelo Cliente para interação com o HealthDB, _Work_ e _ResultSet_, respectivamente, a classe que representa um trabalho a ser requisitado ao HealthDB e a resposta recebida para a requisição.

![hdb-client-api-modules](https://cloud.githubusercontent.com/assets/1735792/22630102/93d314da-ebda-11e6-9b07-95aa5317908b.png)

Não é obrigatório o uso de Java para acesso ao HealthDB. Oferecer acesso por meio de outra linguagem é oferecer uma implementação do protocolo de interação, na linguagem desejada, conforme o diagrama abaixo ilustra. Isso significa a interface _HealthDB API_ e a correspondente implementação _HealthDB API Client_. Observe que o _HealthDB API Server_ não se altera. Facilitar o uso do HealthDB por clientes em várias linguagens de programação, de forma nativa, significa definir um protocolo que "facilite" a correspondente implementação. 

![hdb-client-api-general](https://cloud.githubusercontent.com/assets/1735792/22630126/0687140e-ebdb-11e6-89d9-6a6ccd35af01.png)

Um cliente (software) em execução em dado processo usa essa API para requisitar a realização de operações pelo HealthDB, executado em processo distinto, não necessariamente no mesmo computador, de fato, possivelmente localizado em outro continente. 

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

#### Links relevantes para Java
- [Socket Programming in Java](http://www.javaworld.com/article/2853780/core-java/socket-programming-for-scalable-systems.html)
- [Outra explanação](http://crunchify.com/java-nio-non-blocking-io-with-server-client-example-java-nio-bytebuffer-and-channels-selector-java-nio-vs-io/)
- [Examples Socket](http://cs.lmu.edu/~ray/notes/javanetexamples/)
- [RockSaw](https://www.savarese.com/software/rocksaw/)
- [QuickServer](http://www.quickserver.org/)
- [CoralReactor](http://www.coralblocks.com/index.php/category/coralreactor/) fastest library
- Analisar estratégias empregadas em cenários semelhantes ([EventStore](https://github.com/EventStore/EventStore)).
- [Netty](http://netty.io/)
- [Spray](http://spray.io/)
- [Grizzly](https://grizzly.java.net/)
- [Vert.x](http://vertx.io/)
- [Mina](https://mina.apache.org/)
- [Apache Commons Net](http://commons.apache.org/proper/commons-net/)
- [Apache](http://hc.apache.org/)
- [JSocket](https://github.com/czifro-tech/jsocket)
- [Socket Client](https://github.com/socketio/socket.io-client-java)
- O que as estratégias como [Falcor](http://netflix.github.io/falcor/) e [GraphQL](http://graphql.org/) (veja imagem abaixo) podem fazer pelo cliente para execução de consultas AQL?
- [Falcor](http://netflix.github.io/falcor/)
- [GraphQL](http://graphql.org/)

![image](https://cloud.githubusercontent.com/assets/1735792/19311280/0ba232f2-9064-11e6-83f6-3176d8ff3d20.png)