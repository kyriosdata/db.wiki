### Descrição

Arquétipos são modelos de informação clínica formalmente definidos. Isso assegura conteúdo não ambíguo para dados baseados em arquétipos. Centenas de arquétipos predefinidos podem ser encontrados na base do [CKM](http://openehr.org/ckm). Contudo, um arquétipo não inclui nenhuma informação pertinente à usabilidade, ou seja, orientação acerca de como uma interface gráfica de qualidade poderia ser automaticamente gerada tanto para exibir informação quanto para entrada de informação baseada em um dado arquétipo. Melhor que a orientação seria a definição de um objeto de interação correspondente a cada arquétipo.

Para auxiliar a elaboração de SIS, um conjunto de "views" predefinidas pode ser fornecido para cada arquétipo disponível no CKM. Ou seja, um conjunto de objetos de interação previamente estabelecidos para cada arquétipo. Esses objetos permitem a entrada e a consulta das informações referentes ao arquétipo. 

Dessa forma, a geração de interface gráfica para exibir dados ou "criar" dados baseados em arquétipos seria automaticamente gerada com a escolha de uma proposta de interação para os arquétipos em questão. 

### Objetivo

Criar mecanismo para "acoplar" a um arquétipo, assim como uma folha de estilo se aplica a uma página HTML, para fornecer orientações para a geração de interface gráfica de qualidade, empregando o _framework_ Ember, de forma automática.

### Entregáveis
- Um "objeto de interação" proposto para cada um dos arquétipos selecionados.
- Documentação de uso de cada objeto de interação.
- Os itens acima deve ser produzidos para:
 - Web (Ember)
 - Android
 - iOS

### Links relevantes
- [flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/).
- [Ember](http://emberjs.com/)