### Contexto

[AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html) (Archetype Query Language) é a linguagem de consulta baseada em arquétipos empregada pelos clientes para requisitar informações de saúde ao HealthDB, independente do esquema empregado para armazenamento dos dados correspondentes. Antes que uma sentença em AQL possa ser executada é necessário analisá-la sintática e semanticamente, dentre várias outras operações. Os módulos que compõem o AQL Compiler são ilustrados na figura abaixo.

![hdb-aql-compiler](https://cloud.githubusercontent.com/assets/1735792/22605352/9f56b4ec-ea36-11e6-8ce7-13bc4b3b93b0.png)

A análise semântica faz uso de informações sobre arquétipos e, em consequência, consulta o _Metadata Manager_.

### Objetivo

O presente projeto visa construir o compilador para AQL o que inclui a definição do formato BAQL (Binary AQL). 

#### Requisitos
- R1. Erros léxicos e sintáticos resultam em código de erro específico.
- R2. Análise semântica deve incluir:
 - Verificação da existência de arquétipos no catálogo do HealthDB.
 - Validar _paths_ referenciados.
 - Verificação de uso consistente dos tipos de atributos.
- R3. Código em RI gerado é considerado correto da perspectiva léxica e sintática. Isso significa que o Compilador RI não precisa realizar verificações correspondentes. 
- R4. Código RI e HML possivelmente é código binário (visando eficiência) com representação textual para facilitar a verificação.

#### Links relevantes
- [Antlr](http://www.antlr.org/)
- [JavaCC](http://javacc.org/)
- [SableCC](http://www.sablecc.org/)