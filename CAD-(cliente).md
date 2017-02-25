### Contexto

Conforme o [diagrama](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-do-contexto) de contexto de sistema, atores humanos interagem com o HealthDB. Em consequência, é necessário fornecer os aplicativos por meio do qual essa interação ocorre.

### Objetivo
Definição dos serviços a serem oferecidos aos atores humanos e a correspondente implementação. Estão previstas duas implementações dos serviços: uma gráfica ([gui](https://github.com/kyriosdata/db/wiki/Cliente-(gui))) e outra textual ([console](https://github.com/kyriosdata/db/wiki/Cliente-(console)). Adicionalmente, é esperado que o usuário possa emitir consultas baseadas em [palavras chave](https://github.com/kyriosdata/db/wiki/Palavras-chave). 

Adicionalmente, acredita-se como relevante a investigação de formas diferenciadas de interação como [AR/VR](https://github.com/kyriosdata/db/wiki/AR-VR) e [Bot](https://github.com/kyriosdata/db/wiki/Bot).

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