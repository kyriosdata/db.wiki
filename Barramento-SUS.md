### Contexto
O Brasil oferece [serviços](http://datasus.saude.gov.br/interoperabilidade/catalogo-de-servicos) úteis a um Sistema de Informação em Saúde (SIS). De fato, qualquer SIS nacional, em geral, demanda informações oferecidas por esses serviços.
Consulte [barramento SUS](http://datasus.saude.gov.br/interoperabilidade) para detalhes.

### Objetivo
O presente projeto visa produzir software cliente para acesso a tais serviços. Isso inclui a definição e desenvolvimento de componente por meio do qual pode-se obter acesso a cada um dos serviços (veja abaixo). Esse componente é uma aplicação do padrão de projeto "façade" para encapsular o acesso a cada um dos serviços. 

### Metodologia
1. Identificar e obter acesso a fontes de informações sobre os serviços (links, vídeos, tutoriais e outros).
1. Analisar as fontes de informações. Compreender o que o serviço oferece, quais os dados trafegados, quais as tecnologias empregadas, o que é necessário para a integração com os serviços.
1. Proposta de "façade" para acesso ao serviço. Isso assegura independência do SIS em relação aos serviços, além de facilitar testes. 
1. Avaliação da proposta de integração. 
1. Implementação da proposta.  

### Subprojetos
- [CNS](https://github.com/kyriosdata/db/wiki/CNS)
- [CNES](https://github.com/kyriosdata/db/wiki/CNES)
- [Horus](https://github.com/kyriosdata/db/wiki/Horus)
- [SIGTAP](https://github.com/kyriosdata/db/wiki/SIGTAP)
- [eSUS-AB](https://github.com/kyriosdata/db/wiki/e-SUS-AB)