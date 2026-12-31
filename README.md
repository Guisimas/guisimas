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

### CreditPulse (em desenvolvimento)

**Problema:** monitorar o risco de uma carteira de crédito exige indicadores como PD, safra e roll rate sempre atualizados.

**Solução:** pipeline orientado a eventos que calcula os indicadores no Databricks e serve os resultados em PostgreSQL no Azure.

**Destaques:** infraestrutura com Terraform e Docker e dashboard de negócio em Power BI.

**Stack:** Databricks · Azure · PostgreSQL · Terraform · Docker · Power BI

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
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="30" alt="Git" />
</div>

- **Linguagens:** Python, SQL
- **Processamento e transformação:** pandas, Spark, dbt
- **Orquestração:** Airflow, Azure Data Factory, Lakeflow Jobs
- **Plataformas:** Databricks, Delta Lake
- **Cloud:** Azure (Data Factory, Blob Storage, DevOps), AWS (S3)
- **Bancos de dados:** SQL Server, PostgreSQL, MySQL, Oracle
- **Infraestrutura e CI/CD:** Docker, Terraform, Git, Azure DevOps, GitHub Actions
- **BI e ERP:** Power BI, Protheus

## Contato

<div data-importer="socials" align="left">
  <a href="https://www.linkedin.com/in/guilhermesimass" target="_blank">
    <img src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/linkedin/default.svg" width="52" height="40" alt="linkedin logo"  />
  </a>
</div>
