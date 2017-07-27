### Descrição
O HealthDB faz uso do formato [HealthCodec](http://healthcodec.stream) para representar informação em saúde. O HealthCodec é usado internamente entre os componentes do HealthDB e para a comunicação com clientes. O consumo dessas informações, por outro lado, pode demandar a conversão do HealthCodec para JSON, XML ou outro. Convém observar que os clientes também podem empregar JSON ou XML para comunicar informação em saúde para o HealthDB. 

### Objetivo
Definir projeto para criação de _drivers_ que realizam a conversão entre o HealthCodec e outros formatos, em ambos os sentidos. Adicionalmente faz parte a implementação de pelo menos três drivers que realizam a conversão envolvendo JSON, XML e a implementação de referência do openEHR (Java).

### Entregáveis
- Arquitetura (design) que possibilita a criação de "plugins" (conversores) para formatos desconhecidos previamente.
- Implementação JSON <-> healthcodec.
- Implementação XML <-> healthcodec.
- Implementação openEHR RM (Java) <-> healthcodec.

