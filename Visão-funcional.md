As funções que caracterizam o escopo de atuação do HealthDB são ilustradas pelo diagrama de fluxo de dados abaixo.

![hdb-data-flow](https://user-images.githubusercontent.com/1735792/28801657-eb71ee90-7628-11e7-9941-537c12253f71.png)

As três funções mais à esquerda, AQL Compiler, ADL Compiler e Execution Plan Generator, pertencem à camada de negócio ([Domain Layer](Domain-layer)), essas funções podem ser desempenhadas independentemente de como os dados serão armazenados. Ou seja, estas funções são independentes da tecnologia de armazenamento empregada.

As outras três funções, aquelas mais à direita, Storage Executor, Schema Generator e Data format Converter, pertencem à camada de persistência ([Storage Layer](Storage-layer)). Essas são desempenhadas usando-se uma tecnologia específica para armazenar dados, por exemplo, o modelo relacional.