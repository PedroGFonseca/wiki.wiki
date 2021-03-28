_Note: for jupyter stuff go to the [Jupyter section](https://github.com/PedroGFonseca/wiki/wiki/Jupyter)_

## Basic text 

```
with open('readme.txt') as f:
    lines = f.readlines()
```

## Json

### Dumping into json file 
```
import json
with open(path, 'w') as fp:
    json.dump(data, fp)
```

### Loading from json file
```
with open(path) as f:
    d = json.load(f)
```

## Definitions (informal): 
- Package: "folder or directory" that contains a __init__.py file. 
- Module: "file that has a .py extension"
- Distribution: how a package relates to others 

## Installing packages 
~`python setup.py install`~ or `pip3 install <package location>` 

#### Install vs develop: 
~`python setup.py develop` is a fast way to "install" by creating symlinks.~

Installing in dev mode: 
```
 pip3 install -e . 
```

## Setup.py basics 
The super basic version is this (system complains a bit): 
```
from setuptools import setup

setup(
    name='package_name',
    py_modules=['my_awesome_script']
)
``` 

### If you have a bit better structure:
```
from setuptools import setup 

setup(
    name='hypercode',
    version='1.0',
    description='all the hypers!',
    author='Johnny',
    author_email='johny@begood.com',
    packages=['hypercode'],  # <-- not path
    install_requires=[
        'doggycode',
        'otherthings'
    ]
    test_requirements = ['pytest']
)
```
### Alternative if you don't want to deal with finding packages 

from setuptools import setup, find_packages

```
setup(name='foo',
      version='1.0',
      packages=find_packages(),
      )
```

### If you want to have a long description on Pypi: 

```
from setuptools import setup 

with open("README") as f:
    long_description=f.read()

setup(
    name='hypercode',
    version='1.0',
    description='all the hypers!',
    long_description=long_description,   # <-- new bit!
    author='Johnny',
    author_email='johny@begood.com',
    packages=['hypercode'],  
    install_requires=[
        'doggycode',
        'otherthings'
    ]
    classifiers=[
    'Development Status :: '4 - beta',
    'License :: OSI Approved :: MIT license',
    'Operating System :: BeOS'
    ]
)
```

# Important! 
- when installing, install via `pip3 install .` inside the package. No clue why it fails otherwise.

### Contributing to Pypi: 
`python setup.py register`  # just claims the space
`python setup.py upload` # actually uploads 
`python setup.py --sign upload` # sign code and upload 