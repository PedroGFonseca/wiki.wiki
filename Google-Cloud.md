# Quickstart
### connecting to 
Go the instance page, click to the arrow next to ssh, get gcloud command line 

### Transferring files 
Transfer files from local machine to instance:   
`gcloud compute scp [LOCAL_FILE_PATH] [INSTANCE_NAME]:~`  
If you need to transfer a folder:  
`gcloud compute scp  --recurse [LOCAL_FILE_PATH] [INSTANCE_NAME]:~` . 

## Compute Engine Instances 
- Used to compute 
- Should not be left permanently on, should only go on when needed 
- You can generally find a VM with the configuration that you need 

### How to create them 
1. In the GCP Console, on the Navigation menu (8ab244f9cffa6198.png), click Compute Engine.
1. Click Create and wait for a form to load. You will need to change some options on the form that comes up.
1. For Name, leave the default value, for Region, select us-central1, and for Zone, select us-central1-a.
1. You can customize the number of cores and memory 
1. In the boot disk you can choose Ubuntu. Alternative you can use images, not sure if that's useful
1. For Identity and API access, in Access scopes, select Allow full access to all Cloud APIs (this will allow you to reach cloud storage)
1. Decide whether to allow it to access the internet (http and https) 
1. When the instance you just created is available, click SSH
1. You can now use the command line on the machine! Sudo, install git and stuff. 

Notes: 
- you can also do all this with command line 

![](https://i.imgur.com/umAka0X.png)

## Cloud storage 
There are multiple types of storage. Cloud storage stages the data for any of the following: 
- Cloud SQL (SQL database)
- BigQuery (Data warehouse)
- Dataproc (Hadoop Cluster)

The best practice is to de-couple the data storage from the compute engine. Cloud storage is blob storage (stores raw data). This storage is persistent and replicated (and can be shared with other GCP products).

GS util (which is part of the gcloud sdk) contains the command line to copy files to the storage. 
Example of copying (from local) all sales files to the acme-sales storage bucket:
- `gsutil cp sales*.csv gs://acme-sales/data/`   
- You can also use `rm`, `ls`, `mv` etc. 
- You can also use this as API calls in a REST API, and a Python API for it.

If you need to frequently read/write, or the data is streaming in, then cloud storage is **not** a great option. In that case it is better to have the data on disk. 

#### Creating a bucket: 
- In the GCP Console, on the Navigation menu, click Storage.
- Click Create Bucket.
- For Name, enter your Project ID, then click Create. 
- To find your Project ID, click the project in the top menu of the GCP Console and copy the value under ID for your selected project.

Example of publishing to the web (Can be an html file):  
`gsutil acl ch -u AllUsers:R gs://<YOUR-BUCKET>/earthquakes/*`

## Cloud SQL 
- You can have it only up when you need it, and have flexible pricing 
- Particularly good when you don't need it 24/7 
- You can schedule backups 
- You seem to have to whitelist your IP, not obvious 

## Datastore 
- Used to go to petabytes 
- You write entire objects 
- Great for hierarchical 
- You can then search in some crazy ass way 
- May replace SQL 
- Is like a persistant hashmap 
- Returns iterables from search 
- Feels a lot more object oriented 

## Bigtable 
- Useful for high throughput data
- Good for writing petabytes 
- Not great for editing a single entry 
- Scaleable flattened data 
- Search based on key 
- Stocks would probably fall under this one 
- "Tall and narrow"
   - For instance instead of having booleans, you might have a single colummn with a list of the cols where it is true 

## BigQuery 
- Query language 
- Looks a lot like SQL 
- Accessible through the browser 
- Serverless data warehouse 
- One of the advantages of using a global data warehouse like BigQuery is that you get to mash up unrelated datasets quite easily.

#### How to write to Big Query 
- Should not to be too tricky 
- You can also stream data using Cloud Data Flow and do queries on the fly if needed 
- Alternatively you can leave the data as it is (raw), and make a federated data store
- You can do JOINs from a Google sheet to a big ass database using big table to do a query 

#### DataLab 
- Jupyter notebook for python code 
- Used to indteract with Big Query 
- You can adapt the VP that's running the notebook server, and the notebook can persist in Github, etc 

#### Starting datalab
- In cloud shell use `datalab create` 
- Or `datalab create` from local command line if you have gcloud installed locally 

#### BigQuery and notebooks 
- python package: `google.datalab.bigquery as bq`
- the combo allows notebooks to work on top of huge datasets 
-

## Tensorflow 
- When you have a column which has values that appear fewer than 5 times, you should discard them, or it will tend to overfit (memorize) that particular number. For instance this may happen with day number 77 in a two year dataset.

## Cloud shell 
Google Cloud Shell provides command-line access to your GCP resources. From the GCP Console click the Cloud Shell icon on the top right toolbar

## CloudML Engine (Prebuilt ML models) 
- No-ops ML at scale 
- You can use ML APIs directly 

## Data processing architectures 

### Cloud Pub/Sub (Asynchronous processing)
- Balanced loads 
- Gives high scalability and availability 
- Decouples producers and consumers of data in large organizations and complex systems
- Interestingly, allows the message to be delivered in one Google location, and transported in the internal fiber
- Pub/sub is the serverless global message queue

### Dataflow (Serverless data pipelines) 
- Dataflow is Noops data pipelines in Java or Python 
- related to apache beam
- Dataflow can apparently be an alternative to Spark
- Excellent for real time arriving data 


## Pricing: 
- The calculator seems quite useful 

## General notes: 
- google.cloud.solutions has some boilerplates which may be relevant 
- The idea is to have as few ops as possible 
- You chose the number of cores and memory, and they take care of the rest 
- Discounts are applied after the fact (e.g. if you ran for an entire month, it retroactively becomes a monthly bill, 15% discounted) 
- You can have pre-emptible machines, where you get a large discount for allowing people who pay full price to take it up. Good for fault tolerant jobs. 

## Resources: 
* [Reading & Writing](https://cloud.google.com/appengine/docs/standard/python/googlecloudstorageclient/read-write-to-cloud-storage) 
* [App engine & Google Cloud Storage example](https://cloud.google.com/appengine/docs/standard/python/googlecloudstorageclient/app-engine-cloud-storage-sample)
* [Cloud Storage using Python](https://cloud.google.com/python/getting-started/using-cloud-storage)
* [Setting up](https://cloud.google.com/appengine/docs/standard/python/googlecloudstorageclient/setting-up-cloud-storage)
* [Getting serving URL](https://stackoverflow.com/questions/20851179/how-do-i-get-the-serving-url-for-google-cloud-storage-file-objects-on-app-engine)
* [Clear example request](https://stackoverflow.com/questions/6566383/clear-example-of-using-google-app-engine-images-get-serving-url)
* [Which product Diagrams](https://medium.com/google-cloud/a-gcp-flowchart-a-day-2d57cc109401)
* [Serverless functions](https://medium.com/google-cloud/deploying-a-python-serverless-function-in-minutes-with-gcp-19dd07e19824)