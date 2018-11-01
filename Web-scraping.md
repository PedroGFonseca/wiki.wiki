# Web Scraping 

### Beautiful soup super basics 
```
from urllib import request, parse, error
from bs4 import BeautifulSoup
import ssl 

# do not require ssl certificate 
ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE

# get a page 
fhand_ = request.urlopen(url_, context=ctx).read()

# make a soup object using beautiful soup
soup = BeautifulSoup(fhand_)

```
