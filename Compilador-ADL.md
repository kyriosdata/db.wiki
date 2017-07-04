### Descrição

[ADL](http://openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) (Archetype Definition Language) é a linguagem empregada para registrar arquétipos, que definem os modelos de informação. Um arquétipo é a unidade básica de definição de informações armazenadas pelo HealthDB. Antes que um arquétipo registrado em ADL possa ser tratado pelo HealthDB é necessário analisá-lo sintática e semanticamente, além de produzir a representação interna correspondente, no formato BADL (_Binary ADL_). 

A execução dessas análises e a geração da representação interna é responsabilidade distribuída entre vários módulos, ocnforme ilustrado no diagrama abaixo.

![hdb-adl-compiler](https://cloud.githubusercontent.com/assets/1735792/22605761/70d30d30-ea38-11e6-93c5-db7365a34369.png)

### Objetivo

O presente projeto visa definir o formato BADL (_Binary ADL_) e construir o compilador ADL, que transforma sentença em ADL recebida como entrada em código BADL equivalente.

#### Requisitos
- A definição da representação interna deve "facilitar" o consumo do conteúdo de um arquivo ADL para processamento automático.