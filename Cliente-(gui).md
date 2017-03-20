### Contexto

Um SGBD é geralmente fornecido com um cliente gráfico por meio do qual administradores e desenvolvedores interagem com a instância do SGBD. Atualmente duas formas são comumente encontradas para aplicativos gráficos: web ou desktop. 

### Objetivo
Implementar versão web do cliente do HealthDB, o que inclui interface para interação por meio de dois atores: (a) auditor e (b) DBA/desenvolvedor. O primeiro deles tem foco na auditoria e o segundo tem interesse na edição e execução de consultas AQL. 

### Expectativa
A cada _commit_ que resulte em produto que passe pelos testes automáticos, a versão correspondente deve ser implantada, colocada em execução em _staging environment_, acessível pela internet, possivelmente em liberações a cada 2 horas, onde usuários anonimamente poderão interagir com o HealthDB, usando base de teste formada por dados fictícios. Nesse cenário, o acesso ao HealthDB, versão colocada à disposição de usuários, será utilizado por meio desse cliente gráfico.

### Requisitos
- Fazer uso da [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API-(Java)).

#### Links relevantes
- [SauceLabs[(https://saucelabs.com/) e [Selenium](http://www.seleniumhq.org/) para testes.
- [Ember & Electron](https://github.com/kyriosdata/db/wiki/Ember-vs-Electron)
- [Electron](http://electron.atom.io/) caso opção por versão desktop seja realizada.
- [H2](http://www.h2database.com/html/quickstart.html) cliente para exemplo
- Sistemas que incluem buscas baseadas em AQL: [EHRServer](http://cabolabs.com/en/projects); [EHRScape](https://github.com/handihealth/c4h_livecode/blob/master/docs/training/openehr_intro.md) e [Think!EHR](http://www.marand-think.com/).
- Extensiva lista de métodos para UX ([aqui](https://uxdesign.cc/ux-design-methods-deliverables-657f54ce3c7d#.k5lcj41zn)).
- Interação com o usuário: (a) papel e caneta; (b) possivelmente acompanhado de template [t1](http://www.uxforthemasses.com/wordpress/wp-content/uploads/2010/07/AP_Template_6_Up11.pdf) ou [t2](http://www.uxforthemasses.com/wordpress/wp-content/uploads/2010/07/AP_Template_1_Up1.pdf); (c) prototyping tool ([cara](https://www.axure.com/)); (d) [Mockups](https://www.mockplus.com), [Balsamiq](https://balsamiq.com/) e [InVisionApp](https://www.invisionapp.com) são as "mais fáceis e de grande qualidade"; (f) outras incluem JustInMind, Sketch, Adobe Experience Design, além de (g) free like [pencil](http://pencil.evolus.vn/).

### Entregáveis
- Projeto de interação da interface gráfica (também conhecido por wireframe,...). Existem vários clientes que podem ser consultados acerca do leiaute, cores e outros. Esse projeto deverá ser iterativo e incremental, no qual a primeira versão inclui apenas recursos básicos (sem "tanto auxílio para o responsável pela criação da consulta"). Versões posteriores deverão agregar funcionalidades com o propósito de assegurar "melhor" usabilidade.
