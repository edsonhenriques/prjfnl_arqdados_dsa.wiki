A arquitetura de dados proposta foi desenhada para superar as limitações da infraestrutura atual da EcoData Analytics e permitir a expansão dos serviços.

## Infraestrutura Atual
* Servidores On-premises: Capacidade limitada para processamento e armazenamento.
* Cloud Storage: Uso inicial do AWS S3.
* Ferramentas de Análise: Apache Spark para processamento e ferramentas de BI para visualização.
* Bases de Dados:
* PostgreSQL (dados transacionais)
* MongoDB (dados não estruturados)

## Arquitetura Proposta
[Atenção: Aqui você deve inserir o diagrama da sua arquitetura proposta, seguido de uma descrição detalhada. Por exemplo, você pode sugerir uma arquitetura de lago de dados (data lake) ou de lago de dados com data warehouse (data lakehouse).]

> **Descrição da Arquitetura:**
> A nova arquitetura se baseia em uma abordagem lambda/kappa para lidar com dados em tempo real e em lote. A solução proposta é um Data Lakehouse na AWS, combinando a flexibilidade de um Data Lake com a estrutura de um Data Warehouse.

## Componentes-Chave:

### Ingestão de Dados (Ingestion Layer):

* Dados em Tempo Real: Uso de Amazon Kinesis Data Firehose ou Apache Kafka para coletar dados dos sensores. [Justificativa: Estas ferramentas são ideais para a ingestão de dados de alto volume em tempo real, garantindo baixa latência e escalabilidade.]

* Dados em Lote: AWS Glue para extrair, transformar e carregar (ETL) dados históricos e socioeconômicos do S3. [Justificativa: AWS Glue é um serviço gerenciado de ETL que se integra nativamente ao S3, simplificando o processo de preparação de dados.]

* Armazenamento (Storage Layer):

* AWS S3: Servirá como o Data Lake, armazenando dados brutos de todas as fontes.

* Delta Lake: Implementação do Delta Lake sobre o S3 para garantir confiabilidade, ACID transactions e versionamento, transformando o Data Lake em um Data Lakehouse. [Justificativa: O Delta Lake resolve problemas comuns do Data Lake, como dados corruptos e esquemas inconsistentes, oferecendo a confiabilidade de um Data Warehouse.]

### Processamento (Processing Layer):

* Databricks: Ambiente unificado para processamento de dados com Apache Spark, ideal para processar grandes volumes de dados de forma escalável. [Justificativa: Databricks oferece uma plataforma otimizada para Spark, facilitando o desenvolvimento de pipelines de dados e modelos de Machine Learning.]

* Serviços de Análise e Consumo (Consumption Layer):

* Amazon Redshift: Para criar o Data Warehouse, com dados agregados e prontos para análise.

* Tableau/Power BI: Ferramentas de BI conectadas ao Redshift para visualização e relatórios de negócio.

* SageMaker: Para o treinamento e implantação de modelos de Machine Learning para a análise preditiva.