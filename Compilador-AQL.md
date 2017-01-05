### Descrição

[AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html) (Archetype Query Language) é a linguagem de consulta baseada em arquétipos empregada pelo HealthDB. Antes que uma sentença em AQL possa ser executada é necessário analisá-la sintática e semanticamente e, por último, produzir a representação interna correspondente, que independe da "máquina de armazenamento" empregada para executá-la. Conforme ilustrado na figura abaixo, significa contemplar os componentes: lexer, parser, analisador semântico e otimizador.  

![image](https://cloud.githubusercontent.com/assets/1735792/21565716/5ac1dd04-ce82-11e6-98b8-048827786cc0.png)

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