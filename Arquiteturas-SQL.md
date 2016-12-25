### Análise de arquiteturas de SGBDs Relacionais
A definição da Arquitetura de Software do HealthDB deve ser estabelecida com base nos requisitos estabelecidos para esse SGBD. Contudo, SGBDs são ferramentas de "longa" existência e cujas experiências e aprendizados anteriores não podem ser ignorados. O presente projeto visa _analisar_ a arquitetura de software de cinco SGBDs:

- Educacional
 - [SimpleDB](http://www.cs.bc.edu/~sciore/simpledb/intro.html) (uso educacional)
 - [RedBase] (http://cs.stanford.edu/people/widom/cs346/project.html)
- [SQLite](https://sqlite.org/)
- [Realm](https://realm.io/) (visto como substituto do SQLite) (ambos open-source) [fontes](https://github.com/realm)
- [HSQLDB](http://hsqldb.org/)
- [H2](http://www.h2database.com/)
- [Derby](http://db.apache.org/derby/derby_comm.html)

O objetivo é que essa análise sirva como um insumo relevante para a definição da arquitetura de software do HealthDB. 

#### Entregáveis
- Levantamento das arquiteturas dos SGBDs (citados acima).
- Considerações (análises) das arquitetura com base em requisitos considerados relevantes para o HealthDB.