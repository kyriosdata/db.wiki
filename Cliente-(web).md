### Descrição

Um SGBD é geralmente fornecido com um cliente gráfico por meio do qual administradores e desenvolvedores interagem com a instância do SGBD. Embora a referência é para um aplicativo web (via browser), a alternativa desktop também é possível, conforme a ser decidido por [Ember & Electron](https://github.com/kyriosdata/db/wiki/Ember-vs-Electron).

### Objetivo
Definir e desenvolver um cliente gráfico oferecido por meio de aplicação web com a qual um desenvolvedor ou administrador de uma instância do HealthDB realiza operações típicas de desenvolvimento ou administração. O cliente irá interagir com o HealthDB por meio da [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API-(Java)).

### Requisitos
- Execução de consultas AQL. Ver exemplos do Think!EHR Explorer.
- Criação de contas de acesso (e permissões).
- Recurso como linguagem natural poderia ser relevante nesse contexto? Por exemplo, [wit.ai](https://wit.ai/).
- O que as estratégias como [Falcor](http://netflix.github.io/falcor/) e [GraphQL](http://graphql.org/) (veja imagem abaixo) podem fazer pelo cliente para execução de consultas AQL?
- Inserir dados (archetype-based)
- Cadastrar arquétipos
- Consultar e alterar configuração do HD
- Efetuar operações de manutenção como backup.
- Monitoramento da instância.

#### Links relevantes
- [Electron](http://electron.atom.io/) caso opção por versão desktop seja realizada.
- [Falcor](http://netflix.github.io/falcor/)
- [GraphQL](http://graphql.org/)

![image](https://cloud.githubusercontent.com/assets/1735792/19311280/0ba232f2-9064-11e6-83f6-3176d8ff3d20.png)