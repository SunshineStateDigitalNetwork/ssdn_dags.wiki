# SSDN Metadata Harvesting

The Sunshine State Digital Network harvester is composed of two tools:

* [manatus](https://github.com/SunshineStateDigitalNetwork/manatus) - a configurable data harvesting client
* [Apache Airflow](https://airflow.apache.org) - an open-source ETL application

manatus performs both the harvesting and transformation data.

Airflow schedules and monitors the individial tasks.

## Components

### [mantus_configs](https://github.com/SunshineStateDigitalNetwork/ssdn_dags/wiki/configs.md)
[ssdn_manatus_configs](https://github.com/SunshineStateDigitalNetwork/ssdn_manatus_configs) store
the harvesting and transformation data required by manatus. Partner data sources and transformation
options are encoded here for manatus.

### [manatus_maps](https://github.com/SunshineStateDigitalNetwork/ssdn_dags/wiki/maps.md)
[ssdn_manatus_maps](https://github.com/SunshineStateDitalNetwork/ssdn_manatus_maps) is the repository
holding the maps used by manatus for data transformation.

### [SSDN DAGS](https://github.com/SunshineStateDigitalNetwork/ssdn_dags/wiki/dags_main.md)
[ssdn_dags](https://github.com/SunshineStateDigitalNetwork/ssdn_dags) contains the information
Airflow needs to instantiate and control the data harvest and transform tasks.

