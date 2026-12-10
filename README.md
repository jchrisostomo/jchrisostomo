<div align="center">

# João Chrisóstomo

### Engenheiro de Dados

Pipelines na AWS · Modelagem em dbt · Dados de pagamentos

[![LinkedIn](https://img.shields.io/badge/LinkedIn-joao--chrisostomo-0A66C2?style=flat-square)](https://www.linkedin.com/in/joao-chrisostomo/)
[![E-mail](https://img.shields.io/badge/E--mail-joao.chrisostomo%40gmail.com-555555?style=flat-square)](mailto:joao.chrisostomo@gmail.com)
[![Local](https://img.shields.io/badge/Uberl%C3%A2ndia%2C%20MG-Remoto-2EA44F?style=flat-square)](https://www.linkedin.com/in/joao-chrisostomo/)

</div>

---

## Sobre

São 10 anos em TI, e os últimos 5 com dados. No meu último trabalho, numa plataforma de pagamentos via PIX, cuidei de toda a cadeia de dados: da ingestão no data lake na AWS até os dashboards usados pela diretoria e por clientes.

| Resultado | Impacto |
| --- | --- |
| Fechamento de faturamento automatizado em dbt | De cerca de **1 semana** em planilhas para **minutos** |
| Ingestão de DynamoDB e RDS PostgreSQL para data lake no S3 | Arquitetura Medallion com Lambda, EventBridge, DMS, Glue/PySpark e Airflow |
| Modelagem em dbt (staging, intermediate e marts) | Modelos incrementais, testes de qualidade e mascaramento de dados pessoais |
| Relatório trimestral de comportamento transacional | Citado em **O Globo**, **CartaCapital** e **Valor Investe** |

## Stack

[![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)](https://en.wikipedia.org/wiki/SQL)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge)](https://www.python.org/)
[![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge)](https://spark.apache.org/docs/latest/api/python/)
[![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge)](https://www.getdbt.com/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)](https://aws.amazon.com/)
[![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge)](https://airflow.apache.org/)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge)](https://www.terraform.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge)](https://www.docker.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge)](https://www.postgresql.org/)
[![ClickHouse](https://img.shields.io/badge/ClickHouse-B8A300?style=for-the-badge)](https://clickhouse.com/)
[![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge)](https://aws.amazon.com/dynamodb/)
[![Metabase](https://img.shields.io/badge/Metabase-509EE3?style=for-the-badge)](https://www.metabase.com/)
[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge)](https://www.microsoft.com/power-platform/products/power-bi)

<details>
<summary>Serviços AWS que já usei em produção</summary>

S3 · Lambda · EventBridge · DMS · Glue · DynamoDB · RDS (PostgreSQL) · Athena

</details>

## Projetos em destaque

### [paystream-lab](https://github.com/jchrisostomo/paystream-lab) `em construção`

Pipeline de dados de ponta a ponta, orientado a eventos, com pagamentos instantâneos sintéticos. Roda 100% local, sobre uma AWS emulada, com toda a infraestrutura criada em Terraform.

| Origem | Streaming | Data lake | Transformação | Consumo |
| :---: | :---: | :---: | :---: | :---: |
| Simulador → PostgreSQL | CDC → Kinesis → Firehose | S3 (bronze) | dbt (silver e gold) | Metabase |

### [data-lab](https://github.com/jchrisostomo/data-lab)

Laboratório de engenharia, análise e ciência de dados que sobe uma AWS local (Floci) com um único comando, sem conta na AWS e sem custo. O `make doctor` faz 17 verificações do ambiente e mostra a correção de cada falha.

```text
git clone https://github.com/jchrisostomo/data-lab.git && cd data-lab
make build
```

## Formação

| Curso | Instituição | Ano |
| --- | --- | --- |
| Bacharelado em Engenharia de Software | Unifran | 2024 |
| Licenciatura em Física | UFU | 2015 |

---

<div align="center">

Disponível como CLT ou como prestador de serviços pela minha empresa, a **Chrysos Data**.

</div>
