## Olá, eu sou o Guilherme

### Data Engineer | Python · SQL · Spark · Databricks · Azure · AWS · Airflow · dbt · Docker · Terraform

Engenheiro de dados que constrói pipelines confiáveis, do dado bruto ao dado pronto para decisão. Desenvolvo soluções de ETL/ELT com Python, SQL, PySpark e Databricks, com foco em qualidade de dados, testes e boas práticas de produção.

## Projetos

### [Torre de Controle Logística NovaRota](https://github.com/Guisimas/torre-controle-novarota)

**Problema:** um marketplace com 5 centros de distribuição e duas transportadoras não sabe onde estoura o SLA nem quanto isso custa, porque os dados vêm de 10 sistemas, em 5 formatos e cheios de sujeira.

**Solução:** pipeline medalhão em SQL que entrega SLA confiável, custo por entrega e detecção de baixa falsa pelo GPS.

**Destaques:** AI Functions para ler contratos em PDF e reclamações do SAC, modelo de risco de atraso com MLflow, consumo por dashboard, Genie e app React, 47 testes com pytest e CI no GitHub Actions.

**Stack:** SQL · Python · Lakeflow · Unity Catalog · MLflow · Databricks Apps

### [Lakehouse de Compras Públicas](https://github.com/Guisimas/lakehouse-compras-publicas)

**Problema:** os dados de compras do governo federal vêm de duas APIs diferentes, paginados, com registros inválidos e contratos publicados com meses de atraso.

**Solução:** pipeline batch semanal, incremental e idempotente em arquitetura medalhão, do JSON bruto a um star schema pronto para análise.

**Destaques:** histórico de fornecedores com AUTO CDC, quarentena de registros inválidos, dashboard e alerta de qualidade, deploy dev/prod com Asset Bundles, testes com pytest e CI no GitHub Actions.

**Stack:** Python · PySpark · SQL · Lakeflow · Delta Lake · Unity Catalog · GitHub Actions

### [CreditPulse](https://github.com/Guisimas/creditpulse-data-platform) (em desenvolvimento)

**Problema:** acompanhar uma carteira de crédito só no fechamento do mês atrasa a reação a atrasos, inadimplência e mudanças de risco.

**Solução:** plataforma de dados em tempo real que captura cada mudança do banco transacional (CDC), processa em streaming e entrega posição da carteira, alertas e indicadores de risco (PD, safra e roll rate).

**Destaques:** CDC com Debezium e Kafka Connect, eventos Avro no Redpanda com contratos checados no CI, streaming com Flink, latência ponta a ponta p95 de 8,4 s, API com p95 de 22,8 ms, infraestrutura no Azure com Terraform e observabilidade com Prometheus e Grafana.

**Stack:** Python · PostgreSQL · Debezium · Redpanda · Flink · Avro · Databricks · Terraform · Azure · Prometheus · Grafana · Power BI

## Ferramentas

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="30" alt="Python" />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/apachespark" height="30" alt="Apache Spark" />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/databricks" height="30" alt="Databricks" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apacheairflow/apacheairflow-original.svg" height="30" alt="Airflow" />
  <img width="12" />
  <img src="https://devicons.io/devicons/icons/dbt-icon.svg" height="30" alt="dbt" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" height="30" alt="Azure" />
  <img width="12" />
   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original.svg" height="30" alt="aws logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" height="30" alt="SQL Server" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="30" alt="PostgreSQL" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="30" alt="MySQL" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/oracle/oracle-original.svg" height="30" alt="Oracle" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="30" alt="Docker" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" height="30" alt="Terraform" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apachekafka/apachekafka-original.svg" height="30" alt="Kafka" />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/apacheflink" height="30" alt="Flink" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/prometheus/prometheus-original.svg" height="30" alt="Prometheus" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" height="30" alt="Grafana" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="30" alt="Git" />
</div>

- **Linguagens:** Python, SQL
- **Processamento e transformação:** pandas, Spark, dbt
- **Orquestração:** Airflow, Azure Data Factory, Lakeflow Jobs
- **Plataformas:** Databricks, Delta Lake
- **Streaming e CDC:** Debezium, Kafka Connect, Redpanda (Kafka), Flink, Avro
- **Cloud:** Azure (Data Factory, Blob Storage, DevOps), AWS (S3)
- **Bancos de dados:** SQL Server, PostgreSQL, MySQL, Oracle
- **Infraestrutura e CI/CD:** Docker, Terraform, Git, Azure DevOps, GitHub Actions
- **Observabilidade:** Prometheus, Grafana
- **BI e ERP:** Power BI, Protheus

## Contato

<div data-importer="socials" align="left">
  <a href="https://www.linkedin.com/in/guilhermesimass" target="_blank">
    <img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/linkedin/default.svg" width="52" height="40" alt="linkedin logo"  />
  </a>
</div>
