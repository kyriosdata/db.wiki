A Storage Layer é a camada que implementa a [Storage Engine Interface](https://github.com/kyriosdata/db/wiki/Storage-Engine-Interface). Convém observar que, embora a figura abaixo sugere três implementações dessa interface, apenas uma é suficiente. Os três módulos são úteis para refletir uma característica da arquitetura que admite variantes. 

![hdb-layer-storage](https://user-images.githubusercontent.com/1735792/28802261-faf07e60-762b-11e7-8ca3-8cbc6c9117b0.png)

### Módulos

- [Native Adapter](https://github.com/kyriosdata/db/wiki/Native-Adapter). Implementação personalizada de um Adapter para contemplar apenas os requisitos do HealthDB. Esse adaptador não faz uso de serviço oferecido por elemento externo (ator), ao contrário do SQL Adapter e do NoSQL Adapter.
- [SQL Adapter](https://github.com/kyriosdata/db/wiki/SQL-Adapter). Implementa adaptador para um SGBD relacional. Um SGBD SQL é externo (ator) ao HealthDB. Deve existir um adaptador específico para cada SGBD relacional empregado.
- [NoSQL Adapter](https://github.com/kyriosdata/db/wiki/NoSQL-Adapter). Implementa adaptador para um SGBD NoSQL. Um SGBD NoSQL é externo (ator) ao HealthDB. Deve existir um adaptador específico para cada SGBD empregado.

### Questões pertinentes
- [Compressão](https://github.com/kyriosdata/db/wiki/Compress%C3%A3o)
- [Petabytes](https://github.com/kyriosdata/db/wiki/Petabytes-(big-data))
- Empregar alguma _storage engine_?
  - [BerkeleyDB](https://www.oracle.com/technical-resources/articles/database/oracle-berkeley-db-storage-layer.html)
  - [LevelDB](https://github.com/google/leveldb)

