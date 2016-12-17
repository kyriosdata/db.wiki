### Descrição
O HealthDB deverá oferecer seus serviços em cenários onde sistemas legados já estão em uso. Nesses casos, faz-se necessário oferecer mecanismos para "conversão" dos dados baseados em arquétipos usando os formatos empregados por tais sistemas para o formato definido para o HealthDB (healthcodec). 

### Objetivo
O objetivo do presente projeto é definir um modelo genérico para criação de _drivers_ que realizam a conversão entre formatos "proprietários" e aquele empregado pelo HealthDB (healthcodec), seguida da implementação para alguns casos previamente conhecidos, a saber, JSON e XML para o healthcode e vice-versa.

### Entregáveis
- Arquitetura (design) que possibilita a criação de "plugins" (conversores) para formatos desconhecidos previamente.
- Implementação JSON <-> healthcodec.
- Implementação XML <-> healthcodec.
- Implementação openEHR RM (Java) <-> healthcodec.

