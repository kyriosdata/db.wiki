A _Application Layer_ reúne os módulos que implementam a recepção das requisições e o encaminhamento para execução. Essa camada também é responsável pelo acesso a serviços externos. Ao contrário das demais camadas, que apresentam um conjunto relativamente estável de funções, essa camada tem como um dos principais requisitos de projeto a extensão. Ou seja, a possibilidade de acréscimo de novas funções, por exemplo, um sistema de apoio à decisão clínica ou detecção de epidemias.

![hdb-layer-application](https://cloud.githubusercontent.com/assets/1735792/24043407/32d9e9f8-0af5-11e7-999e-6adb2640301c.png)

### Questão de projeto
A extensibilidade do HealthDB é influenciada pela presente camada. A dúvida corrente, a ser investigada é: (a) criar uma máquina virtual para o HealthDB, com sua linguagem que encapsula tudo o que de básico o HealthDB faz e oferecer essa linguagem para a criação de plugins? (b) Simplesmente registrar plugins e avisá-los de eventos relevantes em uma proposta publish-subscribe? (c) Plugins funcionariam como listeners como na arquitetura de Servlets o que admitiria alterar o fluxo das operações do HealthDB?

### Módulos
- [Autenticação e Autorização](https://github.com/kyriosdata/db/wiki/Autentica%C3%A7%C3%A3o-e-Autoriza%C3%A7%C3%A3o-(A2)). Responsável por assegurar o devido acesso aos dados mantidos pelo HealthDB.
- _Use Case Manager_. O HealthDB apresenta aos clientes alguns casos de uso: 
  - importar/exportar dados
  - adicionar informação em RES
  - sinaliza ocorrência conforme filtro (por exemplo, acréscimo de determinada CID, operação sobre dados, ...)
  - adicionar arquétipo
  - executar consulta AQL
  - localizar paciente/profissional/equipamento 
- [MPI](https://github.com/kyriosdata/db/wiki/MPI). Mantem informações demográficas sobre os pacientes, informações sobre os profissionais de saúde e sobre recursos (equipamentos) disponíveis. 

### Outras funcionalidades
Funcionalidades abaixo estão em estudo, se fazem parte do escopo ou não:
- Auditor. Responsável pela execução de atividades de auditoria (por exemplo, produção de relatórios).
- _Session Manager_. Responsável por manter o estado da conexão de um cliente com o HealthDB.  
- [CDS](https://github.com/kyriosdata/db/wiki/CDS). Encapsula serviços básicos de apoio à decisão clínica.
- [_Work Manager_](https://github.com/kyriosdata/db/wiki/Work-Manager). Decide se o processamento de uma requisição deve ser iniciada imediatamente ou aguardar até que recursos considerados necessários estejam disponíveis para serem alocados à requisição. Adicionalmente, estabelece a ligação entre _worker thread_ usada para tratar a requisição (lógico) e a correspondente implementação (física) usando _threads_ em Java, _lightweight thread_, um processo ou outro mecanismo, inclusive o uso de _pool_ desses recursos físicos.
- [Barramento SUS](https://github.com/kyriosdata/db/wiki/Barramento-SUS). Serviços de interesse de um SIS.
- External Service. Conexão com serviços externos utilizados pelo HealthDB, por exemplo, CNS, CNES e outros. 

