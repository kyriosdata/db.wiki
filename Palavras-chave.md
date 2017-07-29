### Contexto

O acesso à informação em saúde por meio da AQL é uma característica fundamental para profissionais de saúde e para a produção de sistemas de informação interoperáveis. Contudo, os profissionais de saúde precisam ser treinados para fazer uso de AQL. Convém destacar que a base de profissionais de saúde é ampla, formada por enfermeiros, psicólogos, médicos e odontólogos, dentre muitos outros. Em consequência, é desejável a definição de mecanismos de mais alto nível por meio dos quais tais profissionais podem realizar consultas além daquelas previamente definidas pelo SIS que eles empregam. 

### Objetivo

Definir e desenvolver um componente de software cuja função é converter 
palavras-chave em uma ou mais consultas AQL. Ou seja, um componente que recebe como entrada uma lista de palavras (sequências de caracteres) e fornece como saída, uma ou mais consultas em AQL. Cada consulta em AQL também é uma sequência de caracteres. Naturalmente, quanto "mais próxima" a consulta AQL da "intenção" pretendida pela lista de palavras de entrada, melhor é considerado o resultado produzido pelo componente. 

O resultado esperado é denominado de [ArchetypeBot](http://archetypebot.site).

### Entregáveis

- Componente conversor de palavras-chave em AQL.
- Experimentos que fornecem evidências da eficácia do componente. O que é "eficácia", nesse contexto, também deve ser definido.

### Requisitos
- Alguns termos relevantes para busca literária inicial: Steineer trees, Keymantic e outros. Há projetos orientados pelo Prof. João Carlos no INF.
- Detecção de [Voynich](https://en.wikipedia.org/wiki/Voynich_manuscript) textos (palavras chave sem sentido). 
- Recurso como linguagem natural poderia ser relevante nesse contexto? Por exemplo, [wit.ai](https://wit.ai/).

### Metodologia
- Ambientação com arquétipos. Centenas de exemplos estão disponíveis no [CKM](http://openehr.org/ckm).
- Ambientação com o [modelo de referência](https://github.com/openEHR/java-libs) do openEHR. 

### Links relevantes
- [EHR query language EQL - a query language for archetype-based health records](https://www.ncbi.nlm.nih.gov/pubmed/17911747)
- [Implementing High-Level Query Language Interfaces for
Archetype-Based Electronic Health Records Database](https://pdfs.semanticscholar.org/7a64/8a1b7bb4b47eed55601af914d2f366e7ce21.pdf)