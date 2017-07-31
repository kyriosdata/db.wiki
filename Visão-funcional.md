As funções que caracterizam o escopo de atuação do HealthDB são ilustradas pelo diagrama de fluxo de dados abaixo.

![hdb-data-flow](https://user-images.githubusercontent.com/1735792/28801657-eb71ee90-7628-11e7-9941-537c12253f71.png)

As funções AQL Compiler, ADL Compiler e Execution Plan Generator pertencem à camada de negócio ([Domain Layer](Domain-layer)), enquanto as funções Storage Executor, Schema Generator e Data format Converter pertencem à camada de persistência ([Storage Layer](Storage-layer)).