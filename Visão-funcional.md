As funções que caracterizam o escopo de atuação do HealthDB são ilustradas pelo diagrama de fluxo de dados abaixo.

![visao-funcional](https://user-images.githubusercontent.com/1735792/63166946-2be0cb80-c006-11e9-86ba-e11029ded068.png)

As funções (processos) AQL Compiler, ADL Compiler e Execution Plan Generator, pertencem à camada de negócio ([Domain Layer](Domain-layer)), e são desempenhadas independentemente de como os dados são armazenados. 

A tecnologia empregada e a estratégia de armazenamento interferem nas demais funções: Storage Executor, Schema Generator, Format Converter e Storage Engine.