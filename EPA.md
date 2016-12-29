### Descrição

[AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html) (Archetype Query Language) é a linguagem de consulta baseada em arquétipos. Antes que uma sentença em AQL possa ser executada é necessário analisá-la sintática e semanticamente. Caso a análise seja positiva, então é convertida no plano de execução correspondente, ou EPA (Execution Plan for AQL). 

### Objetivo

O presente projeto visa produzir um plano de execução otimizado para consultas AQL. A entrada é uma consulta AQL, a saída é um plano de execução dessa consulta AQL, ou EPA. 