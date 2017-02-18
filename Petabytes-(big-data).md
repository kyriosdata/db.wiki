#### Contexto
A necessidade de "grande" espaço para armazenamento de dados em saúde, ou mesmo a necessidade para mantê-los "disponíveis", ou ainda a necessidade de redução de latência podem exigir estratégias além daquelas convencionalmente oferecidas em um cenário _on-premise_. Uma questão relevante é como "integrar" vários nós que estão executando o HealthDB.

#### Objetivo
- Analisar padrões arquiteturais como aqueles em [Cloud Architecture Patterns](https://www.amazon.com/Cloud-Architecture-Patterns-Using-Microsoft-ebook/dp/B009G8PYY4/ref=sr_1_1?s=books&ie=UTF8&qid=1483910273&sr=1-1&keywords=cloud+architecture+patterns)
- Analisar arquiteturas para [Big Data](https://www.amazon.com/Scalable-Big-Data-Architecture-practitioners-ebook/dp/B015PQPA62/ref=sr_1_1?s=books&ie=UTF8&qid=1483912803&sr=1-1&keywords=scalable+big+data+architecture) é recomendado para possível utilização ou definição de requisitos correspondentes a serem satisfeitos pelo HealthDB. 
- Analisar o uso de [HDFS](https://hadoop.apache.org/docs/r1.2.1/hdfs_design.html) seria suficiente para escalar para petabytes?
- Como usar o CODEC do HealthDB como formato de dados usados pelo [Spark](http://spark.apache.org/)? Seria relevante?
- Como integrar com Apache [Flink](https://flink.apache.org/)?

#### Links relevantes
- [Big data projects](https://github.com/zenkay/bigdata-ecosystem#projects-1). Lista considerável de projetos pertinentes ao tema Big Data.
- [Spark](http://spark.apache.org/). Criar [Data Source](https://databricks.com/blog/2015/01/09/spark-sql-data-sources-api-unified-data-access-for-the-spark-platform.html) do Spark para CODEC do HealthDB?
- [Hornet](http://hornetq.jboss.org/)
- [JGroups](http://jgroups.org/)

### Manutenção de petabytes de dados
Informação em saúde é ampla e volumosa. Para todo o estado de Goiás algumas estimativas podem chegar a petabytes de informações. Considerado esse volume, o presente projeto visa a definição da arquitetura suficiente para gerir esse volume de informações de forma "eficiente". 

Disponível em http://www.snia.org/sites/default/files/Ali_Eghlima_Adding_Omics_Data_ABDS-2015.pdf 
![image](https://cloud.githubusercontent.com/assets/1735792/19000682/3c6f6178-871a-11e6-8417-ee688c166fda.png)

também inclui a lista abaixo. Como deixar os dados "independentes" de uma dessas ferramentas?

![image](https://cloud.githubusercontent.com/assets/1735792/19000700/5fab584a-871a-11e6-88c1-9dff91586f41.png)