### Contexto

A execução de um SIS exige autenticação "forte" e assinatura digital. Nesses casos um certificado digital é empregado. Em consequência, faz-se necessário definir um mecanismo de acesso a um _smart card_ ou outro dispositivo para efeito de autenticação e autorização a partir de informações contidas em um certificado digital. Convém observar que o certificado digital será utilizado por código em execução no computador empregado pelo profissional de saúde que usa o SIS. 

### Problema
Fazer uso de certificado digital tanto para autenticação/autorização quanto para assinatura digital por meio do uso de um navegador minimizando o esforço de implantação e maximizando os fornecedores de soluções.

### Objetivo
Definir mecanismo para uso de _smart card_ ou outro dispositivo que mantém um certificado digital para atender necessidades de autenticação e assinatura digital de um SIS. Isso, por si só, impõe restrições na arquitetura de software empregada pelo Cliente. A expectativa é que tanto a autenticação quanto a assinatura digital possam ser realizadas a partir do computador empregado pelo profissional de saúde usando um browser (a intenção é não exigir software como máquinas virtuais ou plugins na estação empregada pelo profissional de saúde).

### Requisitos
- Deve considerar a possibilidade de mínimo esforço de configuração do computador empregado pelo profissional de saúde.
- Deve considerar o conjunto mínimo de exigências ao software (plugins em browser e outros).

### Entregáveis
- Identificação de mecanismos de autenticação e assinatura digital usando certificado digital. Deve considerar a possibilidade dessas operações serem realizadas por uma aplicação em execução em um browser usando JavaScript. 
- Requisitos identificados para o software (cliente) empregado pelo profissional de saúde. Por exemplo, linguagem de programação, bibliotecas, sistema operacional, versões e outras. 
- Arquitetura de software do cliente (parte) que atende necessidade do emprego de certificado digital.
- Implementação do mecanismo que faz acesso ao certificado digital para as finalidades de autenticação e assinatura digital.

### Links relevantes

- [Uso](http://www.baeldung.com/x-509-authentication-in-spring-security) de certificado digital para autenticação.
- https://techblog.bozho.net/digital-signatures-with-javascript/
- http://stackoverflow.com/questions/15807038/architectures-to-access-smart-card-from-a-generic-browser-or-how-to-bridge-the
- http://stackoverflow.com/questions/6750928/smartcard-reader-access-from-a-web-browser

### Metodologia
- O problema acima "procede"?
- Revisão bibliográfica sobre o uso de certificado digital em sistemas de informação em saúde.
- Identificação de instituições "certificadoras" (emissoras de certificados).
- Identificação de hardware para armazenar o certificado.