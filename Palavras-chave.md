### Contexto

Embora o HealthDB permita a execução de consultas AQL, o que é valioso para desenvolvedores, os usuários típicos de um Sistema de Informação em Saúde (SIS), os profissionais de saúde, provavelmente não estarão ambientados o suficiente com AQL para criar consultas nessa linguagem. Convém destacar que a base de profissionais de saúde é ampla, formada por enfermeiros, psicólogos, médicos e odontólogos, dentre muitos outros. Em consequência, é desejável a definição de mecanismos de mais alto nível por meio dos quais tais profissionais podem realizar consultas além daquelas previamente definidas pelo SIS que eles farão uso. 

### Objetivo

O presente projeto visa a definição e o desenvolvimento de um componente de software que recebe como entrada "palavras chave" e produz como saída uma consulta AQL correspondente. 

### Entregáveis

- Componente conversor de "palavras chave" em AQL.
- Experimentos que fornecem evidências da eficácia do componente.

### Requisitos
- Detecção de [Voynich](https://en.wikipedia.org/wiki/Voynich_manuscript) textos (palavras chave sem sentido). 
- Recurso como linguagem natural poderia ser relevante nesse contexto? Por exemplo, [wit.ai](https://wit.ai/).