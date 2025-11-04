### Frontend

## Set up

# Prerequisites

Software necessary to run the application locally:
- node
- npx

### Running the Front-End locally

From within the 'fecfile-web-app/front-end' directory, install packages with:

```
npm install
```

and run the application with the command:

```
npx -p @angular/cli ng serve
```

to start a local server for the application. The front-end can then be accessed through [your browser at port 4200](http://localhost:4200/).

### Backend

## Prerequisites

Software necessary to run the application locally:
- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

#### Environment variables

You will need to define a DJANGO_SECRET_KEY.  Locally you can just add something like this your rc file:
`export DJANGO_SECRET_KEY="thisismykey"`

By default EFO services (print/upload) will be mocked.
To integrate with EFO, set the following environment variables:

```
# Test EFO Services (for test filings):
export MOCK_EFO_FILING=False
export EFO_FILING_API_KEY="EFO_get_this_from_team_member"
```

*Note* - the default PRODUCTION_OPEN_FEC_API_KEY and STAGE_OPEN_FEC_API_KEY key has a very low rate limit -
for a better key, reach out to a team member or get one at https://api.open.fec.gov/developers/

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

## Local testing

### Running unit tests locally
Drop into the API container with:
```
docker exec -it fecfile-api bash -H
```

You can then run unit tests with:
```
python3 manage.py test [-k <test name>]
```

### Monitoring containers
```
docker stats
```

#### Viewing logs
View logs for a single container:
```
docker logs <container ID> [-f]
```

View logs for all containers:
```
docker compose logs [-f]
```

To view only the error logs:
```
docker logs <container ID> [-f] 1>/dev/null
```

To view only the access logs:
```
docker logs <container-id> [-f] 2>/dev/null
```