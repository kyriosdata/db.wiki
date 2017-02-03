### Descrição

[ADL](http://openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) (Archetype Definition Language) é a linguagem empregada para registrar arquétipos, que definem os modelos de informação que são armazenadas pelo HealthDB. Antes que um arquétipo registrado em ADL possa ser tratado pelo HealthDB é necessário analisá-lo sintática e semanticamente, além de produzir a representação interna correspondent. 

A execução dessas análises e a geração da representação interna é responsabilidade distribuída entre vários módulos: lexer, parser e semantic analysis.

![image](https://cloud.githubusercontent.com/assets/1735792/21565716/5ac1dd04-ce82-11e6-98b8-048827786cc0.png)

### Objetivo

O presente projeto visa construir o compilador para ADL a ser utilizado pelo HealthDB e inclui a definição da representação interna.

#### Requisitos
- A definição da representação interna deve "facilitar" o consumo do conteúdo de um arquivo ADL para processamento automático.