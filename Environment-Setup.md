## Linux pygraphviz stuff
https://github.com/pypa/pipenv/issues/3372

## MacOS homebrew installation

```
pipenv run pip install --install-option="--include-path=/usr/local/include/" --install-option="--library-path=/usr/local/lib/" pygraphviz
pipenv install  # Installs remaining dependencies
```