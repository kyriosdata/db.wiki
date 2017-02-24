### Contexto
A arquitetura corporativa, de forma simplificada, explica o funcionamento de uma organização. Também permite, nesse caso, apresentar o contexto no qual o HealthDB se insere. 

### Objetivo
Definir o contexto no qual o HealthDB se insere.

***

### Visão geral (negócio)
A atenção à saúde é oferecida a um paciente por meio de atendimento, que é apoiado por serviços oferecidos por um Sistema de Informação em Saúde (SIS). Dois serviços representativos são exibidos na figura abaixo:(a) consultar informação do paciente e (b) registrar informação do paciente. Adicionalmente, um SIS deve estar apto a trocar informações em saúde com outro SIS, o que implica aderência a padrões nacionais, tanto para enviar quanto para receber tais informações. 
 
![visao geral](https://cloud.githubusercontent.com/assets/1735792/21866089/dbdea398-d82f-11e6-9d41-ddc2d999a3d5.png)

O serviço de acesso à informação em saúde é imprescindível para a compreensão do contexto do HealthDB. Sem ele o SIS só poderia oferecer, apenas aos profissionais de saúde que o usa, as informações geridas pelo próprio SIS. Ou seja, sem interoperabilidade, a informação em saúde gerada por outros atores da saúde não seriam exibidas pelo serviço "Consultar informação do paciente", tampouco as informações geridas pelo SIS, aquelas registradas pelo serviço "Registrar informação do paciente", estariam disponíveis com facilidade a outros atores. 

O Sistema de Informação em Saúde (SIS) é reapresentado na perspectiva lógica da sua organização interna na figura abaixo, sem perda de generalidade, formado por três componentes: interface gráfica, domínio e HealthDB. O HealthDB é responsável pelo armazenamento da informação em saúde. As funções do HealthDB são de interesse dos serviços oferecidos pelo SIS, implementados pelo componente domínio (dois deles comentados acima). Os profissionais da saúde usufruem desses serviços por meio de uma interface gráfica. 

![02 - contexto healthdb](https://cloud.githubusercontent.com/assets/1735792/21868172/b5b1ca84-d838-11e6-82cb-5aa0bd39de24.png)

Dentre os requisitos do HealthDB está a conformidade com os padrões nacionais estabelecidos para troca de informação em saúde, o objetivo é, conforme a figura esclarece, "reduzir o esforço de produção de SIS interoperável". O HealthDB (_Health Database_) é o SGBD empregado pelo SIS. Na figura ainda está presente o Produto HealthDB, que inclui o software do HealthDB e a documentação, dentre outros artefatos. Ainda se observa o Programa HealthDB cuja função é produzir o Produto HealthDB. 

Em tempo, onde não dito diferente, o nome HealthDB é utilizado para fazer referência ao SGBD HealthDB, cuja [arquitetura de software](https://github.com/kyriosdata/db/wiki/Arquitetura-HealthDB) identifica os principais componentes desse software.  

### Figuras (diagramas)

Os diagramas exibidos nessa página foram feito com a ferramenta [ArchiMate Tool](http://www.archimatetool.com/) e em conformidade com a [ArchiMate 3.0 Specification](http://www.opengroup.org/subjectareas/enterprise/archimate).
