### Contexto
MPI (Master Patient Index) é o módulo responsável pelo armazenamento de informações sobre pacientes. Também inclui informações sobre profissionais de saúde, recursos e outros. Veja a definição de MPI [aqui](http://searchhealthit.techtarget.com/definition/master-patient-index-MPI) e também [aqui](https://en.wikipedia.org/wiki/Enterprise_master_patient_index).

### Objetivo
Definir a relação do HealthDB com um MPI, em particular, com claro impacto no escopo de atuação do HealthDB, por exemplo, talvez com a inclusão dessa funcionalidade. Isso deve ser investigado à luz do serviço do [CNS](https://github.com/kyriosdata/db/wiki/CNS) e do [CNES](https://github.com/kyriosdata/db/wiki/CNES), por exemplo.

### Entregáveis
- Definição clara do escopo do HealthDB em relação ao MPI, ao CNS e ao CNES. Possivelmente tem impacto na [Arquitetura corporativa](https://github.com/kyriosdata/db/wiki/Arquitetura-corporativa).

### Requisitos
- Esclarecer se uma solução como [OpenEMPI](http://www.openempi.org/) deve ser acessada pelo HealthDB via plugin que pode ser substituído por outro que acessa CNS/CNES.