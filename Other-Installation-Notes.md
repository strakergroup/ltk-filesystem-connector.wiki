## Tips ##
The Lingotek Filesystem-Connector is written in Python, so it runs on most systems. Should you run into any issues, below are some suggestions and troubleshooting tips.

### virtualenv ###
Like most Python development tools, you might consider installing inside a virtualenv [(with a virtualenv wrapper)] (https://virtualenvwrapper.readthedocs.io/en/latest/), but it can be installed globally using sudo as well.

```
pip install virtualenvwrapper
```

```
virtualenv venv
```
Where venv is the name of the virtual environment -- it can be anything you want. 
Start the virtual environment:

```
. venv/bin/activate
```
To exit the virtual environment:

```
deactivate
```

Once virtualenv is activated, install the tool and its dependencies:
```
pip install ltk
```


### Insecure Platform Warnings ###

If you are on Ubuntu/Debian and there are build errors or Insecure Platform warning/errors, your system may be missing some packages needed for secure http requests:

```
sudo apt-get install python-dev libffi-dev libssl-dev
```
If there are still Insecure Platform warning/errors, you may need to upgrade existing packages:

```

pip install --upgrade ndg-httpsclient 
```