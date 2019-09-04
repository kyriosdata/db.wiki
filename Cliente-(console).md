Cliente (_console_) é uma aplicação que faz parte da [Client layer](Client-layer).

Um SGBD pode ser executado em ambiente no qual o acesso deve ocorrer por meio de um _prompt_ ou _shell_. Nesses casos, a interação deve ocorrer por meio de interface de linha de comandos. A interação com um SGBD, convém destacar, exige "rica" interação que não é adequada apenas via fornecimento de _flags_, mas também pela interação por meio de linguagem de comandos própria.

#### Objetivo
- Implementação console do [cliente](https://github.com/kyriosdata/db/wiki/CAD-(cliente)) do HealthDB.
- Definição da "linguagem" de interação com o HealthDB via linha de comandos: (a) inclui comandos; (b) ajuda para os comandos e (c) modelos de respostas.
- Identificar estratégia de implementação de interação via linha de comandos em Java. Inclui eventual seleção de biblioteca ou ferramenta disponível. 
- Implementação de aplicativo que interage com o usuário via linha de comandos em conformidade com o modelo de interação planejado para o HealthDB, para acesso aos serviços oferecidos pelo HealthDB por meio da [API](https://github.com/kyriosdata/db/wiki/HealthDB-API-(Java)) definida para tal.

#### Visão
Após iniciado, o cliente console aguarda por comandos na linha de comandos, conforme ilustrado abaixo.

````
$> hdb
HealthDB console interface (1.0.0.0)
Copyright (c) 2017 by UFG

hdb> 
````

### Links relevantes
- [Spring Shell](http://projects.spring.io/spring-shell/) ([tutorial](https://medium.com/agency04/developing-cli-application-with-spring-shell-part-1-807cd3a32461))
- [Clamshell](https://github.com/vladimirvivien/clamshell-cli)
- [CLI Toolkit](http://alexis.royer.free.fr/CLI/)
- [Commons CLI](http://commons.apache.org/proper/commons-cli/)
- [JLine](https://github.com/jline/jline3)
- [cli](https://github.com/martin-magakian/cli-java-prototype)