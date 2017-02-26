### Contexto
A "camada de persistência" está presente em todo e qualquer Sistema de Informação em Saúde (SIS). 
O HealthDB é uma proposta que visa "eliminar" o esforço de desenvolvimento dessa camada ([problema](https://github.com/kyriosdata/db/wiki/Problema)), em particular, no que diz respeito a informações clínicas modeladas por meio de arquétipos ([requisitos](https://github.com/kyriosdata/db/wiki/Requisitos)). Ou seja, além de reduzir os custos de desenvolvimento, essa proposta prepara o SIS em questão para a interoperabilidade semântica. Dito isso, a arquitetura de software visa definir como isso pode ser obtido. 

### Entregáveis
- Documentação da Arquitetura de Software do HealthDB (considerar padrões aplicáveis).
- Desenvolvimento de [prova de conceito](https://github.com/kyriosdata/db/wiki/Vers%C3%A3o-Zero) por meio da qual a arquitetura possa ser investigada além de análise "estática" e, possivelmente, orientar iniciativas posteriores. 

***

A arquitetura do HealthDB está organizada em visões:
- [Visão de contexto](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-do-contexto)
- [Visão de camadas](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-de-camadas)
- [Visão de dados](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-de-dados)
- [Visão de _tiers_](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-de-tiers)

***

### Visão do contexto

#### Apresentação

![hdb-context](https://cloud.githubusercontent.com/assets/1735792/23322571/568f1162-fac3-11e6-975c-a2d540df0861.png)

#### Elementos
- Client Software. Software que faz uso dos recursos do HealthDB. É o principal ator cuja interação típica pode ser modelada pelo envio de consultas (AQL) e recuperação dos resultados (ResultSet) por meio do uso de HealthDB API. 
- DBA/Developer. Indivíduo que mantém o HealthDB em funcionamento (requisita funções de administração do HealthDB), além de requisitar serviços típicos durante o desenvolvimento, como a execução de consultas AQL.

***

### Visão de camadas
As camadas do HealthDB são indicadas na figura abaixo. Os usos permitidos são exclusivamente entre camadas adjacentes (_layer bridging not allowed_) e de cima para baixo. A visão detalhada de cada uma das camadas identifica as responsabilidades de cada camada e os módulos aos quais tais responsabilidades estão atribuídas.

![hdb-layers](https://cloud.githubusercontent.com/assets/1735792/23333061/a76de568-fb63-11e6-9574-04dea6d6d204.png)

Os módulos de cada uma das camadas são identificados abaixo. 

#### User Interface layer (módulos)
Os módulos da _User Interface Layer_ são exibidos na figura abaixo. Cinco módulos implementam a interface HealthDB API, empregando linguagens distintas. O módulo Client Console que oferece acesso às funções administrativas, inclusive consultas, do HealthDB e o módulo com conjunto de funções similar, mas acessado via _browser_. 

![hdb-layer-client](https://cloud.githubusercontent.com/assets/1735792/22626068/393e3e76-eb8c-11e6-9042-5e0dcfe9697f.png)

Detalhes de alguns módulos:

- Cliente Administrativo ([CAD](https://github.com/kyriosdata/db/wiki/CAD-(cliente))). Meio de acesso de usuários humanos às funções oferecidas pelo HealthDB, por exemplo, criação de contas e monitoramento, além da execução de consultas. Há previsão de implementação do CAD em duas versões: (a) [gráfica](https://github.com/kyriosdata/db/wiki/Cliente-(gui)) e (b) [console](https://github.com/kyriosdata/db/wiki/Cliente-(console)).
- [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API). Clientes (softwares) interagem com o HealthDB trocando mensagens por meio dessa API. Convém destacar que toda informação que trafega para/do HealthDB faz uso dessa API.

#### Application layer
Os módulos da _Application Layer_ são apresentados no diagrama abaixo. 

![hdb-layer-application](https://cloud.githubusercontent.com/assets/1735792/22622583/3503510a-eb25-11e6-914d-52deff7ab441.png)

Detalhes:
- _HealthDB Endpoint_. Implementação do lado "servidor" da [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API).
- Autenticação e Autorização ([A2](https://github.com/kyriosdata/db/wiki/Autentica%C3%A7%C3%A3o-e-Autoriza%C3%A7%C3%A3o-(A2))).
- Auditoria.
- Conexão com serviços externos utilizados pelo HealthDB, por exemplo, CNS, CNES e outros. 
- [_Work Manager_](https://github.com/kyriosdata/db/wiki/Work-Manager). Decide se o processamento de uma requisição deve ser iniciada imediatamente ou aguardar até que recursos considerados necessários estejam disponíveis para serem alocados à requisição. Adicionalmente, estabelece a ligação entre _worker thread_ usada para tratar a requisição (lógico) e a correspondente implementação (física) usando _threads_ em Java, _lightweight thread_, um processo ou outro mecanismo, inclusive o uso de _pool_ desses recursos físicos.
- _Use Case Manager_. O HealthDB apresenta aos clientes alguns casos de uso: importar, exportar dados, acréscimo de arquétipo e, talvez o mais comum, consulta AQL. 
- _Session Manager_. Responsável por manter o estado da conexão de um cliente com o HealthDB.  
- [Conversores](https://github.com/kyriosdata/db/wiki/Conversores). Assegura representação do formato empregado pelo HealthDB em XML, JSON e outros, e vice-versa.

#### Data layer
Os módulos da _Data layer_ são apresentados na figura abaixo. 

![hdb-layer-data](https://cloud.githubusercontent.com/assets/1735792/22618587/7257d7aa-eac7-11e6-9645-b095e86b18ca.png)

Detalhes:

- [ADL Compiler](https://github.com/kyriosdata/db/wiki/Compilador-ADL). Responsável por receber um arquétipo descrito em ADL e produzir a representação interna correspondente.
- [AQL Compiler](https://github.com/kyriosdata/db/wiki/Compilador-AQL). Responsável por produzir a representação interna correspondente a uma consulta.
- Schema Generator ([DSG](https://github.com/kyriosdata/db/wiki/Data-Schema-Generator-(DSG))). Módulo que recebe a representação interna de um arquétipo produzida pelo compilador de ADL e produz: (a) um esquema em conformidade com a _storage engine_ a ser utilizada pelo HealthDB e (b) metadados correspondentes. 
- Execution Plan Generator ([DQG](https://github.com/kyriosdata/db/wiki/Data-Query-Generator-(DQG))). Responsável por converter a representação interna de uma consulta, em conformidade com a representação interna do esquema (metadados) em consulta que pode ser executada pela _storage engine_.
- [Storage Engine Conector](https://github.com/kyriosdata/db/wiki/Storage-Engine-Connector-(SEC)). Conexão com a _storage engine_ usada. Esse é o componente que, de fato, repassa para o _storage manager_ requisições. No sentido inverso, o conector faz uso de um conversor dos dados produzidos pela execução do _storage engine_ no formato empregado internamente pelo HealthDB.
- [Metadata Manager](https://github.com/kyriosdata/db/wiki/Metadata). Oferece serviços para persistência de informações sobre dados. 
- [Keyword Processor](https://github.com/kyriosdata/db/wiki/Palavras-chave). Módulo que produz, a partir de um conjunto de palavras-chave, uma consulta AQL correspondente. 

#### Storage engine layer
- [Adaptador](https://github.com/kyriosdata/db/wiki/Adaptador). Realiza várias funções que permitem "isolar" uma implementação específica dos serviços de armazenamento da camada de dados.
- Native. Implementação personalizada para contemplar apenas os requisitos do HealthDB, por exemplo, não inclui a noção de transação. Inclui _file manager_, _buffer manager_ e componentes similares. O [Codec](https://github.com/kyriosdata/db/wiki/Codec) é um dos principais componentes, responsável pela representação dos dados no formato do HealthDB, assim como o Adapter, responsável pelo processo de empacotamento do resultado de consultas.
- SQL. Representa um SGBD relacional. Esse componente é externo ao HealthDB e, caso empregado, demanda implementação de [Adaptador](https://github.com/kyriosdata/db/wiki/Adaptador) específico. 
- NoSQL. Representa um SGBD NoSQL. Esse componente é externo ao HealthDB. Caso seja empregado, demanda implementação de [Adaptador](https://github.com/kyriosdata/db/wiki/Adaptador) específico.

#### Infrastructure layer
Embora não exibida nas figuras acima, a camada de infraestrutura oferece serviços comuns a mais de uma das camadas acima. 
- _File Manager_. Encapsula serviço de acesso a arquivos. Implementação usando Hadoop HDFS deve ser fornecida.
- _RingBuffer_. Encapsula serviço de controle de acesso à memória compartilhada.
- _Logging_. Mantém registro de informações relevantes geradas durante a execução do HealthDB.
- _Log Service_. Serviço responsável por registrar em meio persistente as informações fornecidas no _logging_.
- _Task Manager_. Gerência das várias tarefas executadas concorrentemente pelo HealthDB.
- _Config_. Fornece valores empregados para orientar o comportamento do HealthDB em tempo de execução. 

***

### Visão de _tiers_
Os componentes do HealthDB podem ser executados, todos eles, em um único nó (computador), ou distribuídos em várias _tiers_: (a) _client tier_; (b) _server tier_ e (c) _back end tier_, conforme ilustrado abaixo. Observe que os componentes em execução em cada uma das _tiers_ são omitidos nessa figura.

![hdb-tiers](https://cloud.githubusercontent.com/assets/1735792/22519401/43ab18fe-e897-11e6-9b67-4659e5101cf0.png)

***

### Visão de dados

![hdb-domain](https://cloud.githubusercontent.com/assets/1735792/23341779/139f8a4c-fc2d-11e6-89c8-7211d11bb13f.png)

***
 
### Links relevantes
- Documentação da arquitetura [(Documenting Architecture Decisions)](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions) [(exemplos)](https://github.com/npryce/adr-tools/tree/master/doc/adr)
- [Transação](http://narayana.io/)
- [Transação key/value](http://infinispan.org/)
- Livros clássicos de SGBD possuem apresentação, breve, mas explícita para documentar a arquitetura de software.
- [Architecture of a Database System](http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf)
- [Comentários](https://blog.acolyer.org/2015/01/20/architecture-of-a-database-system/) sobre texto acima.
- [Layered architecture](https://msdn.microsoft.com/en-us/library/ee658109.aspx) base para as camadas acima.
- [Evaluating Model-Driven Development for large-scale EHRs through the openEHR approach](http://www-sciencedirect-com.ez49.periodicos.capes.gov.br/science/article/pii/S1386505616300247)
- [Evaluation of software maintainability with openEHR – a comparison of architectures](http://www-sciencedirect-com.ez49.periodicos.capes.gov.br/science/article/pii/S1386505614001415)
- [Evolutionary architecture](https://www.thoughtworks.com/insights/blog/microservices-evolutionary-architecture) aplica-se nesse caso?
- [Calcite](http://calcite.apache.org/) oferece uma organização que pode ser empregada de forma semelhante para AQL.
- [ServiceLoader](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html) é uma alternativa para OSGi, caso interfaces sejam definidas e implementações de módulos dominem aspectos da arquitetura, o que parece razoável, tendo em vista a possibilidade da participação de estudantes com implementações distintas.
- [Modelo](http://jcsites.juniata.edu/faculty/rhodes/dbms/dbarch.htm) de arquitetura.
- [Patterns of Modular Architecture](https://dzone.com/refcardz/patterns-modular-architecture)