A _Domain layer_ compreende um controlador de trabalho (_Work Controller_) responsável por coordenar as ações necessárias para que uma operação ou trabalho requisitado seja executado pelos demais módulos (subsistemas), conforme ilustrado abaixo.

![hdb-layer-domain-subsystems](https://cloud.githubusercontent.com/assets/1735792/24054171/0ef07b72-0b1a-11e7-9c2c-76154c5afbd3.png)

### Subsistema Languages

![hdb-layer-domain-languages](https://cloud.githubusercontent.com/assets/1735792/24056954/54c59f88-0b24-11e7-91a6-8f71ba6be456.png)

- [ADL Compiler](https://github.com/kyriosdata/db/wiki/Compilador-ADL). Responsável por receber um arquétipo descrito em ADL e produzir a representação interna correspondente (Binary ADL).
- [Schema Generator](https://github.com/kyriosdata/db/wiki/Schema-Generator). Módulo que recebe a representação interna de um arquétipo (Binary ADL) produzida pelo compilador de ADL e produz um esquema (modelo físico) para o armazenamento de dados baseados no arquétipo.
- [Constraint Checker](https://github.com/kyriosdata/db/wiki/Constraint-Checker). Verifica a conformidade de dados com o arquétipo em questão.
- [Metadata Manager](https://github.com/kyriosdata/db/wiki/Metadata). Oferece serviços para persistência de informações sobre dados. 
- [Keyword processor](https://github.com/kyriosdata/db/wiki/Palavras-chave). Módulo que produz, a partir de um conjunto de palavras-chave, uma consulta AQL correspondente. 
- [AQL Compiler](https://github.com/kyriosdata/db/wiki/Compilador-AQL). Responsável por produzir a representação interna correspondente a uma consulta em AQL, denominada BAQL (Binary AQL).
_storage engine_ a ser utilizada pelo HealthDB e (b) metadados correspondentes. 
- [Execution Plan Generator](https://github.com/kyriosdata/db/wiki/Execution-Plan-Generator). Responsável por converter a representação interna de uma consulta, em conformidade com a representação interna do esquema (metadados) em sentenças na 
[Storage Engine Language](https://github.com/kyriosdata/db/wiki/Storage-Engine-Language).

### Subsistema Storage Engine

![hdb-layer-domain-storage](https://user-images.githubusercontent.com/1735792/27880011-e9fec16c-6199-11e7-9307-7bdbbefc3fec.png)

- [Storage Engine Interface](https://github.com/kyriosdata/db/wiki/Storage-Engine-Interface). Define os serviços a serem oferecidos por qualquer implementação da [Storage Engine Language](https://github.com/kyriosdata/db/wiki/Storage-Engine-Language).
- [Storage Engine Language](https://github.com/kyriosdata/db/wiki/Storage-Engine-Language). Linguagem que especifica os serviços ou funções exigidos para o armazenamento e consulta a dados baseados em arquétipos. 
