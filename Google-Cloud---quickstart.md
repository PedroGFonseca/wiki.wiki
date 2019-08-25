### connecting to instance 
Go the instance page, click to the arrow next to ssh, get gcloud command line 

### Transferring files 
Transfer files from local machine to instance:   
`gcloud compute scp [LOCAL_FILE_PATH] [INSTANCE_NAME]:~`  
If you need to transfer a folder:  
`gcloud compute scp  --recurse [LOCAL_FILE_PATH] [INSTANCE_NAME]:~` . 