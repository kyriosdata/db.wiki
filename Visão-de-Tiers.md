
### Visão de _tiers_
Espera-se que o HealthDB possa ser utilizado em vários cenários. Um Sistema de Informação em Saúde (SIS) executado em um notebook ilustra uma possibilidade.

![](https://github.com/kyriosdata/db/blob/master/doc/images/hdb-tiers-single.png)

No segundo cenário o HealthDB é executado na _Server Tier_, que recebe várias requisições, possivelmente simultâneas, via a HealthDB API. Convém observar que a origem das requisições podem decorrer de sistemas distintos cada um dos quais com os seus próprios clientes. Nesse cenário a _Server Tier_ também é responsável, além do processamento das requisições, pelo armazenamento dos dados. 

![](https://github.com/kyriosdata/db/blob/master/doc/images/hdb-tiers-server.png)

Por fim, o terceiro cenário visa contemplar a possibilidade dos dados serem armazenados na _Data Tier_, distinta da _Business Tier_, agora responsável exclusivamente pela execução das requisições recebidas. Nesse caso um serviço de armazenamento distribuído pode ser utilizado para o armazenamento na _Data Tier_, possivelmente contemplando escalabilidade horizontal do volume dos dados.

![](https://github.com/kyriosdata/db/blob/master/doc/images/hdb-tiers-server.png)
