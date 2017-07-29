#### Contexto
Uma consulta em AQL resulta em uma representação interna correspondente produzida pelo compilador de AQL (BAQL). A representação interna reflete a intenção da consulta, independente da execução real, que dependen da _storage engine_ utilizada. Em consequência, é necessário, em conformidade com o esquema de dados gerado a partir da ADL em questão, produzir a consulta correspondente para a _storage engine_ usada.

#### Objetivo
Produzir o "conversor" da representação interna de uma consulta AQL em consulta equivalente a ser executada pela _storage engine_ e o esquema correspondente. 