### Se o HealthDB é a solução, qual é o problema?

> _Armazenar informação em saúde definida por meio de [arquétipos](https://github.com/kyriosdata/db/wiki/Arqu%C3%A9tipo)._

Arquétipo é um instrumento formal para definição de informação em saúde. Essa definição é realizada na perspectiva semântica de profissionais da saúde. Um arquétipo, portanto, não diz como as informações devem ser armazenadas. Um arquétipo não é um esquema de dados.

Tradicionalmente os arquétipos a serem considerados por um Sistema de Informação em Saúde (SIS) são analisados manualmente e as estruturas necessárias para implementá-los são realizadas de forma não automática. Isso inclui a definição de como dados correspondentes serão armazenados e posteriormente consultados. Naturalmente, esse processo precisa ser repetido para cada arquétipo. 

O HealthDB oferece serviços de armazenamento e consulta de informação em saúde definidas por meio de arquétipos. Quando um SIS faz uso do HealthDB, cabe a tal SGBD, de forma automática, armazenar os dados para o arquétipo identificado e, adicionalmente, realizar as consultas fornecidas por meio de consultas AQL. Nesse caso, os detalhes de implementação são ocultados do SIS. 

### Produtos com alguma similaridade...
- [EHRServer](http://cabolabs.com/en/projects). Fontes disponíveis [aqui](https://github.com/ppazos/cabolabs-ehrserver).
 