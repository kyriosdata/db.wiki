### Descrição

[ADL](http://openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) (Archetype Definition Language) é a linguagem empregada para registrar arquétipos, que definem os modelos de informação que servem de entrada para o armazenamento de dados pelo HealthDB. Antes que um arquétipo registrado pela ADL possa ser tratado pelo HealthDB é necessário analisá-lo sintática e semanticamente e produzir a representação interna correspondente, que independe da "forma" como essa entrada será tratada pelo HealthDB. Conforme ilustrado na figura abaixo, significa contemplar os componentes: lexer, parser, analisador semântico e otimizador. Observe que os componente "gerador de código" e "otimizador" não fazem parte do compilador, apesar de exibidos na figura abaixo.

![image](https://cloud.githubusercontent.com/assets/1735792/21565716/5ac1dd04-ce82-11e6-98b8-048827786cc0.png)

### Objetivo

O presente projeto visa construir o compilador para ADL a ser utilizado pelo HealthDB e inclui a definição da representação interna.

#### Requisitos
- A definição da representação interna deve "facilitar" o consumo do conteúdo de um arquivo ADL para processamento automático.