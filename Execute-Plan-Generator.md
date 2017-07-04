#### Contexto
Uma consulta em AQL resulta em uma representação interna correspondente produzida pelo compilador de AQL. A representação interna reflete a intenção da consulta, independente da execução real, propriamente dita, a ser realizada pelo _storage engine_. Em consequência, é necessário, em conformidade com o esquema de dados gerado a partir da AQL, produzir a consulta correspondente para a _storage engine_ usada.

#### Objetivo
Produzir o "conversor" da representação interna de uma consulta AQL em consulta equivalente a ser executada pela _storage engine_ e o esquema correspondente. 