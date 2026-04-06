**Streaming Pipeline using Pub/Sub and Dataflow to BQ**

This project demonstrates a basic real-time data pipeline on Google Cloud.

A Pub/Sub topic (df-streaming-emp) is used to ingest streaming data. A Dataflow streaming job reads messages from the topic and loads them directly into a BigQuery table.

Initially, test messages were manually published to Pub/Sub and verified in BigQuery. (pub/sub topic --- messages-- publish message -- json format message -- publish, run the query in bq to check) 
Later, a Python producer script was developed to simulate continuous data streaming by reading records from a CSV file and publishing them to Pub/Sub at fixed time intervals.
(data_gen.py file and used employee_data.csv file )

As the producer sends data, the Dataflow job processes the messages in real time and inserts them into BigQuery, where the data can be queried and validated.
