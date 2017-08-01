### Contexto
Hardware é um dos possíveis investimentos de informatização a ser reduzido com o propósito de se obter uma relação custo/benefício satisfatória. 

### Objetivo
Identificar hardware de "baixo custo" no qual é possível executar o HealthDB. A identificação desse hardware faz parte dos requisitos do sistema (configuração mínima). 

### Perguntas relevantes
As perguntas abaixo estabelecem um contexto para a definição da configuração de referência:
- Qual o hardware de "baixo custo" e adequado para executar o healthdb, inclusive clientes? Uma plataforma de baixo custo baseada em Arduino, Raspberry Pi, Intel Galileo, por exemplo, é viável?
- Qual a capacidade desse hardware? O que ele deve oferecer como mínimo?
- Quais as restrições que impões sobre o software?
- Quais os dispositivos de comunicação (hubs, roteadores,)? Qual a configuração deles?
- Quais são os monitores, telas ou displays de baixo custo visando uma adoção de custo reduzido em grande escala (por exemplo, todo o estado)?
- Quais são os critérios relevantes para escolha desse display? Resolução, cores, custo, e outros?

### Entregáveis
- Definição da configuração de referência (com preços) (deve ser detalhada o suficiente para identificar "restrições" impostas no software a ser nele executado. 
- Prova de conceito usando Intel Galileo (existem 15 unidades dessa plataforma disponível para o presente projeto).

### Links relevantes
- Commodity hardware (definição [aqui](http://www.webopedia.com/TERM/C/commodity_hardware.html))
- Raspberry Pi Zero W ([recursos](https://www.raspberrypi.org/blog/raspberry-pi-zero-w-joins-family/)) e preço de $5. 
- Galileo Instalação [detalhes](https://software.intel.com/en-us/search/site/language/en?query=getting+started+galileo)
- [Vocore.io](http://vocore.io/)
- [Particle.io](https://www.particle.io/)
- [NanoPi](http://www.nanopi.org/)
- [Odroid](http://www.hardkernel.com/main/main.php)
- Comparison of Single Board Computers ([SBC](https://en.wikipedia.org/wiki/Comparison_of_single-board_computers)).

### Metodologia
- Identificação de hardware de "baixo custo" ([aqui](https://docs.google.com/spreadsheets/d/1BSmOIO-MtsCLOBHnb5celwsZfJc0naPeQnReJ_hgF3o/edit?usp=sharing)). Inclui "placa", cartão de memória (Micro SD), display (13'' ?) e outros. Há dois tipos básicos de hardware: (a) cliente (diretamente empregado por profissional de saúde) e (b) servidor (empregado por administrador, profissional de saúde não interage com esse hardware).
- Avaliação do desempenho com Sysmark 2014. Em edital recente do Ministério da Saúde esse benchmark foi utilizado e a expectativa de estação de trabalho era para superar 700 pontos. Acompanhe a avaliação do hardware mínimo ([aqui](https://docs.google.com/spreadsheets/d/1BSmOIO-MtsCLOBHnb5celwsZfJc0naPeQnReJ_hgF3o/edit?usp=sharing)).
- Identificação do software para o experimento. Software "equivalente" em termos de exigências ao que é esperado para o HealthDB. Linux? Windows? Qual distribuição?
- Processo de montagem do dispositivo (hardware, kit, computador) do experimento.
- Processo de implantação do software no dispositivo do experimento.
- Planejamento do experimento. (Weak) MTBF? (weak) MTTF? Aqui a intenção é produzir um conjunto de cenários e testes de aceitação. O que será executado? Por quanto tempo será executado?