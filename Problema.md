### Se o HealthDB é a solução, qual é o problema?
```
_Armazenar informação em saúde definida por meio da ADL (arquétipos)._
```

Um requisito específico de um Sistema de Informação em Saúde (SIS) é o motivo da existência do HealthDB: o armazenamento, em particular, armazenar informação em saúde definida por meio da ADL (arquétipos) de tal forma a habilitar a execução eficiente de consultas em AQL.

O HealthDB oferece serviços de armazenamento de informação em saúde cujos detalhes de implementação são ocultados do SIS. Esse benefício é obtido pelo emprego do conceito de [arquétipo](https://github.com/kyriosdata/db/wiki/Arqu%C3%A9tipo), o HealthDB apenas o implementa. 

Adicionalmente, arquétipo é a base dos padrões de interoperabilidade definidos pela Portaria 2073 do Ministério da Saúde do Brasil. Isso significa que o SIS que faz uso do HealthDB também é "amigável" à interoperabilidade conforme percebida no Brasil. 

### Produtos com alguma similaridade...
- [EHRServer](http://cabolabs.com/en/projects). Fontes disponíveis [aqui](https://github.com/ppazos/cabolabs-ehrserver).
 