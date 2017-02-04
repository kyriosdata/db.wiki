#### Contexto
Várias operações são executadas de forma concorrente no HealthDB, em particular, para explorar a capacidade do hardware existente e, dessa forma, entregar mais trabalho por uma mesma unidade de tempo. Esse trabalho é chamado no HealthDB de _work_. Pode ser uma consulta, uma importação de dados ou, de fato, qualquer requisição enviada pelo cliente. A gerência desse conjunto de requisições, muitas vezes executadas concorrentemente, em pequena janela de tempo, cabe ao _Work Manager_.

#### Objetivo
Definir e implementar o _Work Manager_. Por definição entenda a escolha do modelo de execução das requisições. Por exemplo, pode ser empregado um processo por requisição (possivelmente aguardando em um _pool_ para entrarem em ação), ou um _thread_ por requisição (também em um _pool_), ou ainda uma implementação "mais leve", usando o que é conhecido por _lightweight thread_. Dado o significativo esforço realizado pelo HealthDB e a busca por eficiência, uma análise criteriosa é esperada.
Por exemplo, alguns [experimentos](http://vlkan.com/blog/post/2014/09/01/java-fiber-test/) sugerem que Quasar Fiber é uma alternativa mais eficiente para _threads_ em Java, pelo menos para o tipo de tarefa executada pelo experimento.

#### Qual a melhor linguagem de programação para desenvolver o HealthDB?
- Quais seriam os critérios?
- [Earlang](https://www.erlang.org/)
- [Go](https://golang.org/)
- [Lua](http://lua.org)

#### Links relevantes
- [Quasar](http://docs.paralleluniverse.co/quasar/)
- [Kilim](http://www.malhar.net/sriram/kilim/)
- [XNIO](http://xnio.jboss.org/)
- [Blog a](http://blog.paralleluniverse.co/2013/10/16/spaceships2/)
- [Entenda o problema](https://www.quora.com/How-lightweight-are-Java-threads)
- [PicoThreads](https://www.researchgate.net/publication/2453743_PicoThreads_Lightweight_Threads_in_Java)