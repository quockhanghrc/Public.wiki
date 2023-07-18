Welcome to the Public wiki!

This will be a straightforward guide on how to schedule Python script on GCP using Cloud Function.

![](https://miro.medium.com/v2/resize:fit:1400/1*M_hAvJZVNbKTy86VOlK4QA.png)

Firstly, above process flow can describe how all things work:
1. Cloud Scheduler will send trigger/message on the setup (hourly, daily, weekly,...)
2. Cloud Pub/Sub will consume and send trigger to Cloud Function
3. Cloud Function will process as we scripted

Step 1: Prepare your own Python script
There are 2 basic components
main.py - store all your code
> from google.cloud import storage
> import gcsfs
> import google.auth
> from google.cloud import bigquery
> from google.oauth2 import service_account
> import pandas as pd
> import numpy as np
> import datetime
> import os
> import functions_framework
> import requests, json
> import pytz
> def current_dt():
>     current_timezone = pytz.timezone("Asia/Ho_Chi_Minh") 
>     current_datetime=datetime.datetime.now(current_timezone)
>     return current_datetime


> def boread_api():
>   acc_url = "https://www.boredapi.com/api/activity"
>   acc_info = json.loads(requests.get(acc_url).text)
>   df=pd.json_normalize(acc_info)
>   df['datetime']=current_dt()
>   df['price']=df['price'].astype(float)
>   df['accessibility']=df['accessibility'].astype(float)
>   datetime_string=current_dt().strftime("%Y%m%d_%H%M%S")
>   import_path=f'gs://gcp_data_storage/bored_api/boredapi_'+datetime_string+'.snappy.parquet'
>   df.to_parquet(import_path)
>   return f'Done'

> def hello_pubsub(event,context):
>   boread_api()


requirement.txt - store all necessary packages
`functions-framework==3.*
google-cloud-storage
google-cloud-bigquery
pandas
numpy
datetime
requests
pytz
pyarrow
fastparquet
gcsfs
`