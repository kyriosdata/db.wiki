As funções que caracterizam o escopo de atuação do HealthDB são ilustradas pelo diagrama de fluxo de dados abaixo.

![visao-funcional](https://user-images.githubusercontent.com/1735792/58171923-8370d480-7c6d-11e9-96e6-d05b8c851648.png)

As três funções mais à esquerda, AQL Compiler, ADL Compiler e Execution Plan Generator, pertencem à camada de negócio ([Domain Layer](Domain-layer)), essas funções podem ser desempenhadas independentemente de como os dados serão armazenados. Ou seja, estas funções são independentes da tecnologia de armazenamento empregada.

As outras três funções, aquelas mais à direita, Storage Executor, Schema Generator e Format Converter, pertencem à camada de persistência ([Storage Layer](Storage-layer)). Essas são desempenhadas usando-se uma tecnologia específica para armazenar dados, por exemplo, o modelo relacional.