## Creating Compute Engine Instance 

1. In the GCP Console, on the Navigation menu (8ab244f9cffa6198.png), click Compute Engine.
1. Click Create and wait for a form to load. You will need to change some options on the form that comes up.
1. For Name, leave the default value, for Region, select us-central1, and for Zone, select us-central1-a.
1. For Identity and API access, in Access scopes, select Allow full access to all Cloud APIs
1. When the instance you just created is available, click SSH
1. You can now use the command line on the machine! Sudo, install git and stuff. 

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