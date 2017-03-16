### Contexto
A "camada de persistência" está presente em todo e qualquer Sistema de Informação em Saúde (SIS). 
O HealthDB é uma proposta que visa "eliminar" o esforço de desenvolvimento dessa camada ([problema](https://github.com/kyriosdata/db/wiki/Problema)), em particular, no que diz respeito a informações clínicas modeladas por meio de arquétipos ([requisitos](https://github.com/kyriosdata/db/wiki/Requisitos)). Ou seja, além de reduzir os custos de desenvolvimento, essa proposta prepara o SIS em questão para a interoperabilidade semântica. Dito isso, a arquitetura de software visa definir como isso pode ser obtido. 

### Entregáveis
- Documentação da Arquitetura de Software do HealthDB (considerar padrões aplicáveis).
- Desenvolvimento de [prova de conceito](https://github.com/kyriosdata/db/wiki/Vers%C3%A3o-Zero) por meio da qual a arquitetura possa ser investigada além de análise "estática" e, possivelmente, orientar iniciativas posteriores. 

***

A arquitetura do HealthDB está organizada em visões:
- [Visão de camadas](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-de-camadas)
- [Visão de _tiers_](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-de-tiers)

***

***

### Visão de _tiers_
Os componentes do HealthDB podem ser executados, todos eles, em um único nó (computador), ou distribuídos em várias _tiers_: (a) _client tier_; (b) _server tier_ e (c) _back end tier_, conforme ilustrado abaixo. Observe que os componentes em execução em cada uma das _tiers_ são omitidos nessa figura.

![hdb-tiers](https://cloud.githubusercontent.com/assets/1735792/22519401/43ab18fe-e897-11e6-9b67-4659e5101cf0.png)

***
 
### Links relevantes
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