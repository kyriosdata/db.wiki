O software do HealthDB está logicamente organizado em camadas, conforme a figura abaixo. Os usos permitidos são exclusivamente entre camadas adjacentes e todos eles estão exibidos na figura. Cada uma das camadas está subdividida em módulos (e dos usos permitidos entre eles).

![hdb-layers](https://cloud.githubusercontent.com/assets/1735792/24067912/69290aa4-0b61-11e7-8f5e-b33f1bcac986.png)

A [Client Layer](https://github.com/kyriosdata/db/wiki/Client-layer) é a camada de aplicativos clientes do HealthDB e da implementação da comunicação entre um cliente e o HealthDB. 

A [Application Layer](https://github.com/kyriosdata/db/wiki/Application-layer) reúne os módulos que implementam a recepção das requisições recebidas dos clientes, as encaminha para execução e gerencia sessões, além de fazer acesso a serviços externos. A [Domain Layer](https://github.com/kyriosdata/db/wiki/Domain-layer) implementa os conceitos principais como o de arquétipos, consultas AQL e outros, sem fazer acesso a nenhum módulo externo. A [Storage Layer](https://github.com/kyriosdata/db/wiki/Storage-layer) realiza operações sobre os dados como o armazenamento e a recuperação. A [Infrastructur Layer](https://github.com/kyriosdata/db/wiki/Infrastructure-layer) reúne módulos cujas funções compartilhadas por duas ou mais camadas. 
