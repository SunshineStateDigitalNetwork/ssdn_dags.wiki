# SSDN Metadata Harvester

## Components

The Sunshine State Digital Network harvester is composed of two tools:

* [manatus](https://github.com/SunshineStateDigitalNetwork/manatus) - a configurable data harvesting client
* [Apache Airflow](https://airflow.apache.org) - an open-source ETL application

manatus performs both the harvesting and transformation data. Airflow schedules and 
monitors the individial tasks. Here is a visual overview of all of the pieces:

![2022_harvest_infrastructure_diagram](https://user-images.githubusercontent.com/10052068/216139238-aeaef2e2-6d4a-441f-94ec-8ac8489ef6b9.png)

### [[Airflow|Airflow-Introduction]]

Airflow organizes data pipelines into documents called DAGs. DAGs are python files 
containing instructions for individual tasks. Tasks can be anything from python functions
to bash shell commands. Additionally, the DAG ties the tasks together using logic that 
defines upstream and downstream tasks, dependancies, and instructions for handling failed
tasks.

DAGs can be scheduled to run automatically at specific time-frames, or they can be 
triggered mantually from the Airflow dashboard.

### [[Manatus|Manatus-Introduction]]

Manatus is a metadata harvester written in python. Harvests and transforms are
controlled through configuration files or the command line. Manatus supports multiple 
metadata formats and custom partner metadata mapping.

See the [manatus documentation](https://manatus.readthedocs.io/)
for instructions on initial set up and running.


## Related Repositories

### [[mantus_configs|Manatus-configs]]
[ssdn_manatus_configs](https://github.com/SunshineStateDigitalNetwork/ssdn_manatus_configs) store
the harvesting and transformation data required by manatus. Partner data sources and transformation
options are encoded here for manatus.

### [[manatus_maps|Manatus-maps]]
[ssdn_manatus_maps](https://github.com/SunshineStateDitalNetwork/ssdn_manatus_maps) is the repository
holding the maps used by manatus for data transformation.

### [[SSDN DAGS|DAGs-main]]
[ssdn_dags](https://github.com/SunshineStateDigitalNetwork/ssdn_dags) contains the information
Airflow needs to instantiate and control the data harvest and transform tasks.

