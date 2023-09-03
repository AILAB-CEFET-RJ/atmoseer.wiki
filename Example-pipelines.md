```mermaid
graph TD;
    retrieve_ws_inmet-->./data/ws/inmet/A652.parquet;
    begin year=2023-->retrieve_ws_inmet;
    end year=2023-->retrieve_ws_inmet;
    api_token-->retrieve_ws_inmet;
    ws_id=A652-->retrieve_ws_inmet
```