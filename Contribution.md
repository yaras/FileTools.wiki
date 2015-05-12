# Preparing environment

## virtualenv

After clean checkout go do root directory and create new virtual environment:

```virtualenv env```

## envrionment activation script

I use script `activate_env.bat` with content:

```
call env\\scripts\\activate.bat
pip install -r requirements.txt
set PYTHONPATH=%CD%;%PYTHONPATH%
echo %PYTHONPATH%
```

## start work

Run:

```
activate_env.bat
```

## run tests

```
cd checksumprovider\tests && run_tests.bat
```