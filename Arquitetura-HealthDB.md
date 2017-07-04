A arquitetura do HealthDB está organizada em visões:
- [Visão de camadas](https://github.com/kyriosdata/db/wiki/Vis%C3%A3o-de-camadas) - Define os principais módulos e a organização deles em camadas.
- [Visão de _tiers_](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-de-tiers)

***

### Visão de _tiers_
Espera-se que o HealthDB possa ser utilizado em qualquer um dos cenários exibidos na figura abaixo. Um Sistema de Informação em Saúde (SIS) executado em um notebook ilustra o primeiro dos cenários. No segundo cenário é contemplado o uso por vários usuários, cada um deles executando possivelmente sua própria instância do SIS, em seu próprio computador, com acesso ao HealthDB em execução na _Server Tier_. Nesse caso, o HealthDB em execução na _Server Tier_ atende múltiplas requisições, possivelmente simultâneas, oriundas de uma ou mais instâncias de um ou mais sistemas de informação em saúde.  Por fim, o terceiro cenário visa contemplar a possibilidade dos dados serem armazenados na _Data Tier_, distinta da _Business Tier_. Nesse caso um serviço de armazenamento distribuído pode ser utilizado para o armazenamento na _Data Tier_, possivelmente contemplando escalabilidade horizontal do volume dos dados.

![image](https://user-images.githubusercontent.com/1735792/27832582-8e2c955c-60a5-11e7-9e98-6274692a5d33.png)

***
 
### Links relevantes
- [Architectural flaws](https://dzone.com/articles/architectural-flaws-the-enemy-of-software-security?edition=286954&utm_source=Spotlight&utm_medium=email&utm_campaign=security%202017-03-31)
- Documentação da arquitetura [(Documenting Architecture Decisions)](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions) [(exemplos)](https://github.com/npryce/adr-tools/tree/master/doc/adr)
- [Transação](http://narayana.io/)
- [Transação key/value](http://infinispan.org/)
- Livros clássicos de SGBD possuem apresentação, breve, mas explícita para documentar a arquitetura de software.
- [Architecture of a Database System](http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf)
- [Comentários](https://blog.acolyer.org/2015/01/20/architecture-of-a-database-system/) sobre texto acima.
- [Layered architecture](https://msdn.microsoft.com/en-us/library/ee658109.aspx) base para as camadas acima.
- [Evaluating Model-Driven Development for large-scale EHRs through the openEHR approach](http://www-sciencedirect-com.ez49.periodicos.capes.gov.br/science/article/pii/S1386505616300247)
- [Evaluation of software maintainability with openEHR – a comparison of architectures](http://www-sciencedirect-com.ez49.periodicos.capes.gov.br/science/article/pii/S1386505614001415)
- [Evolutionary architecture](https://www.thoughtworks.com/insights/blog/microservices-evolutionary-architecture) aplica-se nesse caso?
- [Calcite](http://calcite.apache.org/) oferece uma organização que pode ser empregada de forma semelhante para AQL.
- [ServiceLoader](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html) é uma alternativa para OSGi, caso interfaces sejam definidas e implementações de módulos dominem aspectos da arquitetura, o que parece razoável, tendo em vista a possibilidade da participação de estudantes com implementações distintas.
- [Modelo](http://jcsites.juniata.edu/faculty/rhodes/dbms/dbarch.htm) de arquitetura.
- [Patterns of Modular Architecture](https://dzone.com/refcardz/patterns-modular-architecture)