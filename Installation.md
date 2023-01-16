Here are steps you need to take for using this app:

> ❗ **NOTICE** ❗ \
> You need to add `key.json` to access functions that use Firebase

1. Make sure that you have installed python in version at least 3.10. Also you have to run it on Linux.
1. Clone repository and install required dependencies with custom command.

```bash
git clone https://github.com/QuizlyTeam/ContentApi.git
cd ContentApi
make install
```

:warning: **if you got errors with `make install`, run**

```bash
make virtualenv
source .venv/bin/activate # Activate virtual environment
```

What's more, there are more custom commands! You can check them by running: 
```bash
make help
Usage: make <target>

Targets:
help:             ## Show the help.
show:             ## Show the current environment (only for venv)
install:          ## Install the project in dev mode.
fmt:              ## Format code using black & isort.
lint:             ## Run pep8, black, mypy linters.
test:             ## Run tests and generate coverage report.
watch:            ## Run tests on every change.
clean:            ## Clean unused files.
virtualenv:       ## Create a virtual environment.
switch-to-poetry: ## Switch to poetry package manager.
```

3. Run the API server.

```bash
contentapi
```

Additionally, you can set custom options when running this command. You can check available options by running: 

```bash
contentapi --help
Usage: contentapi [OPTIONS]

  Run the API server.

Options:
  --port INTEGER                  [default: 8000]
  --host TEXT                     [default: 127.0.0.1]
  --log-level TEXT                [default: debug]
  --reload / --no-reload          [default: True]
  --install-completion [bash|zsh|fish|powershell|pwsh]
                                  Install completion for the specified shell.
  --show-completion [bash|zsh|fish|powershell|pwsh]
                                  Show completion for the specified shell, to
                                  copy it or customize the installation.

  --help                          Show this message and exit.
```

4. Run the API server with specified environment.
If you want to switch the default environment (development), you should set CONTENTAPI_ENV variable.

```bash
CONTENTAPI_ENV=production contentapi
```

Available environments: 
- development
- production
- testing

5. Run the API server with docker 🐳.

```bash
docker build -t [image-name] .
docker run --name [container-name] -e "[variable-name]=[new-value]" -p [PORT]:8000 [image-name]
```

Example:
```bash
docker build -t contentapi .
docker run --name contentapi_c -e "CONTENTAPI_ENV=production" -p 8000:8000 contentapi
```

