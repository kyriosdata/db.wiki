#### Contexto
O HealthDB possui entradas/saídas bem definidas. Convencionalmente usam-se os mecanismos "padrão" para exibi-los. Por exemplo, pode-se usar um mapa mental para representar a informação de um arquétipo (ADL) ou a própria representação textual. Editores de ADL, por exemplo, apresentam mecanismos para exibir e consultar informação pertinente a um arquétipo.

#### Objetivo
Analisar recursos de visualização para ADL e AQL atualmente empregados seguida da definição de proposta inovadora com o objetivo de "facilitar a compreensão" de especificações nessas linguagens. Ainda deve ser consideradas tabelas, produzidas pelos resultados da execução de consultas AQL e de grafos de objetos baseados no modelo de referência do openEHR.

#### Entregáveis
- Proposta de visualização de ADL, AQL, Tabelas e grafos de objetos baseados no modelo de referência do openEHR.
- Implementação da proposta de visualização.

#### Estratégia
- Identificar propostas de visualização de consultas AQL (similar a SQL). Talvez uma simples "reescrita" da consulta (com tabulação como [aqui](http://www.dpriver.com/pp/sqlformat.htm) com saída em HTML) ou por meio de uma árvore.
- Identificar propostas de visualização de arquétipos em ADL. Um conjunto significativo de exemplos está disponível no próprio [CKM](http://openehr.org/ckm) por meio das suas várias "tabs".
- Identificar propostas de visualização de tabelas (colunas e linhas).
- Identificar propostas de visualização de grafos de objetos baseados no MR do openEHR.
- Seleção do formato de visualização (PDF, SVG, HTML, dot, graphml, JavaScript, ...).
- Seleção da ferramenta que irá gerar a saída no formato identificado (item acima).

#### Links relevantes
- [Bibliotecas](http://abeautifulwww.com/2008/09/08/20-useful-visualization-libraries/)
- [D3](https://d3js.org/)
- [Gephi](https://gephi.org/)
- [GraphStream](http://graphstream-project.org/)
- [Graphviz](http://www.graphviz.org/).