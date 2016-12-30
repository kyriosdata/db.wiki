
#### Acesso ao barramento do CNS ([aqui](http://datasus.saude.gov.br/interoperabilidade/catalogo-de-servicos))
- Integração CADSUS PIX/PDQ (admite alteração e não apenas consulta)
- Arquitetura: web service conecta-se com o serviço e oferece API específica para web (browser).
- Visão: usuário humano interage com SPA por meio da qual ocorre acesso ao web service criado que, por sua vez, faz acesso ao CADSUS PIX/PDQ.

#### Requisitos
- Verificar número do CNS. Veja [aqui](http://esusab.github.io/integracao/docs/algoritmo_CNS.html) algoritmo de validação do CNS (número).