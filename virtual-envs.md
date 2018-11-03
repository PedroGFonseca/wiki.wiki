# Virtual environments 
We'll assume unix and python3 

## Installing 
```
pip3 install virtualenv
which virtualenv # this gets you the path 

```

## Creating a virtual env 
```
# navigate to right directory
virtualenv <virtual env name> -p python3  # or path to python3 
```

## Activating a virtual env 
`source <virtual env name>/bin/activate`

## ~Making an alias for `workon`~
Doesn't actually work, must check other options 
```
# open `.bashrc` and add the following: 
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source /usr/local/bin/virtualenvwrapper.sh

# then source .bashrc 
```
 

