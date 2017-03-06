
#### Acesso ao barramento do CNS ([aqui](http://datasus.saude.gov.br/interoperabilidade/catalogo-de-servicos))
- Integração CADSUS PIX/PDQ (admite alteração e não apenas consulta)
- Arquitetura: web service conecta-se com o serviço e oferece API específica para web (browser).
- Visão: usuário humano interage com SPA por meio da qual ocorre acesso ao web service criado que, por sua vez, faz acesso ao CADSUS PIX/PDQ.

### Metodologia
- Leitura e ambientação com a Especificação Técnica para Integração PIX/PDQ ([aqui](http://datasus.saude.gov.br/images/Interoperabilidade/Especificacao%20Tecnica%20para%20Integracao%20PIX-PDQ%20com%20o%20Cartao%20Nacional%20de%20Saude%20v5%2020.pdf)).

#### Requisitos
- Verificar número do CNS. Veja [aqui](http://esusab.github.io/integracao/docs/algoritmo_CNS.html) algoritmo de validação do CNS (número).