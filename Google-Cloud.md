## Creating Compute Engine Instance 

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
- You can generally find a VM with the configuration that you need 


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


## Pricing: 
- The calculator seems quite useful 

## General notes: 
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