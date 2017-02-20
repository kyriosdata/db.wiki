### Descrição
[CODEC](https://en.wikipedia.org/wiki/Codec) é um dispositivo ou programa para codificar e decodificar um _stream_ de dados digitais ou um sinal. Um _codec_ realiza a codificação para transmissão ou armazenamento, possivelmente em formato criptografado. A função de decodificação do _codec_ realiza a operação inversa, disponibilizando os dados no formato original, próprio para o uso pretendido.

Apesar do volume significativo de informação em saúde para ser armazenada e transmitida não é conhecido um _codec_ específico para o domínio específico da saúde empregando o modelo de referência do openEHR. Acredita-se que um _codec_ específico possa apresentar melhores resultados que um genérico.

### Objetivo
O presente projeto visa definir e desenvolver um _codec_ para atender grafos de objetos baseados no modelo de referência do  openEHR. Deverá ser providenciada extensa experimentação da implementação com o propósito de fornecer indicadores acerca do comportamento da implementação nas perspectivas de memória e CPU. 

### Entregáveis
- Estratégia a ser utilizada pelo _codec_. Deve considerar desempenho de operação, capacidade de compressão e dificuldade de implementação.
- Implementação da estratégia. 
- _Benchmark_ para verificação de alternativas de implementação.

### Requisitos
- Primeiros quatro bytes identificam o tipo do arquivo (HealthDB) (HDB) seguido de um byte para identificar a versão (V).
- _Demais requisitos vão aqui..._

```
+--------+
|H D B V |
+--------+
```

#### Links relevantes
- [Hollow](http://hollow.how/)
- [Avro](http://avro.apache.org/)
- [Kryo](https://github.com/EsotericSoftware/kryo)
- [Data serialization formats comparison](https://en.wikipedia.org/wiki/Comparison_of_data_serialization_formats)
- [WiredTiger](http://source.wiredtiger.com/2.8.0/index.html)

#### Equipe
- Douglas (douglasmfreitas@gmail.com)