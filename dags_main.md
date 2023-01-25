# SSDN DAGS
[ssdn_dags](https://github.com/SunshineStateDigitalNetwork/ssdn_dags) contains the information
Airflow needs to instantiate and control the data harvest and transform tasks.

## Testing DAGs

Two DAGs are for testing new partners and new maps:

* `ssdn_single_harvest`
* `ssdn_single_transform`

Both need to be started with the "Trigger DAG with config" launch option.

![image](https://user-images.githubusercontent.com/10052068/214117524-cf584168-f87d-4319-81ce-ec422fbdfa96.png)

## Production DAG

`ssdn_dynamic_harvest` is the production harvest DAG. It dynamically interates through 
manatus configs to harvest, map, and enhance partner data.

All configuration is managed through the 
[`ssdn_manatus_configs`](https://github.com/SunshineStateDigitalNetwork/ssdn_manatus_configs)
repository. See the page on [updating configs](https://example.org) for instructions on
managing and charging partner harvests.

