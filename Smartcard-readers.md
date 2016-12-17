### Descrição

A execução de um SIS exige autenticação "forte" e assinatura digital. Nesses casos um certificado digital é empregado. sEm consequência, faz-se necessário definir mecanismo de acesso a um _smart card_ para efeito de autenticação e autorização. 

### Objetivo
Definir mecanismo para uso de _smart card_ para atender necessidades de autenticação e assinatura digital. Deve considerar a possibilidade dessa necessidade ser realizada via browser em execução no computador com o qual o _smart card_ está conectado.

### Requisitos
- Mínimo esforço de configuração do computador empregado.
- Exigências mínimas em termo do software a ser desenvolvido para executar essas operações.

### Entregáveis
- Identificação de mecanismos de autenticação e assinatura digital usando certificado digital. Deve considerar a possibilidade dessas operações serem realizadas por uma aplicação em execução em um browser usando JavaScript. 
- Requisitos definidos para o software em execução no computador a partir do qual essas operações serão executadas.

### Links relevantes

- https://techblog.bozho.net/digital-signatures-with-javascript/
- http://stackoverflow.com/questions/15807038/architectures-to-access-smart-card-from-a-generic-browser-or-how-to-bridge-the
- http://stackoverflow.com/questions/6750928/smartcard-reader-access-from-a-web-browser