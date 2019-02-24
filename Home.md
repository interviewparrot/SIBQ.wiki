# SIBQ(Streaming Insert into BigQuery)


### Why did we build SIBQ?
While build the datawarehouse for [InterviewParrot.com](https://InterviewParrot.com) we started relying on Bigquery. The reasons for choosing big query will be published in a separate blog. We have many tables in bigquery and different components operate own those tables. We couldn't find a cleaner integration with any spring boot application. So we decided to build our own library which would be simple.

### Our requirements
We had following requirements:
1. Data can be inserted in streaming way.
2. We wanted a serverless mechanism.
3. We should be able to scale based on number of events 

### What we tried before?
What we started was [Google Cloud Dataflow](https://cloud.google.com/dataflow/). Though it worked and its pretty simple it didn't fit our bill of running serverless. Cloud Dataflow takes care of the instance but you are still charged for running instance. Another limitation which we ran into is we wanted to have all events process through a single pubsub topic, which means additional custom workflow has to be written.

### Our design
In our system at the time of writing we had two types of events.
1. Database entity creation events.
2. Website business logic events.

We created a base event message which some properties which we wanted to go in data warehouse regardless of event type.

We create a single pubsub topic for all the datawarehouse events.
Each Datawarehouse event contained some header fields and the payload field which was the actual data for the table in datawarehouse. 
We had a Google cloud functions which was subscribed to the pubsub topic.
The job of the Cloud functions is to parse the header information from the Message and redirect the message to the right bigquery table

![](https://github.com/interviewparrot/SpringBootBQ/blob/master/SpringBootBQ.png)

### Latency Impact/ Failure handling
A question which might be coming to your mind that isn't the publishing to pubsub topic cause latency impact. Or worst case what is pubsub calls fails.
We try to handle that situation with an embedded DB solution.
We use [RocksDB](https://rocksdb.org/) for it. 
We choose rocks DB for following reasons
1. Faster writes
2. We can iterate over entries in sequence.

Essentially think of it as a fast append only buffer for our use-case.