A _Client layer_ é uma das camadas do HealthDB ([Visão de camadas](Visão-de-camadas)). A _Client layer_ compreende vários módulos, dentre os quais cinco dependem diretamente do protocolo HealthDB (no centro da figura abaixo). Este protocolo estabelece como um cliente de software interage com o HealthDB. 

Observe que cinco módulos dependem do protocolo HealthDB: a interface [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API) em JavaScript e a implementação do driver correspondente; a interface [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API) em Java e a correspondente implementação e, por fim, a implementação da HealthDB API no lado do servidor. 

![hdb-layer-client](https://cloud.githubusercontent.com/assets/1735792/24046211/8db1e442-0b00-11e7-9243-c9a6c275a234.png)

Observe ainda os módulos Client [GUI](https://github.com/kyriosdata/db/wiki/Cliente-(gui)) e Client [Console](https://github.com/kyriosdata/db/wiki/Cliente-(console)). O primeiro fornece uma interface gráfica para acesso ao HealthDB via navegador, enquanto o segundo é uma interface baseada na linha de comandos. Esses clientes ilustram como o acesso aos serviços do HealthDB podem ser requisitados por um Sistema de Informação em Saúde (SIS).

Ainda convém ressaltar que a implementação da HealthDB API pode ser realizada em outras linguagens de programação e não apenas em JavaScript e Java, conforme ilustrado. 

### Módulos principais
- Client [Console](https://github.com/kyriosdata/db/wiki/Cliente-(console))
- Client [GUI](https://github.com/kyriosdata/db/wiki/Cliente-(gui))
- [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API)
- [HealthDB Driver Java](https://github.com/kyriosdata/db/wiki/HealthDB-Driver-Java)


### Outros módulos
- [Conversores](https://github.com/kyriosdata/db/wiki/Conversores)
- [Verificador](Verificador)
- [Ember vs Electron](https://github.com/kyriosdata/db/wiki/Ember-vs-Electron)
- [Gerenciador](https://github.com/kyriosdata/db/wiki/Gerenciador) para iniciar/parar o HealthDB.
- [Interface com o usuário](https://github.com/kyriosdata/db/wiki/Interface-com-o-usu%C3%A1rio)
- [Relatórios](https://github.com/kyriosdata/db/wiki/Relat%C3%B3rios)
- [ResultSet](https://github.com/kyriosdata/db/wiki/ResultSet)

