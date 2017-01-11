#### Contexto
A arquitetura corporativa, de forma simplificada, explica o funcionamento de uma organização. Também permite, nesse caso, apresentar o contexto no qual o HealthDB se insere. 

#### Objetivo
Definir o contexto no qual o HealthDB se insere.

## Visão geral
A atenção à saúde é realizada, em parte, pelo atendimento a paciente, que é apoiado por serviços oferecidos por um Sistema de Informação em Saúde (SIS). Dois serviços representativos são exibidos na figura abaixo:(a) consultar informação do paciente e (b) registrar informação do paciente gerada pelo atendimento oferecido. Adicionalmente, um SIS deve estar apto a trocar informações em saúde com outro SIS, o que implica aderência a padrões nacionais, tanto para enviar quanto para receber tais informações. 
 
![visao geral](https://cloud.githubusercontent.com/assets/1735792/21866089/dbdea398-d82f-11e6-9d41-ddc2d999a3d5.png)

O serviço de acesso à informação em saúde é imprescindível para a compreensão do contexto do HealthDB. Sem ele o SIS só poderia oferecer, apenas aos profissionais de saúde que o usa, as informações geridas pelo próprio SIS. Ou seja, sem interoperabilidade, a informação em saúde gerada por outros atores da saúde não seriam exibidas pelo serviço "Consultar informação do paciente", tampouco as informações geridas pelo SIS, aquelas registradas pelo serviço "Registrar informação do paciente", estariam disponíveis com facilidade a outros atores. 

O Sistema de Informação em Saúde (SIS) é reapresentado na perspectiva lógica da sua organização interna na figura abaixo, sem perda de generalidade, na qual surge o HealthDB, componente responsável pelo armazenamento da informação em saúde. As funções do HealthDB servem o "domínio", componente que implementa os serviços oferecidos pelo SIS (dois deles comentados acima) por meio de uma interface gráfica com a qual profissionais de saúde interagem.

#### Links relevantes

- [ArchiMate Tool](http://www.archimatetool.com/)
- [ArchiMate 3.0 Specification](http://www.opengroup.org/subjectareas/enterprise/archimate)
