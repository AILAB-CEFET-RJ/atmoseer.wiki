# Retrieving data from the SBGL sounding station

After retrieveing and preprocessing data for a WSoI, we can go ahead and execute other steps of the pipeline to produce a forecasting model trained only on the variables observed by that weather station. In such case, the only data source used to train the forecasting model would be the weather station of interest. However, AtmoSeer also allows to merge one or more data sources before training the forecasting model. This is useful in situations where we know other data sources have the potential to provide useful features to train the forecasting model.

As an example, we are going to retrieve observations from another data source, the SGBL sounding station. The SBGL airport has an upper-air (or sounding) station for producing regularly atmospheric soundings twice a day, the atmospheric profile of pressure, air and dewpoint temperature, relative humidity, and wind (direction and speed), from the surface up to more than 25 km. The command to retrieve observations from such station is the following:

```
python src/retrieve_as.py --station_id SBGL --start_year 2023 --end_year 2023
```

A graphical perspective of the [retrieve_as.py](https://github.com/MLRG-CEFET-RJ/atmoseer/blob/main/src/retrieve_as.py) script is shown below.

```mermaid
graph TD;
    retrieve_as.py-->./data/as/SBGL_2023_2023.parquet.gzip;
    start_year=2007-->retrieve_as.py;
    end_year=2023-->retrieve_as.py;
    station_id=SBGL-->retrieve_as.py
```

After the sounding data is retrieved, some pre-processing is needed. In particular, we have to run the script, that computes several [instability indices](https://profhorn.aos.wisc.edu/wxwise/AckermanKnox/chap11/TW_Index.html) from the retrieved observations. The AtmoSeer command to generate these indices is the following:

```
python src/gen_sounding_indices.py --input_file ./data/as/SBGL_1997_2023.parquet.gzip --output_file ./data/as/SBGL_indices_1997_2023.parquet.gzip
```

# Retrieving data from ERA5 simulations
