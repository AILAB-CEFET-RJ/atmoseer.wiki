```mermaid
graph TD;
    retrieve_ws_inmet-->./data/ws/inmet/A652.parquet;
    begin_year=2007-->retrieve_ws_inmet;
    end_year=2023-->retrieve_ws_inmet;
    api_token=<TOKEN>-->retrieve_ws_inmet;
    ws_id=A652-->retrieve_ws_inmet
```