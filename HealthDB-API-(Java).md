### Descrição

Um SGBD oferece seus serviços por meio de uma API (Application Programming Interface). Um cliente em execução em dado processo usa essa API para requisitar a realização de operações pelo HealthDB executado em outro processo. Essa comunicação é várias ordens de grandeza "mais lenta" que acesso à memória RAM, por exemplo, o que significa que seu desempenho tem impacto direto na percepção de latência na perspectiva do cliente.

### Objetivo

O presente projeto visa definir e desenvolver uma API nativa do HealthDB, à semelhança de outros SGBDs, por meio da qual requisições são enviadas, assim como as respostas produzidas por tais requisições são transferidas de volta para o cliente de forma "eficiente". 

### Requisitos
- Múltiplas conexões simultaneamente.
- Cada cliente pode criar uma única conexão por vez com o HealthDB.
- Cada conexão pode ser reutilizada de forma concorrente pelo Cliente.
- Cliente pode fechar uma conexão e abrir uma outra.
- Definir de forma exaustiva e detalhada as mensagens trocadas entre cliente e HealthDB.
- Interação deve ser ilustrada por meio de vários exemplos.

### Entregáveis
- Definição da HealthDB API
- Implementação da HealthDB API (lado servidor)
- Implementação da HealthDB API (cliente)

![image](https://cloud.githubusercontent.com/assets/1735792/18794399/bd0cba04-8195-11e6-8763-f9afac71919d.png)

### Links relevantes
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