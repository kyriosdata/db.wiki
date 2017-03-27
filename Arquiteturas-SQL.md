### Contexto
Sistemas de Gerenciamento de Bancos de Dados (SGBDs) são ferramentas de longa existência e cujas experiências e aprendizados anteriores são relevantes para qualquer iniciativa de melhoria ou mesmo para a proposta de sistema similar. 

### Objetivo
Produzir insumos para a definição da arquitetura de software do HealthDB. 

### Metodologia
- Identificar SGBDs relacionais "relevantes". Critérios: (a) software livre (_open source_) e (b) disponibilidade de informação detalhada.

- Identificar, das informações disponíveis, o que é apresentado como arquitetura de cada um dos SGBDs identificados no passo anterior. 

- Analisar a arquitetura dos SGBDs identificados (na atividade anterior). A análise de cada SGBD deverá evidenciar algumas das decisões de projeto (_software design_) adotadas pelo SGBD, em particular, aquelas de "maior impacto". Um SGBD é formado, possivelmente, por milhares de decisões de projeto e, em consequência, identificar com precisão o que será observado em cada SGBD para a análise faz parte do presente trabalho. Uma lista de tópicos relevantes pode ser obtida [aqui](http://csta.villanova.edu/CITIDEL/bitstream/10117/8483/1/ArchitectureOfDatabaseSystem.pdf). A análise deverá produzir uma tabela onde as linhas são os SGBDs analisados e as colunas as "questões relevantes". Cada célula indica como o SGBD resolve ou decidiu tratar a questão relevante.

### Lista preliminar de SGBDs
Alguns SGBDs são identificados abaixo, em particular são _open source_, o que assegura acesso ao código correspondente. À medida que os critérios de identificação forem elaborados, a lista abaixo poderá ser modificada.

- Educacional
 - [SimpleDB](http://www.cs.bc.edu/~sciore/simpledb/intro.html) (uso educacional)
 - [RedBase] (http://cs.stanford.edu/people/widom/cs346/project.html)
- [SQLite](https://sqlite.org/)
- [Realm](https://realm.io/) (visto como substituto do SQLite) (ambos open-source) [fontes](https://github.com/realm)
- [HSQLDB](http://hsqldb.org/)
- [H2](http://www.h2database.com/)
- [Derby](http://db.apache.org/derby/derby_comm.html)
- [PostgreSQL](https://www.postgresql.org/) ([detalhes](http://www.interdb.jp/pg/index.html))

#### Entregáveis
- Critérios de identificação de SGBDs "relevantes" e o resultado da identificação.
- Critérios a serem observados na análise dos SGBDs "relevantes".
- Análise das arquiteturas dos SGBDs "relevantes".

### Referências
- SQLite Database System Design and Implementation (Second Edition, Version 1): (2nd edition, version 2).