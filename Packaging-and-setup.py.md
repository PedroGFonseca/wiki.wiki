## Definitions (informal): 
- Package: "folder or directory" that contains a __init__.py file. 
- Module: "file that has a .py extension"
- Distribution: how a package relates to others 

## Installing packages 
`python setup.py install` or `pip install <package location>` 

#### Install vs develop: 
`python setup.py develop` is a fast way to "install" by creating symlinks. 

## Setup.py for producing code 
The super basic version is this (system complains a bit): 
```
from setuptools import setup

setup(
    name='package_name',
    py_modules=['my_awesome_script']
)
``` 

If you have a bit better structure:
```
from setuptools import setup 

setup(
    name='hypercode',
    version='1.0',
    description='all the hypers!',
    author='Johnny',
    author_email='johny@begood.com',
    packages=['hypercode'],
    install_requires=[
        'doggycode',
        'otherthings'
    ]
)
```

