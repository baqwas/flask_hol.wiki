The primary steps are:  
* Build and Install  
* Configure the Secret Key  
* Run with a Production Server  
## Build and Install  
### Requisite Package  
Install the **build** package:  
```
$ python3 -m pip install build
```  
### Build the Wheel
Build the wheel for the app:  
```
$ python3 -m build --wheel
```  
The wheel will be placed in the _dist_ subfolder with the following nomenclature:  
{_project name_}-{_version_}-{_python tag_} -{_abi tag_}-{_platform tag_}  
where  
_project name_ =  flaskr  
_version_ = 1.0.0  
_python tag_ = py3  
_abi tag_ = none  
_platform tag_ = any  
### Install the flaskr package  
The complete command is:  
```  
$ python3 -m pip install flaskr-1.0.01-py3-none-any.whl  
```  
Pardon me for using pip in this manner. It is an old habit when python2 & python3 coexisted on the same platform. It is no longer true and the invoking pip directly may be sufficient for the major of environments.  
## Configure the Secret Key  
The default value for the keyword SECRET_KEY should be changed from the public value. A simple way to accomplish this is to generate a hex token as follows:  
```
$ python3 -c 'import secrets; print(secrets.token_hex())'  
```  
Paste the hex token in the config.py file under the sub-folder flaskr-instance:  
```  
SECRET_KEY = <hex token>  
```  
Of course, the config.py file can be leveraged stored other configuration data too.  
## Run with a Production Server  
### Install Production Server  
It is advisable to refrain from using the deployment method for the app to run it in a production environment. The development environment leverages a lightweight server from Werkzeug. The recommended Web Server Gateway Interface (WSGI) server is **Waitress**, running in a virtual environment. Install Waitress in the virtual environment as follows:  
```
(venv_flaskr) $ python -m pip install waitress
```  
The name of the virtual environment, venv_flaskr, is simply an illustration of the command line. The actual name may be different depending on deployment and operations standards for the production server.
### Invoke flaskr app  
The basic method to launch the app using Waitress is shown below:
```  
(venv_flaskr) $ waitress-server --call 'flaskr:create_app'  
```  
