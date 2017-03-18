A camada de infraestrutura oferece serviços comuns a mais de uma camada. 
### Módulos
- _File Manager_. Encapsula serviço de acesso a arquivos. Implementação usando Hadoop HDFS deve ser fornecida.
- _RingBuffer_. Encapsula serviço de controle de acesso à memória compartilhada.
- _Logging_. Mantém registro de informações relevantes geradas durante a execução do HealthDB.
- _Log Service_. Serviço responsável por registrar em meio persistente as informações fornecidas no _logging_.
- _Task Manager_. Gerência das várias tarefas executadas concorrentemente pelo HealthDB.
- _Config_. Fornece valores empregados para orientar o comportamento do HealthDB em tempo de execução. 
- [Configuração](https://github.com/kyriosdata/db/wiki/Configura%C3%A7%C3%A3o)
- [LMAX Disrupter](https://github.com/kyriosdata/db/wiki/LMAX-Disrupter)
- [Monitoramento e Logging](https://github.com/kyriosdata/db/wiki/Monitoramento-e-Logging)
