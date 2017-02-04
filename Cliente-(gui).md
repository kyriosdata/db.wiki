### Contexto

Um SGBD é geralmente fornecido com um cliente gráfico por meio do qual administradores e desenvolvedores interagem com a instância do SGBD. Atualmente duas formas são comumente encontradas para aplicativos gráficos: web ou desktop. O esforço inferior na perspectiva operacional faz a versão web ser preferida. 

### Objetivo
Implementar versão web do [cliente](https://github.com/kyriosdata/db/wiki/CAD-(cliente)) do HealthDB. 

### Expectativa
A cada _commit_ que resulte em produto que passe pelos testes automáticos, a versão correspondente deve ser implantada, colocada em execução em _staging environment_, acessível pela internet, possivelmente em liberações a cada 2 horas, onde usuários anonimamente poderão interagir com o HealthDB, usando base de teste formada por dados fictícios. Nesse cenário, o acesso ao HealthDB, versão colocada à disposição de usuários, será utilizado por meio desse cliente gráfico.

### Requisitos
- Fazer uso da [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API-(Java)).
- O que as estratégias como [Falcor](http://netflix.github.io/falcor/) e [GraphQL](http://graphql.org/) (veja imagem abaixo) podem fazer pelo cliente para execução de consultas AQL?

#### Links relevantes
- [Ember & Electron](https://github.com/kyriosdata/db/wiki/Ember-vs-Electron)
- [Electron](http://electron.atom.io/) caso opção por versão desktop seja realizada.
- [Falcor](http://netflix.github.io/falcor/)
- [GraphQL](http://graphql.org/)

![image](https://cloud.githubusercontent.com/assets/1735792/19311280/0ba232f2-9064-11e6-83f6-3176d8ff3d20.png)