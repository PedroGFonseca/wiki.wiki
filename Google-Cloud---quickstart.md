### connecting to instance 
Go the instance page, scroll to the bottom, and find the ssh command

### Transferring files 
Transfer files from local machine to instance:   
`gcloud compute scp [LOCAL_FILE_PATH] [INSTANCE_NAME]:~`  
If you need to transfer a folder:  
`gcloud compute scp  --recurse [LOCAL_FILE_PATH] [INSTANCE_NAME]:~` . 