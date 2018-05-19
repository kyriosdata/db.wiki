## Contexto

[AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html) (Archetype Query Language) é a linguagem de consulta  empregada para requisitar informações de saúde ao HealthDB, independente do esquema empregado para armazenamento dos dados correspondentes. 

Antes que uma sentença em AQL possa ser executada é necessário analisá-la sintática e semanticamente, inclusive gerar código em BAQL (_Binary AQL_), formato interno empregado pelo HealthDB, equivalente à sentença AQL fornecida como entrada. 

Os módulos que compõem o AQL Compiler são ilustrados na figura abaixo.

![hdb-aql-compiler](https://user-images.githubusercontent.com/1735792/28744788-be309256-743e-11e7-9e0c-95f57bd76855.png)

A análise semântica faz uso de informações sobre arquétipos e, em consequência, consulta o _Metadata Manager_.

## Objetivo

Definir o formato BAQL (_Binary AQL_) e a construção do AQL Compiler, que realiza a conversão de AQL para BAQL. 

## Orientações para o projeto
- Deve ser produzido aplicativo de linha de comandos **aqlc** (AQL compiler).
- Deve ser produzida tabela de códigos bem-definida de erros léxicos e sintáticos.
- Análise semântica deve incluir:
  - Verificação da existência de arquétipos no catálogo do HealthDB.
  - Validar _paths_ referenciados.
  - Verificação de uso consistente dos tipos de atributos.
- Código em BAQL é código otimizado para processamento e, possivelmente, não adequado para consumo humano.

#### Links relevantes
- [AQL Ethercis](https://github.com/ethercis/ehrservice/tree/remote-github/aql-processor)
- [openEHR Java libs](https://github.com/openEHR/java-libs/)

#### Ferramentas
- [Antlr](http://www.antlr.org/)
- [JavaCC](http://javacc.org/)
- [SableCC](http://www.sablecc.org/)

#### Outros usos da sigla AQL
- [Annotation Query Language](https://www.ibm.com/support/knowledgecenter/en/SSPT3X_4.2.0/com.ibm.swg.im.infosphere.biginsights.aqlref.doc/doc/aql-overview.html)
- [Arango Query Language](https://github.com/mbj/aql)