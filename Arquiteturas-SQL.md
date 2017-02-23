### Contexto
Sistemas de Gerenciamento de Bancos de Dados (SGBDs) são ferramentas de longa existência e cujas experiências e aprendizados anteriores são relevantes para qualquer iniciativa de melhoria ou mesmo para a proposta de sistema similar. 

### Objetivo
Identificar e analisar a arquitetura de software de SGBDs "relevantes". 

A identificação deve levar em consideração a disponibilidade de informação sobre o SGBD e a relevância do mesmo, possivelmente evidenciada pelo amplo uso, dentre outros critérios. A definição desses critérios faz parte do trabalho.

A análise de cada SGGBD deverá evidenciar as principais decisões de projeto (_software design_) adotada pelo SGBD. Um SGBD é formado, possivelmente, por milhares de decisões de projeto e, em consequência, identificar com precisão o que será observado em cada SGBD para a análise faz parte do presente trabalho. Uma lista de tópicos relevantes pode ser obtida [aqui](http://csta.villanova.edu/CITIDEL/bitstream/10117/8483/1/ArchitectureOfDatabaseSystem.pdf). Uma 
A análise deverá produzir uma tabela onde as linhas são os SGBDs analisados e as colunas as "questões relevantes". Cada célula indica como o SGBD resolve ou decidiu tratar a questão relevante.

Alguns SGBDs são identificados abaixo, em particular aqueles abaixo são _open source_, o que assegura acesso ao código correspondente.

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
- Arquitetura de Software dos SGBDs.
- Tabela contendo análise das arquiteturas.
- Considerações (análises) das arquitetura com base em requisitos considerados relevantes para o HealthDB.