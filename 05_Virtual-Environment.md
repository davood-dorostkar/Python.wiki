## Install
```
python -m pip install --user virtualenv 
```
## Make V-env
> It will make a folder named `envName` in the current directory with all required files.
```
python -m venv envName 
```
## Use V-env
```
source envName/Scripts/activate 
deactivate 
```
## Export 
```
pip freeze > requirements.txt
```