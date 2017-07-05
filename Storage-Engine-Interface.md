### Contexto
O armazenamento e a recuperação de dados baseados em arquétipos pode-se beneficiar da longa e sólida história dos bancos de dados relacionais. Contudo, essa não é a única opção. Um banco NoSQL ou até uma implementação "nativa" pode ser utilizada.  A independência (ou isolamento) do serviço de armazenamento empregado é a função da _Storage Engine Interface_. Dessa forma, ao fazer uso dessa interface, o HealthDB mantém independência da _storage engine_ empregada. De fato, implementações distintas podem ser utilizadas, o que facilita não apenas a experimentação mas também a evolução do HealthDB. 

### Implementação
A implementação dessa interface cabe a outra camada. Consulte a [Storage Layer](https://github.com/kyriosdata/db/wiki/Storage-layer) para detalhes.
