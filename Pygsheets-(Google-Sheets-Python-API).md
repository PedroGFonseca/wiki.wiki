## Installing 
`pip3 install pygsheets`

## Authenticating 
### The first time (setting up) 
1. Go to [Google developers console](https://console.developers.google.com/)
2. Create a project (e.g. _my-pyggy-project_)
3. Go to dashboard on the left side menu, and click "enable APIs and services"
4. Find Sheets, and click "enable this API"
5. Find Drive, and click "enable this API" (it won't work without this step!)
5. Click "Credentials" on the left side panel  
6. Go to OAuth consent form and fill in the compulsory fields. Click save.
7. On the line of your new credential, click the Download (down arrow, on the far right)
8. Call your file `client_secret.json` and place it next to the script 
- Alternatively you can parametrize a location 