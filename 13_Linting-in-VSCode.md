1. Make sure vscode is using the same python interpreter as the command line:

To check the current python in command line;
```py
which python
```

then `ctrl+shift+p`
```py
>Python: Select Interpreter
```
2. Update these modules:
```py
pip install --upgrade flake8
pip install --upgrade autopep8
```
3. Make sure all python directories such as `scripts` and `lib\site-packages` are on `PATH`

4. In VSCode preferences, add:
```py
  "python.formatting.provider": "autopep8",
  "python.formatting.autopep8Args": ["--max-line-length=150", "--ignore", "E402"],
```