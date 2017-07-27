### Descrição
Informação em saúde pode ser produzida em vários formados, por exemplo, JSON ou XML, dentre outros. Alternativamente o HealthDB pode fazer uso do formato [HealthCodec](http://healthcodec.stream) e, em consequência, torna necessária a produção de conversores entre os possíveis formatos empregados pelo HealthDB.

### Objetivo
Definir projeto para criação de _drivers_ que realizam a conversão entre o HealthCodec e outros formatos, em ambos os sentidos. Adicionalmente faz parte a implementação de pelo menos três drivers que realizam a conversão envolvendo JSON, XML e a implementação de referência do openEHR (Java).

### Entregáveis
- Arquitetura (design) que possibilita a criação de "plugins" (conversores) para formatos desconhecidos previamente.
- Implementação JSON <-> healthcodec.
- Implementação XML <-> healthcodec.
- Implementação openEHR RM (Java) <-> healthcodec.

