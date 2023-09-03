The first step in every AtmoSeer pipline is to get access to the historical data of a weather station.

```
python src/retrieve_ws_inmet.py -s A652 -b 2007 -e 2023 --api_token TOKEN
```

```mermaid
graph TD;
    retrieve_ws_inmet.py-->./data/ws/inmet/A652.parquet;
    start_year=2007-->retrieve_ws_inmet.py;
    end_year=2023-->retrieve_ws_inmet.py;
    api_token=TOKEN-->retrieve_ws_inmet.py;
    ws_id=A652-->retrieve_ws_inmet.py
```