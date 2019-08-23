As principais funções que caracterizam o escopo de atuação do HealthDB são ilustradas pelo diagrama de fluxo de dados abaixo.

![visao-funcional](https://user-images.githubusercontent.com/1735792/63610696-6b805800-c5b0-11e9-976d-3bdc4051c180.png)

As funções (processos) AQL Compiler, ADL Compiler e Execution Plan Generator, pertencem à camada de negócio ([Domain Layer](Domain-layer)), e são desempenhadas independentemente de como os dados são armazenados. 

A tecnologia empregada e a estratégia de armazenamento interferem nas demais funções: Storage Executor, Schema Generator, Format Converter e Storage Engine.

As interações entre Client e Storage Executor, Archetype Creator e ADL Compiler e, por fim, entre Health Professional e AQL Compiler são implementadas por duas camadas: [Client Layer](Client-layer) e [Application Layer](Application-layer).