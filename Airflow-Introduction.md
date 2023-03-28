# Airflow

Airflow is an open-source Extract, Transform, and Load application supported by the Apache
Foundation. SSDN uses Airflow to schedule, launch, and monitor data harvest and transformation
tasks.

## [[Airflow's Interface|Airflow-menus]]


## [[DAGs|DAGs-main]]

Data pipelines, consisting of multiple tasks, are defined in Airflow documents called DAGs.

SSDN maintains four main DAGs.

1. [`ssdn_single_harvest`]() - for testing new partner harvests
2. [`ssdn_single_transform`]() - for testing new partner transforms
3. [`ssdn_dynamic_harvest`]() - a full data pipeline
4. [`submit_to_dpla`]() - a DAG for depositing submissions in SSDN's s3 bucket


## [[Understanding errors in Airflow|Airflow-errors]]


## Dashboard Overview

Airflow supplies a dashboard where tasks can be launched and monitored manually.

Visit blah blah and input your username and password.

The DAG page lists the available DAGs and their run states.

Individual DAG pages list the individual tasks, their statuses and various views of their
states and run details.



