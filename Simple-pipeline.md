# Retrieving data from a weather station of interest

The first step in every AtmoSeer pipline is to get access to the historical data observed by a weather station of interest (WSoI). By definition, a WSoI is a weather station for which we want to build a forecasting model. Say we want to retrieve data from the weather station A652 (which is one of the stations comprising the INMET system) from 2007 to 2023. The AtmoSeer script to retrieve data from the INMET observation system is called [retrieve_ws_inmet.py](https://github.com/MLRG-CEFET-RJ/atmoseer/blob/main/src/retrieve_ws_inmet.py). An example to retrieve historical data from a WSoI identified by A652 is provided below:

```
python src/retrieve_ws_inmet.py -s A652 -b 2007 -e 2023 --api_token TOKEN
```

The following diagram depicts the information flow through the script that retrieves data from INMET weather station. Notice that the retrieved observations are stored in a [Parquet](https://www.databricks.com/glossary/what-is-parquet) file.

```mermaid
graph TD;
    retrieve_ws_inmet.py-->./data/ws/inmet/A652.parquet;
    start_year (2007)-->retrieve_ws_inmet.py;
    end_year (2023)-->retrieve_ws_inmet.py;
    api_token (TOKEN)-->retrieve_ws_inmet.py;
    ws_id (A652)-->retrieve_ws_inmet.py
```

# Preprocessing data from the WSoI

After getting data for a WSoI, we can go ahead preprocess this data. The script [preprocess_ws](https://github.com/MLRG-CEFET-RJ/atmoseer/blob/main/src/preprocess_ws.py) is used for such a task. This script applies several transformations to the retrieved data, some of them are listed below:
- Standardize column names.
- Add a datetime index to the corresponding Pandas.Dataframe
- Drop observations in which the target variable is not defined.
- Create wind-related features (U and V components of wind observations).
- Create hour-related features (sin and cos components) 
- Normalize the weather station data.
- Appliy [sklearn.impute.KNNImputer](https://scikit-learn.org/stable/modules/generated/sklearn.impute.KNNImputer.html) to fill missing values on some features.

An example to invoke such script is shown below.

```
python src/preprocess_ws.py -s A652
```

# Building datasets

After we have preprocessed data from the WSoI and (optionally) other data sources, the next step is to build the train, validation and test datasets to be used to fit the forecasting model.

The script [build_datasets.py](https://github.com/MLRG-CEFET-RJ/atmoseer/blob/main/src/build_datasets.py) joins a set of data sources to build those datasets. The resulting datasets are used to fit the parameters of precipitation models down the AtmoSeer pipeline. Each datasource contributes with a group of features to build the datasets that are going to be used for training and validating the prediction models. Notice that, when joining the user-specified data sources, there is always a station of interest, that is, a weather station that will provide the values of the target variable (in our case, precipitation). It can even be the case that the only user-specified data source is this weather station. 

This script applies several transformations to the specified data sources, some of them are listed below:
- Applies a filtering step, with the purpose of disregarding all observations made between what we consider to be the drought period of a year (months of June, July, and August).
- Uses the value of the `train_test_threshold` command line argument to split between train and test examples.
- Applies sliding window method to build examples (instances) of train/val/test datasets

As an example, the command below joins (preprocessed) data from the WSoI. In this example, no other data source is specified.

```
python src/build_datasets.py -s A652 --train_test_threshold "2021-11-12"
```

As a result of its execution, the [build_datasets.py](https://github.com/MLRG-CEFET-RJ/atmoseer/blob/main/src/build_datasets.py) script produces three numpy arrays corresponding to the train, validation and test datasets. These numpy arrays are stored in a single pickle file.

# Building forecasting models

```
python src/train_model.py -p A652 -t ORDINAL_CLASSIFICATION
```
