### Contexto

Embora o HealthDB permita a execução de consultas AQL, o que é valioso para desenvolvedores, os usuários típicos de um Sistema de Informação em Saúde (SIS) são profissionais de saúde, nem todos ambientados ou propensos a fazer uso de AQL. Convém destacar que a base de profissionais de saúde é ampla, formada por enfermeiros, psicólogos, médicos e odontólogos, dentre muitos outros. Em consequência, é desejável a definição de mecanismos de mais alto nível por meio dos quais tais profissionais podem realizar consultas além daquelas previamente definidas pelo SIS que eles empregam. 

### Objetivo

O presente projeto visa a definição e o desenvolvimento de um componente de software que recebe como entrada palavras- chave, dentre outras informações, e produz como saída uma consulta AQL "aproximada".

### Entregáveis

- Componente conversor de palavras-chave em AQL.
- Experimentos que fornecem evidências da eficácia do componente.

### Requisitos
- Detecção de [Voynich](https://en.wikipedia.org/wiki/Voynich_manuscript) textos (palavras chave sem sentido). 
- Recurso como linguagem natural poderia ser relevante nesse contexto? Por exemplo, [wit.ai](https://wit.ai/).