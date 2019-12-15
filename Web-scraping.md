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

Creates a default context where it does not verify ssl certificates
```
def get_ctx():    
    ctx = ssl.create_default_context()
    ctx.check_hostname = False
    ctx.verify_mode = ssl.CERT_NONE
    return ctx

request.urlopen(url_, context=get_ctx()).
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

### Finding all instances of a particular tag:  
`soup.find_all('p')`

### Just getting the first instance that is found:  
`soup.find('p')`

### More advanced searching: 
Just by class: 
`soup.find_all(class_="outer-text")`  

By class and tag type: 
`soup.find_all('p', class_='outer-text')`

By id: 
`soup.find_all(id="first")`

Getting all links:  
`links = [tag['href'] for tag in soup.find_all('a', href=True)]`

### Using CSS selectors 

Examples of CSS selectors: 

    p a — finds all a tags inside of a p tag.
    body p a — finds all a tags inside of a p tag inside of a body tag.
    html body — finds all body tags inside of an html tag.
    p.outer-text — finds all p tags with a class of outer-text.
    p#first — finds all p tags with an id of first.
    body p.outer-text — finds any p tags with a class of outer-text inside of a body tag.

Using them requires the `select` command:   
`soup.select("div p")`

# Exploring page structure with Chrome DevTools
Go to 
> View -> Developer -> Developer Tools -> [Element panel] 

Right click, then hit Inspect 


References: 
- [Python Web Scraping from DataQuest](https://www.dataquest.io/blog/web-scraping-tutorial-python/)


# Selenium 

## Installing 
pip3 install selenium 

Install [geckodriver](https://github.com/mozilla/geckodriver/releases)

Put geckodriver in the place where selenium will look 
[this](https://www.kenst.com/2016/12/installing-marionette-firefoxdriver-on-mac-osx/) seems to cover it 


```
# Testing to see if it runs
from selenium import webdriver

# open a firefox browser and navigate to a page 
driver = webdriver.Firefox()

# getting a website
driver.get(url)
```

### To get xpath (easier in chrome)
Inspect 
Elements 
right click on the source div 
copy xpath 

```
# Extract data based on xpath
driver.find_elements_by_xpath('//div[@title=buyer name]')

# it is good practice to always close your browser
driver.close()

```

### Finding and clicking a button 
```
driver.find_element_by_css_selector(css_selector).click()
```

### Working example of selenium 
```
# Testing to see if it runs
from selenium import webdriver

opts = webdriver.FirefoxOptions()
opts.headless = True
browser = webdriver.Firefox(options=opts)
browser.get(url)
html_source = browser.page_source
browser.quit()
soup = BeautifulSoup(html_source, 'html.parser')
```
