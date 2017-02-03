### Contexto

[AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html) (Archetype Query Language) é a linguagem de consulta baseada em arquétipos empregada pelos clientes para requisitar informações de saúde ao HealthDB, independente do esquema empregado para armazenamento dos dados correspondentes. Antes que uma sentença em AQL possa ser executada é necessário analisá-la sintática e semanticamente, inclusive gerar código em BAQL (_Binary AQL_), formato interno empregado pelo HealthDB, equivalente à sentença AQL fornecida como entrada. Os módulos que compõem o AQL Compiler são ilustrados na figura abaixo.

![hdb-aql-compiler](https://cloud.githubusercontent.com/assets/1735792/22605352/9f56b4ec-ea36-11e6-8ce7-13bc4b3b93b0.png)

A análise semântica faz uso de informações sobre arquétipos e, em consequência, consulta o _Metadata Manager_.

### Objetivo

O presente projeto visa definir o formato BAQL (_Binary AQL_) e a construção do AQL Compiler, que recebe sentença em AQL e produz a BAQL correspondente. 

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