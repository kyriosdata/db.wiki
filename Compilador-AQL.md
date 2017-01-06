### Contexto

[AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html) (Archetype Query Language) é a linguagem de consulta baseada em arquétipos empregada pelos clientes para requisitar informações de saúde, independente do esquema empregado para armazenamento, ao HealthDB. Antes que uma sentença em AQL possa ser executada é necessário analisá-la sintática e semanticamente, dentre várias outras operações, conforme ilustrado no diagrama de fluxo de dados abaixo. 

![hdb-compiler](https://cloud.githubusercontent.com/assets/1735792/21683780/0786c608-d342-11e6-9d77-d984b67e69d4.png)

As funções (processos) acima são implementados pelos componentes abaixo. Observe que várias funções foram agrupadas no componente Compilador AQL, assim como no componente Compilador RI. Esses componentes, por sua vez, são utilizados pelo Processador AQL. 

![hdb-compiler-components](https://cloud.githubusercontent.com/assets/1735792/21718050/df0fce4e-d3fb-11e6-89be-3855b0e1df02.png)


### Objetivo

O presente projeto visa construir o compilador para AQL a ser utilizado pelo HealthDB. 

#### Passos
- P1. Erros léxicos e sintáticos. Parser recebe a consulta AQL, conforme fornecida, e monta a Árvore Sintática (AS).
- P2. Validação semântica. AS é validada (_semantic checking_) pelo preprocessador:
 - Arquétipos referenciados devem estar "cadastrados".
 - _Paths_ referenciados validados.
 - Usos dos atributos.
 - Verificação de tipos. 
- P3. Gerador do plano lógico (representação interna).
- P4. Otimizador do plano lógico (reescrita da representação interna).

#### Links relevantes
- [Antlr](http://www.antlr.org/)
- [JavaCC](http://javacc.org/)
- [SableCC](http://www.sablecc.org/)