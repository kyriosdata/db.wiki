### Contexto
Uma prova de conceito permite validar/verificar uma proposta e é considerado um instrumento relevante no início de um projeto, em particular, para exercitar a infraestrutura sugerida para o projeto de software em questão, mesmo que "nenhuma" funcionalidade seja oferecida. 

### Objetivo
Definir característica e a implementação correspondente de uma prova de conceito para o HealthDB. Essa prova de conceito deverá considerar ferramentas e noções iniciais da arquitetura (e projeto detalhado) flexíveis o suficiente para evolução da versão zero. 

### Requisitos
- Arquitetura baseada em plugins (IHealtDBPlugin) com identificação de plugins em configuração e dos serviços básicos como Logging, por exemplo, disponível aos próprios plugins. 
- Acesso local (API)
- Logging
- Monitoramento
- Acesso remoto (API)
- Instalação (inicialização)
- Configuração
- Autenticação
- AQL Parser (conversor AQL -> Abstract Sintax Tree)
- Execution Plan AQL (AST -> HealthDB instruction set machine)
- Executor (HealthDB instruction set -> ResultSet)
- Codec (ResultSet -> HealthDB data format)

### Entregáveis
- Definição e uso de componentes, ferramentas, de fato exercitar a infraestrutura definida para o desenvolvimento do projeto.
- Implementação da prova de conceito (versão zero do HealthDB). 