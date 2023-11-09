## Install
```py
python -m pip install --user virtualenv 
```
## Make V-env
> It will make a folder named `envName` in the current directory with all required files.
```py
python -m venv envName 
```
## Use V-env
```py
source envName/Scripts/activate 
deactivate 
```
## Export 
```py
pip freeze > requirements.txt
```
## Show current running v env
```
pip -V
```