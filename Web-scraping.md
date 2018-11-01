# Web Scraping 

## Code snippets 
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

## Requests library 
```
import requests
page = requests.get("http://dataquestio.github.io/web-scraping-pages/simple.html")
page.status_code
```
Outputs
> 200

Which means the page has been "GET'ed" successfully. 

```
page.content
# outputs the following:
b'<!DOCTYPE html>\n<html>\n    <head>\n        <title>A simple example page</title>\n [...]
```

## Beautiful Soup

### Starting: 
```
from bs4 import BeautifulSoup
soup = BeautifulSoup(page.content, 'html.parser')
```

You can now get the pretty html:  
`print(soup.prettify())`

Getting the children (first level indents)
list(soup.children)

Inspect the first level objects:   
`[type(item) for item in list(soup.children)]`  
Outputs:   
`[bs4.element.Doctype, bs4.element.NavigableString, bs4.element.Tag]`  

### Getting children iteratively 
We're generally only interested in the Tag element, which in turn contains more tags.

Call the Tag element "html", as an object:  
`html = list(soup.children)[3]`

Now get its own children:  
`list(html.children)`

You'll generally want to go for the `body` tag at this point:  
`body = list(html.children)[<whatever position it is at>]` 

Then keep going in this `get children`, `something = the bit we want` pattern until you've isolated it. Let's call out isolated piece `p`

### Getting text: 
Time to get some text!  
`p.get_text()` 

