### Contexto
A implementação de um SGBD deve ser precedida pela definição da arquitetura de software correspondente, que é o objetivo do presente projeto. A definição da arquitetura deve estar baseada em conjunto "sólido" de [requisitos](https://github.com/kyriosdata/db/wiki/Requisitos) e "restrições" identificadas, possivelmente da experiência com SGBDs [existentes](https://github.com/kyriosdata/db/wiki/Arquiteturas-de-SGBDs). 

### Ferramentas
- Documentação da arquitetura [(Documenting Architecture Decisions)](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions) [(exemplos)](https://github.com/npryce/adr-tools/tree/master/doc/adr)


### Entregáveis
- Documentação da Arquitetura de Software do HealthDB (considerar padrões aplicáveis).
- Prova de conceito (demonstração da viabilidade da arquitetura proposta acima).

### Alguns componentes candidatos
- Configuração
- Instalação (inicialização)
- Acesso local console (API)
- Acesso remoto (API)
- Logging
- Monitoramento
- Autenticação
- Storage manager
 - Buffer management
 - File manager
 - Transaction manager
 - Catalog manager
 - Data dictionary manager
- Query (processing)
 - ADL Parser (conversor ADL -> Abstract Syntax Tree for ADL)
 - [Physical Schema Generator](https://github.com/kyriosdata/db/wiki/PSG) (Abstract Syntax Tree for ADL -> Physical Schema)
 - AQL Parser (conversor AQL -> Abstract Syntax Tree for AQL)
 - [Execution Plan for AQL](https://github.com/kyriosdata/db/wiki/EPA) (AST for AQL -> HealthDB instruction set machine)
- Executor (HealthDB instruction set -> ResultSet)
- Codec (ResultSet -> HealthDB data format)

### Links relevantes
- [Calcite](http://calcite.apache.org/) oferece uma organização que pode ser empregada de forma semelhante para AQL.