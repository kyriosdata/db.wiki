### Descrição

Consultas AQL podem resultar em "projeções" (dados em forma de tabelas). Em consequência, além de respostas baseadas em um arquétipo (árvore), é possível o retorno baseado em tabelas. Em consequência, torna-se necessário oferecer ao programador uma variante de [ResultSet](https://docs.oracle.com/javase/7/docs/api/java/sql/ResultSet.html) para recuperação dessas informações produzidas pela execução de uma consulta AQL. Adicionalmente, outros formatos podem ser utilizados: simples vetor de objetos (JSON).

### Objetivo

Analisar possíveis respostas de consultas AQL e propor encapsulamento da resposta em estrutura similar ao convencional ResultSet para informações em tabelas seguida da implementação correspondente. Convém observar que o presente projeto não inclui a execução de uma consulta AQL (assunto de outro projeto), mas a definição e implementação de estrutura por meio da qual um desenvolvedor terá acesso ao resultado produzido por uma consulta AQL.

### Entregáveis

- Implementação de proposta de encapsulamento de resposta produzida por consulta AQL. 