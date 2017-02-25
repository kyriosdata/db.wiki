### Contexto
Há significativo esforço pertinente à usabilidade no Programa HealthDB. Parte dele está associado à própria apresentação do HealthDB ([portal](https://github.com/kyriosdata/db/wiki/Portal-(identidade-visual))), enquanto aqueles abaixo estão associados aos entregáveis do programa.

Conforme o [diagrama](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB#vis%C3%A3o-do-contexto) de contexto de sistema, atores humanos interagem com o HealthDB. Adicionalmente, o [SISB](https://github.com/kyriosdata/db/wiki/SISB) também oferece serviços consumidos por usuários humanos. Em consequência, é necessário fornecer os aplicativos por meio dos quais tais interações ocorrem.

### Objetivo
Definição da interface com os usuários (serviços a serem oferecidos aos atores humanos) e a correspondente implementação.

Estão previstas duas implementações da interface com usuários para o HealthDB: uma gráfica ([gui](https://github.com/kyriosdata/db/wiki/Cliente-(gui))) e outra textual ([console](https://github.com/kyriosdata/db/wiki/Cliente-(console))). Em ambos os casos é esperado que o usuário possa emitir consultas baseadas em [palavras chave](https://github.com/kyriosdata/db/wiki/Palavras-chave). Naturalmente, a definição da interface "completa" depende dos requisitos a serem satisfeitos pelo HealthDB. Pode-se antecipar, contudo, algumas necessidades como a de exibição de um arquétipo (em ADL) assim como dos dados correspondentes. Noutras palavras, a [visualização](https://github.com/kyriosdata/db/wiki/Visualiza%C3%A7%C3%A3o) de informações baseadas em arquétipos, inclusive as consultas.

Uma única interface gráfica é prevista para o [SISB](https://github.com/kyriosdata/db/wiki/SISB). Contudo, essa interface deve considerar outras questões como a edição/visualização de informações baseadas em arquétipos ([UX arquétipos](https://github.com/kyriosdata/db/wiki/UX-arqu%C3%A9tipos)) e o desenvolvimento de interfaces de forma [segura](https://github.com/kyriosdata/db/wiki/UX-seguran%C3%A7a) (necessidade inerente a qualquer SIS).

Acredita-se como relevante a investigação de formas diferenciadas de interação como [AR/VR](https://github.com/kyriosdata/db/wiki/AR-VR) e [Bot](https://github.com/kyriosdata/db/wiki/Bot). Embora não sejam contempladas na implementação, devem produzir entregáveis específicos que forneçam uma eventual orientação a ser considerada em posterior implementação.

### Entregáveis
- Definição da interface com os usuários humanos. Inclui a definição das tarefas e das informações fornecidas pelo usuário e recebidas.
- Implementações [gui](https://github.com/kyriosdata/db/wiki/Cliente-(gui)) e [console](https://github.com/kyriosdata/db/wiki/Cliente-(console)).
- Análise e possíveis recomendações para o eventual emprego de formas alternativas de interação. Em particular, [AR/VR](https://github.com/kyriosdata/db/wiki/AR-VR) e [Bot](https://github.com/kyriosdata/db/wiki/Bot).

### Requisitos preliminares
- Edição, submissão e visualização dos resultados de consultas AQL e consultas baseadas em palavras chave. Ver exemplos do Think!EHR Explorer.
- Criação de contas de acesso (e permissões).
- Inserir dados (archetype-based)
- Cadastrar arquétipos
- Consultar e alterar configuração do HD
- Efetuar operações de manutenção como backup.
- Monitoramento da instância.
- Interagir com o HealthDB por meio da [HealthDB API](https://github.com/kyriosdata/db/wiki/HealthDB-API-(Java)).
- O que as estratégias como [Falcor](http://netflix.github.io/falcor/) e [GraphQL](http://graphql.org/) (veja imagem abaixo) podem fazer pelo cliente para execução de consultas AQL?

#### Links relevantes
- [Falcor](http://netflix.github.io/falcor/)
- [GraphQL](http://graphql.org/)
- [Templates](https://wrapbootstrap.com/)