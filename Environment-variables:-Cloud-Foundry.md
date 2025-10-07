# Update environment variables

fec.gov has a good wiki: https://github.com/fecgov/openFEC/wiki/Switch-out-cf-environment-variables

- Switch out env vars with `cf env [appname]` and `cf uups`, **not** cloud.gov dashboard
- Rebuild in Circle, never restage apps in Cloud.gov (causes downtime)