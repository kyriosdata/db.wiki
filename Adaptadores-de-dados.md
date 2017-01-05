#### Contexto
A _storage engine_ empregada pelo HealthDB pode ser um SGBD SQL ou um SGBD NoSQL, dentre outras opções. A independência do HealthDB para o _Storage Engine_ empregado é mantida pelo _Adaptador_, que possui várias responsabilidades.

O _Adaptador_: (a) converte código imperativo na linguagem HML (HealthDB Machine Language) em sentenças correspondentes para um _Storage Engine_ específico; (b) converte dados no formato empregado pelo HealthDB (codec) para dados no formato empregado pelo _storage engine_; e (c) converte dados no formato utilizado pelo _storage engine_ em dados no formato empregado pelo HealthDB. 
