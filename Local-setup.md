This page provides instructions about how to run the app on your local machine.

## Prerequisites

Frontend Software necessary to run the application locally:
- node
- npx

Backend Software necessary to run the application locally:

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

If you're a Windows user, please install WSL:
- [WSL](https://learn.microsoft.com/en-us/windows/wsl/install)

If you're not a developer, this is all you need! However, if you want to run this application for development purposes, you will also need:

- An IDE ([VS Code](https://code.visualstudio.com/) is recommended)
- [Python](https://www.python.org/)
- [Git Secrets](https://github.com/awslabs/git-secrets#installing-git-secrets)
- [Prettier js](https://prettier.io/)
- [Black](https://github.com/psf/black)

Let this serve as a comprehensive checklist. This guide will explain how to set up everything listed here, so don't worry about having to do it all at once right away.

## Running the frontend locally

There are two ways to run the frontend locally: directly from node or using nginx.  All cloud.gov environments are using nginx so that offers the most fidelity but using node may be more responsive and offers different console output.

Either way, you need to have `npm` installed. In a terminal, navigate to the `fecfile-web-app/front-end` directory and install packages with:
```
npm install
```

### Direct node

To start a local server that hosts the front end of the application, execute:
```
npx -p @angular/cli ng serve
```

If you're a developer and encounter an issue where your frontend code isn't compiling after you save your changes, run this to start the frontend instead:
```
npx -p @angular/cli ng serve --poll 2000
```

### nginx docker

Alternatively, run the frontend in an nginx docker container by running the following bash script from the `fecfile-web-app/front-end` directory:
```
./scripts/run-nginx-local.sh
```

There are many optional arguments that you can pass to this script.  For a list of them, run:
```
./scripts/run-nginx-local.sh --help
```

The most useful of these is _watch mode_.  When run in watch mode, the system detects when you make edits to files locally, rebuilds the app, and sends a refresh signal to the browser.  To run in watch mode, run:
```
./scripts/run-nginx-local.sh --watch
```

#### Dependencies

At the very minimum, you will need Docker installed.  See [below](#docker) for instructions on installing it.

If you want to run in _watch mode_ you will additionally need the `inotify-tools` and `BrowserSync` packages. The script will alert you to any missing dependencies.

<br />

Either way, the frontend is accessed through your browser at port [4200](http://localhost:4200/).

## Running the Backend locally

Before you can access the application, you will also need to start the backend.

### Docker

First, install [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)

### Django Secret Key

Before running the backend, You will need to define a DJANGO_SECRET_KEY. Locally you can just add something like this your `.bashrc` file:
`export DJANGO_SECRET_KEY="thisismykey"` If you're a Windows user, open WSL to read and edit this file. 

To generate a secret key, navigate to the `django-backend folder` in `fecfile-web-api`. You can run this command to generate one from the Python interpreter directly:

```
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

Alternatively, you can use a package like [djecrety](https://djecrety.ir/).

### EFO

Next, you'll need to integrate with EFO.

By default EFO services (print/upload) will be mocked.
To integrate with EFO, open `docker-compose.yml` in `fecfile-web-api` to set the following environment variables:

```
# Test EFO Services (for test filings):
export MOCK_EFO_FILING=False
export EFO_FILING_API_KEY="EFO_get_this_from_team_member"
```

### OpenFEC

The default PRODUCTION_OPEN_FEC_API_KEY and STAGE_OPEN_FEC_API_KEY key has a very low rate limit -
for a better key, reach out to a team member or get one at https://api.open.fec.gov/developers/

## Additional Instructions for Contributors

### Git Secrets

You'll need to set up git secrets to protect yourself from committing sensitive information such as passwords to the repository.

- First install AWS git-secrets utility in your PATH so it can be run at the command line: https://github.com/awslabs/git-secrets#installing-git-secrets
- Once you have git-secrets installed, run the `fecfile-web-api/install-git-secrets-hook.sh` shell script in the root directory of your cloned `fecfile-web-api` repo to install the pre-commit hooks.
  NOTE: The pre-commit hook is installed GLOBALLY by default so commits to all cloned repositories on your computer will be scanned for sensitive data. See the comments at the top of the script for local install options.
- See the git-secrets [README](https://github.com/awslabs/git-secrets#readme) for more features.

#### Git Secrets tips:
- Run `git secrets --scan` to search for pattern matches without committing anything.  This searches based on your current working directory, so run it from the root of a repo or you'll potentially miss matches.
- Running and/or re-running `./install-git-secrets-hook.sh` will add new patterns to your global git config, but it won't _remove_ any.  To remove any unwanted patterns, you'll need to edit your global git config manually.

### Code formatting

#### API

On this project, we use [Black](https://github.com/psf/black) as our Python code formatter.

- Install using `pip install black`.
- If using VS Code, install the Black extension from Microsoft and then add (or update) the following section of your `settings.json` to the following so that code is formatted on save:

```
"[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true
}
```

- To format a specific file or directory manually, use `black <file_or_directory>`

[Prettier js](https://prettier.io/) is the Typescript/HTML/SCSS formatter used on the project.

In VS Code install the `Prettier - Code formatter`.
In your VS Code settings, set the following:
```
"[html]": {
  "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[typescript]": {
  "editor.defaultFormatter": "esbenp.prettier-vscode"
},
"[scss]": {
  "editor.defaultFormatter": "esbenp.prettier-vscode"
},
```
Make sure that there are not prettier settings in your settings file that will override the ones in `prettierrc.js`

VS Code allows you to format a file automatically when you save it. To enable this, open Settings and search for "format on save". Check the box of "Editor: Format on Save".

### Commit local code changes to origin daily

As a best practice policy, please commit any feature code changes made during the day to origin each evening before signing off for the day.

### Google-style inline documentation

The project is using the Google Python Style Guide as the baseline to keep code style consistent across project repositories.
See here for comment style rules: https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings

## Docker basic usage

When running docker compose your current directory will need to be fecfile-web-api. The reason for this is that docker compose looks for docker-compose.yml to be in the same directory where it's run. You will also need at least 3GB of memory allocated for docker during the build.

### Spin up the containers
```
docker compose up
```

### Shut down the containers
```
docker compose down
```

### See all running containers
```
docker ps
```

### Running commands in a running container
```
docker exec <container name> <command>
```

### Rebuilding containers
```
docker compose build [<container name>] [--no-cache]
```

When running docker compose your current directory will need to be fecfile-web-api. The reason for this is that docker compose looks for docker-compose.yml to be in the same directory where it's run. You will also need at least 3GB of memory allocated for docker during the build.

### Spin up the containers
```
docker compose up
```

## Debugging in the API

VSCode supports Python remote attached debugging to allow setting breakpoints, stepping through the API code, examining variables, etc.  To set this up, perform the following steps:
1. Modify the `entrypoint.sh` file with the following:
* add `pip install debugpy -t /tmp` near the top of the file (somewhere after the shebang)
* update the `exec gunicorn ...` to prepend `python /tmp/debugpy --wait-for-client --listen 0.0.0.0:5678 -m` to `gunicorn` keyword
* add `--timeout 90` to the end of the line
* after this, the line should look similar to the following: `exec python /tmp/debugpy --wait-for-client --listen 0.0.0.0:5678 -m gunicorn --bind 0.0.0.0:8080 fecfiler.wsgi -w 1 --reload --timeout 90`

2. Update `Dockerfile` to change `EXPOSE 8080` to be `EXPOSE 8080 5678`
3. Update `docker-compose.yml` `api` section to contain the following ports definition:
```
ports:
  - "5678:5678"
```
4. Replace the `fecfile-web-api/.vscode/launch.json` with the following:
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python Debugger: Current File",
            "type": "debugpy",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal"
        },
        {
            "name": "Python Debugger: Remote Attach",
            "type": "debugpy",
            "request": "attach",
            "connect": {
                "host": "localhost",
                "port": 5678
            },
            "pathMappings": [
                {
                    "localRoot": "${workspaceFolder}/django-backend/fecfiler",
                    "remoteRoot": "/opt/nxg_fec/fecfiler"
                }
            ],
            "django": true,
            "justMyCode": true
        }
    ]
}
```
5. run on the api "sudo docker compose up --build"
6. run the run config in vscode via the debug menu `Python Debugger: Remote Attach`
7. you will see the api wait when it is started until you run the run config to finish it's initialization.
   then you can add breakpoints where you will and hit the api and it will break on those and you can inspect things.


## Debugging in the APP
When running locally, you can debug the application by opening developer tools (F12):
* Clicking the `Sources` tab and browsing to localhost:4200/src/...<.ts_source_file>.  You can click to add breakpoints, inspect variables, etc.  
* You can also use the `Elements` tab to select html elements directly and toggle css using the `Styles` subtab.
* The `Application` tab allows you to inspect cookies and local storage.
* The `Network` tab allows you to view http requests and inspect requests and responses (codes, body, header, etc).
* The `Console` tab allows you to view any logged output from the app.

Debugging can be accomplished when running locally or in the develop environment.  In higher environments where the code is minified/bundled, you will not be able to debug individual source files.