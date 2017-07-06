### Contexto
MPI (Master Patient Index) é o módulo responsável pelo armazenamento de informações demográficas sobre pacientes. Também inclui informações sobre profissionais de saúde, recursos e outros. Veja a definição de MPI [aqui](http://searchhealthit.techtarget.com/definition/master-patient-index-MPI) e também [aqui](https://en.wikipedia.org/wiki/Enterprise_master_patient_index).

### Objetivo
Definir e desenvolver o MPI empregado pelo HealthDB. Observe que o MPI não gerencia informação clínica, mas informações sobre os atores associadas a tais informações. Em consequência, espera-se interseção com os serviços [CNS](https://github.com/kyriosdata/db/wiki/CNS) e [CNES](https://github.com/kyriosdata/db/wiki/CNES). Adicionalmente, espera-se considerar adequadamente a norma ABNT NBR 15985:2011 que trata especificamente da identificação de usuários de serviços de saúde.

### Entregáveis
- Definição clara do escopo do HealthDB em relação ao MPI, ao CNS e ao CNES. Possivelmente tem impacto na [Arquitetura corporativa](https://github.com/kyriosdata/db/wiki/Arquitetura-corporativa).

### Requisitos
- Esclarecer se uma solução como [OpenEMPI](http://www.openempi.org/) deve ser acessada pelo HealthDB via plugin que pode ser substituído por outro que acessa CNS/CNES.