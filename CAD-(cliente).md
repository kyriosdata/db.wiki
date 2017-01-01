### Contexto

Um SGBD é geralmente fornecido com um cliente por meio do qual administradores e desenvolvedores interagem com a instância do SGBD. 

### Objetivo
Definição dos serviços oferecidos pelo cliente de administração e de desenvolvimento do HealthDB.

### Requisitos
- Interagir com o HealthDB por meio da [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API-(Java)).
- Edição, submissão e visualização dos resultados de consultas AQL. Ver exemplos do Think!EHR Explorer.
- Criação de contas de acesso (e permissões).
- Recurso como linguagem natural poderia ser relevante nesse contexto? Por exemplo, [wit.ai](https://wit.ai/).
- O que as estratégias como [Falcor](http://netflix.github.io/falcor/) e [GraphQL](http://graphql.org/) (veja imagem abaixo) podem fazer pelo cliente para execução de consultas AQL?
- Inserir dados (archetype-based)
- Cadastrar arquétipos
- Consultar e alterar configuração do HD
- Efetuar operações de manutenção como backup.
- Monitoramento da instância.

#### Links relevantes
- [Falcor](http://netflix.github.io/falcor/)
- [GraphQL](http://graphql.org/)

![image](https://cloud.githubusercontent.com/assets/1735792/19311280/0ba232f2-9064-11e6-83f6-3176d8ff3d20.png)