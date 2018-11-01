# Web Scraping 

## Beautiful soup super basics 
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

## Web super basics 
### tags: 
- \<html>: wraps the whole thing 
- \<head>: data about the title etc, which isn't useful for we scraping 
- \<body>: where the juice is! 
- \<p>: paragraph
- \<a>: links. The href property determines where the link goes 
- \<div>: division of the page 
- \<b>: bold 
- \<i>: italic 
- \<table>: eh... table.
- \<form>: input form

### properties:
Properties are optional, and don't change how things get rendered. They are however useful in web scraping.
- class: can be shared between elements 
- id: unique 

