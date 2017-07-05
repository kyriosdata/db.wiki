A Storage Layer é a camada que implementa a [Storage Engine Interface](https://github.com/kyriosdata/db/wiki/Storage-Engine-Interface). Convém observar que, embora a figura abaixo sugere três implementações dessa interface, em verdade apenas uma é utilizada em tempo de execução e, naturalmente, podem existir variantes para uma implementação baseada em um banco de dados SQL, por exemplo. 

![hdb-layer-storage](https://cloud.githubusercontent.com/assets/1735792/24068111/7ddacaa6-0b65-11e7-8afe-10c72ab792bb.png)

### Módulos

- [Adapter](https://github.com/kyriosdata/db/wiki/Adaptador). Reúne serviços que permitem "isolar" uma implementação específica dos serviços de armazenamento da camada de dados.
- [Native Adapter](https://github.com/kyriosdata/db/wiki/Native-Adapter). Implementação personalizada de um Adapter para contemplar apenas os requisitos do HealthDB. Esse adaptador não faz uso de serviço oferecido por elemento externo (ator), ao contrário do SQL Adapter e do NoSQL Adapter.
- [SQL Adapter](https://github.com/kyriosdata/db/wiki/SQL-Adapter). Implementa adaptador para um SGBD relacional. Um SGBD SQL é externo (ator) ao HealthDB. Deve existir um adaptador específico para cada SGBD relacional empregado.
- [NoSQL Adapter](https://github.com/kyriosdata/db/wiki/NoSQL-Adapter). Implementa adaptador para um SGBD NoSQL. Um SGBD NoSQL é externo (ator) ao HealthDB. Deve existir um adaptador específico para cada SGBD empregado.

### Outros módulos
- [Codec](https://github.com/kyriosdata/db/wiki/Codec)
- [Compressão](https://github.com/kyriosdata/db/wiki/Compress%C3%A3o)
- [Petabytes](https://github.com/kyriosdata/db/wiki/Petabytes-(big-data))
- [Storage Engine Connector](https://github.com/kyriosdata/db/wiki/Storage-Engine-Connector-(SEC))

