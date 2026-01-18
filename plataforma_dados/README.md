# Plataforma Moderna de Dados na AWS

## Contexto

A EMPRESA opera uma das maiores malhas ferroviárias do Brasil, processando diariamente milhões de eventos operacionais, financeiros e contratuais.  
Com o crescimento da operação, tornou-se necessário evoluir para uma **Plataforma Moderna de Dados na AWS**, capaz de garantir:

- Confiabilidade e rastreabilidade dos dados
- Baixa latência para dados operacionais críticos
- SLAs previsíveis (D-1 e near real-time)
- Escalabilidade para picos sazonais
- Governança, segurança e controle de custos

---
## Arquitetura da Plataforma de Dados

Abaixo está o diagrama resumido da arquitetura, mostrando ingestão batch e streaming, transformação, armazenamento e consumo analítico.

<p align="center">
  <img src="imagem/aws_plataforma_de_dados.png" alt="Modelagem"height=400px >
</p>

---
## Visão Geral da Arquitetura

A solução adota o conceito de **Data Lakehouse**, combinando:
- **Amazon S3 + Apache Iceberg** para armazenamento e histórico
- **Batch e Streaming** para diferentes SLAs
- **Redshift** para dashboards near real-time
- **Athena** para análises ad-hoc com baixo custo

Organizada pela **arquitetura medalhão**:

- **Landing**: dados brutos, sem transformação
- **Bronze**: dados normalizados e tipados
- **Silver**: dados limpos, integrados e enriquecidos
- **Gold**: dados analíticos e orientados ao negócio

---

## Serviços AWS Utilizados e Justificativa

### Ingestão de Dados – Batch

| Serviço | Justificativa |
|------|--------------|
| **AWS DMS** | Replicação de SQL Server e Oracle com CDC |
| **AWS Lambda** | Ingestão de APIs externas e arquivos via SFTP |
| **Amazon S3** | Storage durável, altamente escalável |

---

### Ingestão de Dados – Streaming

| Serviço | Justificativa |
|------|--------------|
| **AWS IoT Core** | Conectividade segura com sensores e sistemas de campo |
| **Kinesis Data Streams** | Ingestão de eventos em tempo real |
| **Kinesis Data Analytics** | Processamento near real-time |
| **Kinesis Firehose** | Entrega gerenciada para S3 e Redshift |

---

### Orquestração e Observabilidade

| Serviço | Justificativa |
|------|--------------|
| **AWS Step Functions** | Orquestração resiliente com retry e timeout |
| **Amazon EventBridge** | Arquitetura orientada a eventos |
| **Amazon SNS** | Alertas operacionais |
| **Amazon CloudWatch** | Logs, métricas e monitoramento |
| **Grafana** | Centraliza e complementa a observabilidade do ambiente AWS |

---

### Processamento e Transformação

| Serviço | Justificativa |
|------|--------------|
| **AWS Glue** | ETL baseado em Spark para transformações complexas |
| **Apache Iceberg** | ACID, time travel, evolução de schema |

---

### Governança e Catálogo

| Serviço | Justificativa |
|------|--------------|
| **AWS Glue Data Catalog** | Catálogo centralizado de metadados |
| **AWS Lake Formation** | Controle de acesso por domínio, tabela e coluna |

---

### Consumo e Visualização

| Serviço | Justificativa |
|------|--------------|
| **Amazon Athena** | BI corporativo e consultas ad-hoc (D-1) |
| **Amazon Redshift** | Workloads críticos e dados near real-time |

---

### Versionamento e Automação
- **Repositório Git**  
  - Armazena o código dos pipelines.
  - Garante versionamento e histórico de alterações.

- **Processo de CI/CD**  
  - Automatiza build, testes e deploy dos pipelines.
  - Garante consistência e confiabilidade no ambiente de produção.

---

## Fluxo de Dados

### Batch (On-Prem, APIs, Arquivos)

1. SQL Server / Oracle / APIs / SFTP  
2. DMS (CDC) / Lambda  
3. S3 – Landing  
4. Glue – Bronze  
5. Glue – Silver  
6. Glue – Gold  
7. Athena / Redshift / BI  
---

### Streaming (Operacional Crítico)

1. Sensores / Sistemas de Campo  
2. AWS IoT Core  
3. Kinesis Data Streams  
4. Kinesis Data Analytics  
5. Firehose - S3 (Bronze)  
6. Firehose - Redshift (Streaming)  
7. Dashboards Near Real-Time  
---

## Pontos de Falha e Mitigações

| Ponto de Falha | Impacto | Mitigação |
|--------------|--------|----------|
| Falha no CDC | Dados incompletos | Monitoramento do DMS + reload controlado |
| Atraso em ETL | Quebra de SLA | Step Functions com retry e timeout |
| Pico de eventos | Throttling | Auto scale de shards no Kinesis |
| Mudança de schema | Pipeline quebrado | Iceberg + schema evolution |
| Falha silenciosa | BI indisponível | Alertas via SNS e CloudWatch |

---

## Comportamento Sob Carga

### Alto Volume
- 20–30 milhões de registros/dia
- S3 e Iceberg escalam horizontalmente
- Glue ajusta recursos automaticamente

### Picos Sazonais (Safra)
- Escala elástica sem reconfiguração manual
- Custos sob demanda

### Baixa Latência
- Dados críticos disponíveis em até **5 minutos**
- Streaming direto para Redshift

| Tipo de Dado | SLA | Pipeline |
|-------------|-----|----------|
| Operacional crítico | < 5 min | KDS → KDA → Redshift |
| Corporativo | D-1 | DMS → Glue |

---

## Benefícios para o Negócio

- Confiabilidade e rastreabilidade dos dados
- SLAs claros e previsíveis
- Escalabilidade para crescimento futuro
- Governança e segurança enterprise
- Redução de reprocessamentos manuais
- Custos controlados

---

## Conclusão

A arquitetura proposta entrega uma **Plataforma Moderna de Dados robusta, escalável e governável**, preparada para sustentar o crescimento da EMPRESA e habilitar decisões estratégicas baseadas em dados confiáveis e atualizados.

---
