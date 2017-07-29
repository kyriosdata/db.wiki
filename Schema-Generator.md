### Contexto
Um arquétipo (ADL) é interpretado pelo HealthDB como um esquema lógico dos dados. Naturalmente, para que dados correspondentes possam ser armazenados e posteriormente recuperados é necessário converter um arquétipo (esquema lógico) em um esquema físico correspondente (atribuição do Schema Generator). 

O Schema Generator não faz uso de AQL diretamente, mas do formato BADL, produzido pelo [AQL Compiler](Compilador-ADL). Adicionalmente é necessário criar metadados que serão empregados para o gerador de consultas baseadas no esquema gerado por esse componente. 

O [email](http://lists.openehr.org/pipermail/openehr-technical_lists.openehr.org/2007-November/003133.html) abaixo, extraído das listas de discussão do openEHR fornece informações sobre o assunto:

```
As openEHR has no specification for a persistence model, there is no such
thing as a conformant DB schema.  At Ocean we have developed a DB schema
that is still evolving but this is transparent to any application as the API
is based on the openEHR Information Model.  We may explore alternate DB
schema's and even alternate data store technology, but again this will be
transparent to the application.
```
### Objetivo
Definição de um gerador de esquema físico a partir do esquema lógico registrado em um arquétipo (ADL). Dito de outra forma, 
deve-se receber uma sequência de caracteres correspondente a um arquétipo e produzir, como resultado, o esquema relacional para armazenar dados baseados no arquétipo de entrada.

### Metodologia
- Ambientação com o [modelo de referência](https://github.com/openEHR/java-libs) do openEHR. O armazenamento baseado no openEHR significa, no caso geral, armazenar qualquer que seja o objeto desse modelo. Naturalmente, espera-se que o espaço de "entrada" seja "bem menor", decorrente das restrições impostas por um arquétipo. 
- Identificação clara e precisa do problema. 
- Estratégia de solução. Por exemplo, uma estratégia decorrente para solucioná-lo seria propor de forma predefinida como armazenar cada uma das classes do MR. Outras estratégias podem ser definidas e, após a identificação clara do problema passaremos a trabalhar na estratégia de solução. Outra possibilidade é "estudar" e "compreender" o arquétipo de entrada em vez de definir como armazená-lo pelas suas partes (MR) (bottom-up). 