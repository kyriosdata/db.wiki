## Objetivos e escopo
> * Definir e desenvolver o HealthDB.
> * Desenvolver um estudo de caso.

##### Definir o HealthDB
O contrato bem-definido entre o HealthDB e o mundo exterior (ou clientes) é caracterizado com precisão por duas linguagens: _Archetype Definition Language_ ([ADL](http://openehr.org/releases/AM/latest/docs/ADL2/ADL2.html)) e _Archetype Query Language_ ([AQL](http://openehr.org/releases/QUERY/latest/docs/AQL/AQL.html)). 

A ADL é uma linguagem empregada para definir formalmente informação em saúde. Quando se usa a ADL, o escopo da informação em saúde é um conceito em saúde, por exemplo, pressão arterial, e o resultado do registro das informações pertinentes à pressão arterial é um arquétipo. Por outro lado, a AQL é a linguagem empregada para realizar operações de consulta sobre informações em saúde registradas por meio de arquétipos, ou seja, por meio da ADL.   

O HealthDB oferece serviços para a definição de informações em saúde por meio de arquétipos (registrados na linguagem ADL), armazenamento de informação em saúde em conformidade com arquétipos e, consulta das informações registradas por meio da linguagem de consulta AQL. 

Esse contrato visa eliminar um [problema](https://github.com/kyriosdata/db/wiki/Problema), e tal perspectiva funcional precisa ser complementada com exigências de qualidade (requisitos "não funcionais"), resultando na especificação de [requisitos](https://github.com/kyriosdata/db/wiki/Requisitos), alguns obtidos por meio de iniciativas de inovação.

##### Desenvolver o HealthDB
Inclui a realização de experimentos ([pesquisa](https://github.com/kyriosdata/db/wiki/Pesquisa)) e de desenvolvimento de software. O desenvolvimento está organizado em função da [arquitetura](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB) de software e, em particular, as unidades de implementação estão agrupadas em camadas (_layers_).

##### Estudo de caso
O Sistema de Informação em Saúde Bucal ([eSaudeBucal](https://github.com/kyriosdata/sisb)) é um sistema de Informação selecionado como estudo de caso de aplicação do HealthDB.

## Organização
A [arquitetura corporativa](https://github.com/kyriosdata/db/wiki/Arquitetura-corporativa) identifica o ambiente no qual existe o [problema](https://github.com/kyriosdata/db/wiki/Problema) que é o motivo da existência do HealthDB. A [visão geral](https://github.com/kyriosdata/db/wiki/Vis%C3%A3o-geral), o presente texto, fornece um índice para as bases desse esforço. 

As demais estão contidas no espaço da solução. Talvez a  principal delas delas seja a [arquitetura](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB) do HealthDB, pois estabelece uma proposta de _design_ para o problema, definido como um arranjo de vários elementos.

#### Arquitetura
- [Arquitetura corporativa](https://github.com/kyriosdata/db/wiki/Arquitetura-corporativa)
- [Arquitetura HealthDB](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB)
- [Arquiteturas SISs](https://github.com/kyriosdata/db/wiki/Arquitetura-de-SIS)
- [Arquiteturas NoSQL](https://github.com/kyriosdata/db/wiki/Arquiteturas-NoSQL)
- [Arquiteturas SQL](https://github.com/kyriosdata/db/wiki/Arquiteturas-SQL)

#### Integração com serviços e dados
Domínio das questões de integração com serviços já disponíveis e que oferecem acesso a ou são o destino de informações em saúde no Brasil.

- [CID-10](https://github.com/kyriosdata/db/wiki/CID-10)
- [CNES](https://github.com/kyriosdata/db/wiki/CNES)
- [CNS](https://github.com/kyriosdata/db/wiki/CNS)
- [e-SUS AB](https://github.com/kyriosdata/db/wiki/e-SUS-AB)
- [Horus](https://github.com/kyriosdata/db/wiki/Horus)
- [SIGTAP](https://github.com/kyriosdata/db/wiki/SIGTAP)
- [SNOMED-CT](https://github.com/kyriosdata/db/wiki/SNOMED-CT)

#### Experiência do usuário
- [AR/VR](https://github.com/kyriosdata/db/wiki/AR-VR)
- [Ember](https://github.com/kyriosdata/db/wiki/Ember)
- [Palavras chave](https://github.com/kyriosdata/db/wiki/Palavras-chave)
- [UX arquétipos](https://github.com/kyriosdata/db/wiki/UX-arqu%C3%A9tipos)
- [UX segurança](https://github.com/kyriosdata/db/wiki/UX-seguran%C3%A7a)

#### Governança e gerenciamento
- [Documentação](https://github.com/kyriosdata/db/wiki/Documenta%C3%A7%C3%A3o)
- [Entrega contínua](https://github.com/kyriosdata/db/wiki/Entrega-cont%C3%ADnua)
- [Governança](https://github.com/kyriosdata/db/wiki/Governan%C3%A7a-HealthDB)
- [Infraestrutura](https://github.com/kyriosdata/db/wiki/Infraestrutura)
- [Portal](https://github.com/kyriosdata/db/wiki/Portal)

#### Experimentos

- [Hardware](https://github.com/kyriosdata/db/wiki/Hardware)
- [Petabytes](https://github.com/kyriosdata/db/wiki/Petabytes)
- [Relatórios](https://github.com/kyriosdata/db/wiki/Relat%C3%B3rios)
- [SO](https://github.com/kyriosdata/db/wiki/SO)
- [WebAssembly](https://github.com/kyriosdata/db/wiki/WebAssembly)


#### Segurança
- [Autenticação & Autorização](https://github.com/kyriosdata/db/wiki/Autentica%C3%A7%C3%A3o-e-Autoriza%C3%A7%C3%A3o-(A2))
- [Certificado digital](https://github.com/kyriosdata/db/wiki/Certificado-digital)
- [Segurança do paciente](https://github.com/kyriosdata/db/wiki/Seguran%C3%A7a-do-paciente)
- [SGCN](https://github.com/kyriosdata/db/wiki/SGCN)
