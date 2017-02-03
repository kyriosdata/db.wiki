### Contexto

Um SGBD é geralmente fornecido com um cliente por meio do qual administradores e desenvolvedores interagem com a instância do SGBD. 

### Objetivo
Definição dos serviços "clássicos" oferecidos pelo cliente de administração e de desenvolvimento do HealthDB. Por "clássico" entenda um serviço que NÃO inclui formas diferenciadas de interação como [AR/VR](https://github.com/kyriosdata/db/wiki/AR-VR) e [Bot](https://github.com/kyriosdata/db/wiki/Bot). Por outro lado, é esperado que o usuário possa emitir consultas baseadas em [palavras chave](https://github.com/kyriosdata/db/wiki/Palavras-chave). 

Observe que o objetivo não inclui a implementação. Estão previstas duas: uma gráfica ([gui](https://github.com/kyriosdata/db/wiki/Cliente-(gui))) e outra textual ([console](https://github.com/kyriosdata/db/wiki/Cliente-(console)). 

### Requisitos
- Interagir com o HealthDB por meio da [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API-(Java)).
- Edição, submissão e visualização dos resultados de consultas AQL e consultas baseadas em palavras chave. Ver exemplos do Think!EHR Explorer.
- Criação de contas de acesso (e permissões).
- O que as estratégias como [Falcor](http://netflix.github.io/falcor/) e [GraphQL](http://graphql.org/) (veja imagem abaixo) podem fazer pelo cliente para execução de consultas AQL?
- Inserir dados (archetype-based)
- Cadastrar arquétipos
- Consultar e alterar configuração do HD
- Efetuar operações de manutenção como backup.
- Monitoramento da instância.

#### Links relevantes
- [Falcor](http://netflix.github.io/falcor/)
- [GraphQL](http://graphql.org/)
- [Templates](https://wrapbootstrap.com/)

![image](https://cloud.githubusercontent.com/assets/1735792/19311280/0ba232f2-9064-11e6-83f6-3176d8ff3d20.png)