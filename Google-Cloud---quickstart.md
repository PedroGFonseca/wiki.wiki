### Transferring files 

### Transferring files 
Transfer files from local machine to instance:   
`gcloud compute scp [LOCAL_FILE_PATH] [INSTANCE_NAME]:~`  
If you need to transfer a folder:  
`gcloud compute scp  --recurse [LOCAL_FILE_PATH] [INSTANCE_NAME]:~` . 