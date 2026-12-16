# Unit tests

## From local CLI
```
docker exec -it fecfile-api python3 manage.py test [-k <test name>]
```

## From container shell
Drop into the API container with:
```
docker exec -it fecfile-api bash -H
```

You can then run unit tests with:
```
python3 manage.py test [-k <test name>]
```

## fecfile-validate tests
To run the `fecfile-validate` tests, from the fecfile-validate directory run `python3 -m pytest`.  You may need to run `pip install pytest` first.

<br />

# Testing preview/filing submissions to EFO

- Retrieve the  `EFO_FILING_API_KEY` value from the `stage` environment (use cloud.gov dashboard or `cf env fecfile-web-api`) and save it to the `EFO_FILING_API_KEY` env var locally

- Find a committee ID you have the electronic filing password for. You can set this up yourself https://www.fec.gov/help-candidates-and-committees/filing-reports/electronic-filing/create-fecfile-plus-test-committee/ or ask a team member in slack to borrow one of theirs

- In `committee_data.json`, change filing ID in `"committee_id": "C99999999",` to a committee  ID you have the efiling password for.
- In `user_data.json`, change `"model": "committee_accounts.CommitteeAccount"` `committee_id": "C99999999",` to a committee  ID you have the efiling password for.

- Delete and rebuild docker images with `MOCK_EFO_FILING=False EFO_FILING_API_KEY=$EFO_FILING_API_KEY docker compose up -d` (you may need to delete `fecfile-db`)

- Log in to `Double Admin Test PAC Committee` and make sure it has the new committee ID (you may need to scroll to the bottom of the list)

- Keep in mind that filings will show up in your filed reports as if you had filed in stage, which could make your account filing history in fecfile+ weird - you may want to test F99 if that suits your needs

- Test preview

- Test filings (remember these are public!)

- Check out your filings on https://docquery.stage.efo.fec.gov/cgi-bin/forms/{committee_id}/

# Locust testing
See [Locust testing](https://github.com/fecgov/fecfile-web-api/wiki/Locust-testing) wiki page.

<br />

# Monitoring containers
```
docker stats
```

## Viewing logs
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

The `-f` (follow) flag causes the command to continue to output log messages as they occur until the user issues a break.