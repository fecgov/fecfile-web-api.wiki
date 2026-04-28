## Certificate commands
* [gen_and_stage_login_dot_gov_cert](https://github.com/fecgov/fecfile-web-api/blob/develop/django-backend/fecfiler/devops/README.md#gen_and_stage_login_dot_gov_certpy) - see also [Login.gov cert rotation](https://github.com/fecgov/fecfile-web-api/wiki/Login.gov-cert-rotation#generating-and-staging-the-certificate)
* [install_login_dot_gov_cert](https://github.com/fecgov/fecfile-web-api/blob/develop/django-backend/fecfiler/devops/README.md#install_login_dot_gov_certpy) - see also [Login.gov cert rotation](https://github.com/fecgov/fecfile-web-api/wiki/Login.gov-cert-rotation#installing-the-certificate)
* [update_creds_service](https://github.com/fecgov/fecfile-web-api/blob/develop/django-backend/fecfiler/devops/README.md#update_creds_servicepy) - see also [Login.gov cert rotation](https://github.com/fecgov/fecfile-web-api/wiki/Login.gov-cert-rotation#prerequisites)
* [backout_login_dot_gov_cert](https://github.com/fecgov/fecfile-web-api/blob/develop/django-backend/fecfiler/devops/README.md#backout_login_dot_gov_certpy) - see also [Login.gov cert rotation](https://github.com/fecgov/fecfile-web-api/wiki/Login.gov-cert-rotation#backout-the-certificate)
* [cleanup_login_dot_gov_certs](https://github.com/fecgov/fecfile-web-api/blob/develop/django-backend/fecfiler/devops/README.md#cleanup_login_dot_gov_certspy) - see also [Login.gov cert rotation](https://github.com/fecgov/fecfile-web-api/wiki/Login.gov-cert-rotation#cleanup-old-public-certificates)

## Django key commands
* [gen_and_install_django_key](https://github.com/fecgov/fecfile-web-api/blob/develop/django-backend/fecfiler/devops/README.md#gen_and_install_django_keypy)
* [clear_fallback_django_keys](https://github.com/fecgov/fecfile-web-api/blob/develop/django-backend/fecfiler/devops/README.md#clear_fallback_django_keyspy)

## Testing
* [gen_locust_load_test_data](https://github.com/fecgov/fecfile-web-api/blob/develop/performance-testing/README.md#optional-prepare-testing-data-with-gen_locust_load_test_data-command)
* [dump_committee_data](https://github.com/fecgov/fecfile-web-api/wiki/Local-loading-of-deployed-data#management-command-single-committee)
* [load_committee_data](https://github.com/fecgov/fecfile-web-api/wiki/Local-loading-of-deployed-data#management-command-single-committee-1)
* load_mocked_committee_data
    * Loads `mock_committee_data.json` from S3 bucket or `committee_accounts/management/commands/committee_data.json` from local container.
    * Syntax: `python manage.py load_mocked_committee_data [--s3]`
* [delete_committee_account](https://github.com/fecgov/fecfile-web-api/blob/develop/performance-testing/README.md#quick-start)
* [get_overview](https://github.com/fecgov/fecfile-web-api/wiki/Common-Queries#management-command)

## Report commands
* delete_committee_reports
    * Delete all reports (and transactions) for a given committee. Optionally also delete contacts associated with the committee.
    * Syntax: `python manage.py delete_committee_reports <committee_id> [--delete-contacts]`
* reset_submitting_report
    * Reset all aspects of an in-progress report submission.
    * Syntax: `python manage.py reset_submitting_report <report_id>`
* fail_open_submissions
    * Set the state of all in-progress report submission tasks to FAILED.
    * Syntax: `python manage.py fail_open_submissions`

## Committee Account commands
* add_user_to_committee
    * Add a user to a committee account.
    * Syntax: `python manage.py add_user_to_committee <user_email> <committee_id>`
* enable_committee_account
    * Enables a committee account.
    * Syntax: `python manage.py enable_committee_account <committee_id>`
* disable_committee_account
    * Disables a committee account.
    * Syntax: `python manage.py disable_committee_account <committee_id>`

## User commands
* reset_security_consent_date
    * Resets the security consent expiration date for the user corresponding to the given email.
    * Syntax: `python manage.py reset_security_consent_date <email>`
* disable_user
    * Disable (or re-enable) a user with a given UUID or email.
    * Syntax: `python manage.py disable_user [--uuid <UUID> | --email <email>] [--enable <true>]`
    * Cloud foundry task: 
      ```
      cf target -s <space>
      cf run-task fecfile-web-api --command "python django-backend/manage.py disable_user --email ***@**.com" --name "disable-user"
      cf logs fecfile-web-api | grep disable-user
      ```

