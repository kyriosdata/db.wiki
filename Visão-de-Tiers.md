
### Visão de _tiers_
Espera-se que o HealthDB possa ser utilizado em vários cenários. Um Sistema de Informação em Saúde (SIS) executado em um notebook ilustra uma possibilidade.

![image](https://user-images.githubusercontent.com/1735792/27834352-0046e474-60ad-11e7-818f-098b0ea70752.png)

 No segundo cenário é contemplado o uso por vários usuários, cada um deles executando possivelmente sua própria instância do SIS, em seu próprio computador, com acesso ao HealthDB em execução na _Server Tier_. Nesse caso, o HealthDB em execução na _Server Tier_ atende múltiplas requisições, possivelmente simultâneas, oriundas de uma ou mais instâncias de um ou mais sistemas de informação em saúde.  Por fim, o terceiro cenário visa contemplar a possibilidade dos dados serem armazenados na _Data Tier_, distinta da _Business Tier_. Nesse caso um serviço de armazenamento distribuído pode ser utilizado para o armazenamento na _Data Tier_, possivelmente contemplando escalabilidade horizontal do volume dos dados.

![image](https://user-images.githubusercontent.com/1735792/27832582-8e2c955c-60a5-11e7-9e98-6274692a5d33.png)
