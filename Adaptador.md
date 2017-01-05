#### Contexto
A _storage engine_ empregada pelo HealthDB pode ser um SGBD SQL ou um SGBD NoSQL, dentre outras opções. A independência do HealthDB para o _Storage Engine_ empregado é mantida pelo _Adaptador_, que possui várias responsabilidades.

Cabe ao _Adaptador_: (a) converter código imperativo na linguagem HML (HealthDB Machine Language) em sentenças correspondentes para um _Storage Engine_ específico; (b) converter dados no formato empregado pelo HealthDB (codec) para dados no formato empregado pelo _storage engine_; e (c) converter dados no formato utilizado pelo _storage engine_ em dados no formato empregado pelo HealthDB. 

Em consequência dessas atribuições, para cada _storage engine_ empregado pelo HealthDB deve ser produzido um _Adaptador_ correspondente. 
