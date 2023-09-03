```mermaid
graph TD;
    retrieve_ws_inmet.py-->./data/ws/inmet/A652.parquet;
    begin_year=2007-->retrieve_ws_inmet.py;
    end_year=2023-->retrieve_ws_inmet.py;
    api_token=TOKEN-->retrieve_ws_inmet.py;
    ws_id=A652-->retrieve_ws_inmet.py
```