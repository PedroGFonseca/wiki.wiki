## Installing 
`pip3 install pygsheets`

## Authenticating 
### The first time (setting up) 
1. Go to [Google developers console](https://console.developers.google.com/)
2. Create a project (e.g. _my-pyggy-project_)
3. Go to dashboard on the left side menu, and click "enable APIs and services"
4. Find Sheets, and click "enable this API"
5. Click "create credentials"
- Google Sheets API 
- Other non-UI
- Application data
- Not using App engine (unless you are, in which case... yes)
- When asked, chose editor (?) 
- Name the file that you will download `client_secret.json`
- Place the downloaded file in the same directory as your script (it will look there first) 

## 