## Descrição

[ADL](http://openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) (Archetype Definition Language) é a linguagem empregada para registrar arquétipos, que definem os modelos de informação. Um arquétipo é a unidade básica de definição de informações armazenadas pelo HealthDB. Antes que um arquétipo registrado em ADL possa ser tratado pelo HealthDB é necessário analisá-lo sintática e semanticamente, além de produzir a representação interna correspondente, no formato BADL (_Binary ADL_). O principal consumidor de BADL é o [Schema Generator](Schema-Generator).

A execução dessas análises e a geração da representação interna é responsabilidade distribuída entre vários módulos, ocnforme ilustrado no diagrama abaixo.

![hdb-adl-compiler](https://cloud.githubusercontent.com/assets/1735792/22605761/70d30d30-ea38-11e6-93c5-db7365a34369.png)

## Objetivo

Definir o formato BADL (_Binary ADL_) e construir o compilador ADL, que converte a definição de um arquétipo registrado em ADL no correspondente código em BADL. 

## Orientações para o projeto
- Deve ser produzido o aplicativo **adlc** (ADL compiler). 
- A definição da representação interna deve "otimizar" o consumo de instruções.
- Deve existir um mecanismo que permita o consumo de BADL para facilitar verificações (possivelmente uma versão textual). 

## Links relevantes
- [Archie](https://github.com/openehr/archie)
- [ADL2](https://github.com/openEHR/adl2-core/)