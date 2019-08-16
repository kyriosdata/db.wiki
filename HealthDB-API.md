O HealthDB oferece seus serviços por meio de uma API (_Application Programming Interface_). Essa API é o único meio de conexão com o HealthDB. Ou seja, a interação entre Cliente (software) e HealthDB está definida na HealthDB API. Em geral, um cliente, em execução em dado processo, usa essa API para requisitar a realização de operações pelo HealthDB, executado em processo distinto, possivelmente em outro computador de uma rede. 

A HealthDB API, essencialmente, permite que um Cliente se identifique e estabeleça uma conexão com o HealthDB, caso devidamente autorizado o acesso a uma determinada base de dados e, uma vez criada a conexão, possa submeter requisições em AQL e receber, como resposta, os dados requisitados. 

Conforme ilustrado no diagrama abaixo, um Cliente (Java) faz uso da interface _HealthDB API_ (versão Java), independente da implementação HealthDB Driver (versão Java). O diagrama ainda inclui os principais instrumentos empregados pelo Cliente para interação com o HealthDB, a classe _Work_, que representa um trabalho a ser submetido para execução pelo HealthDB, e a classe _ResultSet_, cuja instância recebida oferece acesso aos dados propriamente ditos correspondentes à requisição submetida. 

![hdb-client-api-modules](https://cloud.githubusercontent.com/assets/1735792/22630102/93d314da-ebda-11e6-9b07-95aa5317908b.png)

**Não é obrigatório o uso de Java para acesso ao HealthDB**. Oferecer acesso por meio de outra linguagem é oferecer uma implementação do protocolo de interação, na linguagem desejada, conforme o diagrama abaixo ilustra. Isso significa a interface _HealthDB API_ e a correspondente implementação _HealthDB Driver_. Observe que o _HealthDB API Server_ não se altera. 

Facilitar o uso do HealthDB por clientes em várias linguagens de programação, de forma nativa, significa definir um protocolo que "facilite" a correspondente implementação. 

![hdb-client-api-general](https://cloud.githubusercontent.com/assets/1735792/22630126/0687140e-ebdb-11e6-89d9-6a6ccd35af01.png)

#### Design da HealthDB API
A _HealthDB API_ pode se beneficiar, para sua definição, de APIs como [JDBC](https://www.oracle.com/technetwork/java/overview-141217.html), por exemplo, assim como se inspirar nos recursos oferecidos pela [EHR API](https://specifications.openehr.org/releases/ITS-REST/latest/ehr.html).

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
