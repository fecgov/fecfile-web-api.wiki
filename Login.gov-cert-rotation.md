There are three Django management commands to assist in the rotation of the [Login.gov certificate](https://developers.login.gov/testing/#creating-a-public-certificate) for our application.  The rotation process can be completed using these commands as follows:

## Prerequisites:
Note: These prerequisite steps only need run once if the keygen values (such as LOGIN_DOT_GOV_RSA_PK_SIZE) do not exist in the credential service:
1. Login to Cloud Foundry and obtain an OAuth token as follows:
 cf login -a api.fr.cloud.gov  --sso
 cf oauth-token
1. Copy the entire bearer token and paste it into the <token> variable of the following command and dev/stage/prod into the <space> variables (find values in other space or reference the [private document](https://docs.google.com/document/d/19sakCK77M00qVMvyTIrM3ntXx2SRaB3bJzLIhLv1eFE/edit?tab=t.0)).
```
cf rt fecfile-web-api --command 'python django-backend/manage.py update_creds_service "<token>" fec-fecfile <space> fecfile-api-creds-<space>
"{\"LOGIN_DOT_GOV_RSA_PK_SIZE\”:\”<size>\”,
\”LOGIN_DOT_GOV_X509_DAYS_VALID\”:\”<days>\”,
\”LOGIN_DOT_GOV_X509_COUNTRY\”:\”<country>\”,
\”LOGIN_DOT_GOV_X509_STATE\”:\”<state>\”,
\”LOGIN_DOT_GOV_X509_LOCALITY\”:\”<locality>\”,
\”LOGIN_DOT_GOV_X509_ORG\”:\”<org>\”,
\”LOGIN_DOT_GOV_X509_ORG_UNIT\”:\”<org unit>\”,
\”LOGIN_DOT_GOV_X509_COMMON_NAME\”:\”<common name>\”,
\”LOGIN_DOT_GOV_X509_EMAIL_ADDRESS\”:\”<email address>\”}”’
```
3. Execute the above command with replaced variables.  This will add the variables to the credential service that are needed for login.gov cert/private key generation.
4. Verify the command completed successfully by looking for the following entry in the api logs:

 **FINISHED update_creds_service command**

5. Verify that the correct prerequisite variables are installed in the credential service per FEC guidance (again, find values in other environments or in private document):
```
“LOGIN_DOT_GOV_RSA_PK_SIZE”: “<size>”
“LOGIN_DOT_GOV_X509_DAYS_VALID”: “<days>”
“LOGIN_DOT_GOV_X509_COUNTRY”: “<country>”
“LOGIN_DOT_GOV_X509_STATE”: “<state>”
“LOGIN_DOT_GOV_X509_LOCALITY”: “<locality>”
“LOGIN_DOT_GOV_X509_ORG”: “<org>”
“LOGIN_DOT_GOV_X509_ORG_UNIT”: “<org unit>”
“LOGIN_DOT_GOV_X509_COMMON_NAME”: “<common name>”
“LOGIN_DOT_GOV_X509_EMAIL_ADDRESS”: “<email>”
```
***

## Generating and staging the certificate:
1. Login to Cloud Foundry:

`cf login -a api.fr.cloud.gov  --sso`

2. Update/save the following commands to:
set the SPACE variable
set the TASK_NAME variable
don’t change the TOKEN line

run these commands all together:
```
TASK_NAME="<your-task-name>"
SPACE="<space>"
TOKEN="$(cf oauth-token)" 
COMMAND="python django-backend/manage.py gen_and_stage_login_dot_gov_cert \"$TOKEN\" fec-fecfile $SPACE fecfile-api-creds-$SPACE"
cf run-task fecfile-web-api --command "$COMMAND" --name "$TASK_NAME"
```
3. Execute the above command with replaced variables.  This will generate a private key and corresponding x509 public certificate and will stage the certificate in our S3 bucket and the private key in the OIDC_RP_CLIENT_SECRET_STAGING credential service value.
Test markdown?”
4. Verify the command completed successfully by looking for the following entry in the api logs (you can also see in the credential service the new key in the OIDC_RP_CLIENT_SECRET_STAGING variable and the new certificate in the S3 AWS bucket as gen_x509_pk_<timestamp>.crt):
`cf logs fecfile-web-api --recent | grep "$TASK_NAME"`

**FINISHED gen_and_stage_login_dot_gov_cert command**


***


## Installing the certificate:
1. Once the certificate is successfully staged, it can be downloaded from the S3 bucket (see instructions [here](https://docs.google.com/document/d/19sakCK77M00qVMvyTIrM3ntXx2SRaB3bJzLIhLv1eFE/edit?tab=t.0#heading=h.76p3rf2f57sf)) as the following file gen_x509_pk_<timestamp>.crt.  

```
aws s3 ls s3://${BUCKET_NAME} | grep gen_x509_pk_
```
```
aws s3 cp s3://${BUCKET_NAME}/gen_x509_pk_<timestamp>.crt .
```
Note: The certificate file downloaded must be the corresponding public key to the private key found in the OIDC_RP_CLIENT_SECRET_STAGING credential service value, otherwise authentication won’t work.  If you are unsure, you should start over with the Generating and staging certificate instructions.  There may be multiple gen_x509_pk_<timestamp>.crt files for past certificates (these should be periodically cleaned up). 


2. Login to the [login.gov dashboard](https://dashboard.int.identitysandbox.gov/) and edit the “app” you need to rotate the certification for.  

3. Scroll the certificate section and upload the new certificate gen_x509_pk_<timestamp>.crt that you downloaded from S3.
4. If this is production login.gov, you will need to notify login.gov to activate the certificate and wait until they do (which can take up to several weeks). 


5. Once the new certificate is uploaded and activated in the login.gov “app” you are working on, login to Cloud Foundry as follows:
 cf login -a api.fr.cloud.gov  --sso
6. Update/save the following command into an env var (make sure you've got $TOKEN and $SPACE set).
```
COMMAND="python django-backend/manage.py install_login_dot_gov_cert \"$TOKEN\" fec-fecfile $SPACE fecfile-api-creds-$SPACE"
```
7. Get an Oauth token and run the command
`TOKEN="$(cf oauth-token)"`

`cf run-task fecfile-web-api --command "$COMMAND"`

8. Execute the above command with replaced variables.  In the credential service this will copy the live private key (OIDC_RP_CLIENT_SECRET) into the backup variable (OIDC_RP_CLIENT_SECRET_BACKUP) and the staged private key (OIDC_RP_CLIENT_SECRET_STAGING) into the live variable (OIDC_RP_CLIENT_SECRET). 
9. Verify the command completed successfully by looking for the following entry in the api logs:

**FINISHED install_login_dot_gov_cert command**

10. Verify the credential service OIDC_RP_CLIENT_SECRET variable contains your new private key and the OIDC_RP_CLIENT_SECRET_BACKUP variable contains the old one.
11. Restart the API to allow the new key to take effect.
12. At some time in the future, the old certificate can be removed from the login.gov dashboard app using the “Remove this  certificate” option in the edit screen.
13. TEST LOGGING IN
14. NOTE: If the new key/cert doesn’t work for some reason, you can revert to the old OIDC private key before the old certificate is deleted.  This can be done in the Backout the certificate section.

## Backout the certificate:
If the new certificate doesn’t work for some reason, you can backout the new certificate using the following instructions.  **NOTE: this will only work if the installation command was successful and you have not deleted the old certificate in the login.gov dashboard.**
1. Login to Cloud Foundry and obtain an OAuth token as follows:
 `cf login -a api.fr.cloud.gov  --sso`
2. Update/save the following command env var to include the dev/test/stage/prod into the <space> variableS.
 `COMMAND="python django-backend/manage.py backout_login_dot_gov_cert \"$TOKEN\" fec-fecfile <space> fecfile-api-creds-<space>"`
3. Get an Oauth token and run the command
`TOKEN="$(cf oauth-token)"`
`cf run-task fecfile-web-api --command "$COMMAND"`
4. Execute the above command with replaced variables.  This will reverse the credential service installation step by copying the live OIDC private key variable (OIDC_RP_CLIENT_SECRET) to the staging variable (OIDC_RP_CLIENT_SECRET_STAGING) and the backup variable (OIDC_RP_CLIENT_SECRET_BACKUP) to the live key variable (OIDC_RP_CLIENT_SECRET).
5. Verify the command completed successfully by looking for the following entry in the api logs (you can also see in the credential service the old key value in the OIDC_RP_CLIENT_SECRET variable):

**FINISHED backout_login_dot_gov_cert command**

6. Restart the API to allow the new key to take effect.

## Cleanup old public certificates:
Any public certificates that have been staged on S3 should be cleaned up after the verification of the new certificate has been completed in the application.  This task can be completed as follows.
1. Login to Cloud Foundry and obtain an OAuth token as follows:
 `cf login -a api.fr.cloud.gov  --sso`
2. Prepare the following command:
 `cf rt fecfile-web-api --command 'python django-backend/manage.py cleanup_login_dot_gov_certs'`
3. Execute the above command.  This will delete any staged public certs on S3 (including old ones that hadn’t previously been cleaned up).
4. Verify the command completed successfully by looking for the following entry in the api logs (there should also be no old public certs on S3 any longer):

**FINISHED cleanup_login_dot_gov_certs command**