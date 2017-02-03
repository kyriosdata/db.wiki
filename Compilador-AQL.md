### Contexto

[AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html) (Archetype Query Language) é a linguagem de consulta baseada em arquétipos empregada pelos clientes para requisitar informações de saúde, independente do esquema empregado para armazenamento, ao HealthDB. Antes que uma sentença em AQL possa ser executada é necessário analisá-la sintática e semanticamente, dentre várias outras operações. Os módulos que compõem o AQL Compiler são ilustrados na figura abaixo.

![hdb-aql-compiler](https://cloud.githubusercontent.com/assets/1735792/22605132/b3833d9c-ea35-11e6-8fe6-54b133c55b21.png)

![hdb-compiler](https://cloud.githubusercontent.com/assets/1735792/21683780/0786c608-d342-11e6-9d77-d984b67e69d4.png)

As funções (processos) acima são implementados pelos componentes abaixo. Observe que várias funções foram agrupadas no componente Compilador AQL, assim como no componente Compilador RI. Esses componentes, por sua vez, são utilizados pelo Processador AQL, mas não diretamente, mas pelas interfaces correspondentes, o que assegura independência do HealthDB de versões desses compiladores. A intenção é a mesma com a interface IAdaptador, contudo, nessa figura, nem a interface nem o componente que a implementa estão conectados a outros elementos do HealthDB. Isso porque o fluxo de controle do Compilador RI para o Adaptador é distinto do fluxo de dados e executado por elemento além do escopo "compilação". Dito isso, o Adaptador foi mantido para identificar a implementação de todos os processos no diagrama de fluxo de dados acima. 

![hdb-compiler-components](https://cloud.githubusercontent.com/assets/1735792/21718290/b1890434-d3fd-11e6-8f9b-b439a6a05b9d.png)


### Objetivo

O presente projeto visa construir o compilador para AQL a ser utilizado pelo HealthDB. 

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