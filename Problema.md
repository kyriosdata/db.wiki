### Se o HealthDB é a solução, qual é o problema?

> _Armazenar e recuperar informação em saúde definida por meio de [arquétipos](https://github.com/kyriosdata/db/wiki/Arqu%C3%A9tipo)._

Arquétipo é um instrumento formal para definição de informação em saúde. Essa definição é realizada na perspectiva semântica de profissionais da saúde. Um arquétipo, portanto, não diz como as informações devem ser armazenadas. Um arquétipo não é um esquema de dados. Um arquétipo é uma proposta no escopo da troca de informação em saúde e não para armazenar informação em saúde.

Se arquétipos devem ser considerados por um Sistema de Informação em Saúde (SIS), então eles são analisados manualmente e as estruturas necessárias para implementá-los são realizadas de forma não automática. Isso inclui a definição de como dados correspondentes serão armazenados e posteriormente recuperados. Naturalmente, esse processo precisa ser repetido para cada arquétipo. 

O HealthDB oferece serviços de armazenamento e consulta de informação em saúde definidas por meio de arquétipos. Quando um SIS faz uso do HealthDB, cabe a tal sistema, de forma transparente, armazenar os dados em conformidade com um dado arquétipo e, adicionalmente, interpretar e executar uma consulta dinâmica recebida em conformidade com a AQL. Nesse caso, os detalhes de implementação são ocultados do SIS. 

### Produtos com alguma similaridade...
- [EHRServer](http://cabolabs.com/en/projects). Fontes disponíveis [aqui](https://github.com/ppazos/cabolabs-ehrserver).
- [EtherCis](https://github.com/ethercis/ehrservice/tree/remote-github/ehrdao)
 