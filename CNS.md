### Contexto
O barramento SUS oferece vários serviços para integração de sistemas de informação em saúde às bases de dados mantidas pelo Datasus. Interessados podem consultar a [visão geral](http://datasus.saude.gov.br/interoperabilidade) dos padrões adotados e detalhes dos [serviços](http://datasus.saude.gov.br/interoperabilidade/catalogo-de-servicos).

### Objetivo
Definir e desenvolver um software para integração com os serviços oferecidos pelo Datasus para acesso às informações do Cartão Nacional de Saúde (CNS). 

### Metodologia
- Leitura e ambientação com a Especificação Técnica para Integração PIX/PDQ ([aqui](http://datasus.saude.gov.br/images/Interoperabilidade/Especificacao%20Tecnica%20para%20Integracao%20PIX-PDQ%20com%20o%20Cartao%20Nacional%20de%20Saude%20v5%2020.pdf)).

### Requisitos
- O software deve incluir recurso para verificar número do CNS. Veja [aqui](http://esusab.github.io/integracao/docs/algoritmo_CNS.html) algoritmo de validação do CNS (número).
- O software deverá ser gerado em um único arquivo (**cns.jar**). 
- A classe **CNS**, contida no arquivo **cns.jar**, deverá conter métodos, um ou mais pertinentes a cada uma das possíveis requisições que podem ser enviadas para o barramento do SUS. 
- A classe **CNS** deverá funcionar como façade para acesso aos serviços oferecidos pelo barramento.
- Deve incluir definição de estratégia para manutenção da credencial de acesso ao serviço de tal forma que não comprometa a segurança. 