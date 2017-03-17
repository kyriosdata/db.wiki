### Descrição
Na literatura especializada não se encontra bases de dados, ou melhor ainda, _benchmarks_ que possam servir de referência para a comparação entre estratégias distintas, por exemplo, de armazenamento. Essa ausência também tem impacto na dificuldade de realização de testes em sistemas de informação. Adicionalmente, não são conhecidas bases de dados para testes baseadas em arquétipos. Por fim, um desafio é gerar dados para testes que não exercitem cenários "irreais" nem tampouco exercitem cenários "improváveis". 

### Objetivo
O presente projeto tem como objetivo propor e construir um "gerador" de massas de dados para testes (inclusive _benchmark_) baseados em arquétipos. O desafio é propor um gerador que não apenas preencha campos com valores quaisquer do domínio do arquétipo em questão, mas que sejam "representativos" no sentido em que representam valores "razoáveis". 

### Requisitos
- Volume de dados gerado é definido como entrada.
- Entrada inclui arquétipos sobre os quais os dados serão gerados.
- Formato de dados da saída são documentos XML, conforme XML Schemas (openEHR).

### Entregáveis
- Levantamento de bases de dados e _benchmarks_ para a saúde.
- Proposta de geração de dados (além de geração randômica).
- Gerador de dados baseados em arquétipos (em pleno funcionamento).

### Metodologia
- Seleção de arquétipos para teste. Uma base de arquétipos públicos é o [CKM](http://openehr.org/ckm).
- Geração "manual" de dados com o propósito de ambientação com os arquétipos selecionados e para inspirar os geradores de informações a serem produzidos.
