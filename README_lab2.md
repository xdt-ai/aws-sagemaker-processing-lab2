# Lab 2: Data Processing with Amazon SageMaker Processing and Spark

**AWS ML Engineering – CTA Course | Post-course consolidation**

Running a serverless Apache Spark data processing job using SageMaker Processing's `PySparkProcessor`.

---

## Overview

This lab explores an alternative to SageMaker Data Wrangler and EMR for data preparation: running Spark jobs on-demand via SageMaker Processing, without provisioning or managing an EMR cluster.

**Dataset:** UCI Adult dataset (raw, pre-feature-engineering)  
**Use case:** Feature engineering pipeline for the binary income classification problem used in Labs 3-7  
**Processing engine:** Apache Spark (via SageMaker's prebuilt Spark ML container)

---

## What the Lab Does

1. Sets up the SageMaker Python SDK environment
2. Reviews the raw dataset
3. Defines a Spark processing script (string indexing, one-hot encoding, vector assembly)
4. Runs the script via `PySparkProcessor` — SageMaker provisions Spark infrastructure on demand
5. Splits the processed output 80/20 into train and validation sets
6. Validates the processed datasets in S3

---

## Processing Pipeline

```
Raw Adult dataset (S3)
        ↓
SageMaker Processing Job (PySparkProcessor)
        ↓
  String Indexing → categorical columns to numeric indices
  One-Hot Encoding → indexed categories to binary vectors
  Vector Assembly → combine features into a single feature vector
        ↓
  80/20 Train/Validation Split
        ↓
Processed train.csv / validation.csv (S3)
```

---

## Key Concepts

**SageMaker Processing vs EMR**  
SageMaker Processing spins up the infrastructure needed for the job, runs it, and tears it down automatically — no persistent cluster to manage. For one-off or scheduled preprocessing jobs, this is significantly less operational overhead than EMR.

**PySparkProcessor**  
Part of the SageMaker SDK — wraps a Spark application in a managed processing job. You provide the script, instance type/count, and SageMaker handles distribution.

**Feature engineering for ML**  
The transformations applied here (indexing, one-hot encoding, vector assembly) produce the `adult_data_processed_train.csv` / `adult_data_processed_validation.csv` files used as inputs in Lab 3 (training) and Lab 4 (HPO).

---

## Stack

| Layer | Technology |
|-------|-----------|
| Processing | SageMaker Processing (PySparkProcessor) |
| Engine | Apache Spark (prebuilt SageMaker Spark ML image) |
| SDK | sagemaker (Python SDK) + boto3 |
| Storage | Amazon S3 |

---

## MLA-C01 Exam Relevance

- **SageMaker Processing vs Data Wrangler vs EMR** — when each is the right tool, especially "LEAST operational overhead" questions
- **Serverless Spark** — running distributed processing without cluster management
- **Feature engineering pipeline** — output format expectations for downstream training jobs

---

## Context

Part of the **CTA AWS ML Engineering** course lab series.  
Post-course consolidation — one lab per day, committed to GitHub.

- ✅ Lab 2: Data Processing with SageMaker Processing + Spark (this repo)
- ✅ Lab 3: Training a model with SageMaker
- ✅ Lab 4: HPO with SageMaker HyperparameterTuner
- ✅ Lab 5: Blue/Green Linear Traffic Shifting
- ✅ Lab 6: SageMaker Pipelines + Model Registry
- ✅ Lab 7: Model Monitor + drift detection loop

**Target:** AWS Machine Learning Engineer Associate (MLA-C01) — September 2026

→ [github.com/xdt-ai](https://github.com/xdt-ai)
