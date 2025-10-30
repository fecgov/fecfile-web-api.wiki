Weekly security checks are handled each week on a rotating basis by a member of the developer team. 

The weekly assignment log can be found in the Google drive 🔒 [here](https://docs.google.com/spreadsheets/d/1SNMOyGS4JAKgXQ0RhhzoX7M2ib1vm14dD0LxWNpssP4) 🔒.

# Snyk security scanning

We utilize Snyk to monitor the FECfile+ GitHub repositories. New developers can access the invitation link [here](https://app.snyk.io/invite/link/accept?invite=93042de6-4eca-4bb5-bf76-9c2e9f895e24&utm_source=link_invite&utm_medium=referral&utm_campaign=product-link-invite&from=link_invite).

Each week, a developer will log into the [Snyk Dashboard](https://app.snyk.io/org/fecfile/projects) and perform the following tasks:

1. Review the vulnerability reports for each of the FECfile+ GitHub repositories.
1. For each vulnerability found:
    1. Write up a ticket to remediate the vulnerability. One ticket per vulnerability, though it is okay to combine multiple vulnerabilities found for a single package if first found on the same day.
    1. The ticket title should contain the package and version that is vulnerable.
    1. The ticket title should contain the deadline date and severity (Critical/high: 30 days from discovery, Medium: 60 days from discovery, Low: 90 days from discovery).
    1. Set the ticket's priority field to High.
    1. Add the ticket to the next upcoming sprint with the "security" label.
    1. Link the created ticket back to the week's Snyk ticket.
    1. Put the ticket in ADQR bucket.
    1. Findings of false positives or accepted risks should also be written up in a ticket with the justification for ignoring it, then put the ticket in Code Review for team review.
1. Update weekly assignment log with tickets created or "None".
1. If tickets were created, move the ticket to PR column and contact the developer team lead to review.  Otherwise (if no new alerts), move the ticket to QA with comment "No new alerts"

# Account lockout/override review
1. Review the cloud.gov logs for any account overrides in the past week using the [Account Override Dashboard](https://logs.fr.cloud.gov/app/dashboards#/view/1b4c4670-88e4-11f0-a44d-ed863569e5ff?_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-2w,to:now))&_a=(description:'',filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'logs-app*',key:'@cf.org',negate:!f,params:(query:fec-fecfile),type:phrase),query:(match_phrase:('@cf.org':fec-fecfile))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'logs-app*',key:'@cf.space',negate:!f,params:(query:prod),type:phrase),query:(match_phrase:('@cf.space':prod)))),fullScreenMode:!f,options:(hidePanelTitles:!f,useMargins:!t),query:(language:kuery,query:'%22%5BAccount%20Override%5D%22'),timeRestore:!f,title:'App%20-%20FECfile%20-%20account%20override',viewMode:view)).
1. If any account overrides are found, ensure that the account lockout policy on the [fecfile-accounts-security readme](https://github.com/fecgov/fecfile-accounts-security?tab=readme-ov-file#fecfile-accounts) has been followed.  (NOTE: The [update covering account lockouts](https://github.com/fecgov/fecfile-accounts-security/pull/105/files#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R170) is coming soon.)
    * Confirm that an approved, closed GitHub issue ticket exists in [fecfile-accounts-security](https://github.com/fecgov/fecfile-accounts-security/issues) for the given user email and committee ID.
    * If no such closed ticket exists, determine whether there is a GitHub issue ticket in progress or a request raised in the #fecfile-general channel on Slack.  If so, check with the POC of record (system owner, tech lead, product owner, or RAD account manager) to determine whether the override was sanctioned.
1. If an unsanctioned account lockout override was performed, post an alert to the #fecfile-urgent-issues channel on Slack. You may be directed to communicate the incident as directed in the [FECfile+ Security and incident response guide](https://docs.google.com/document/d/1LtIriPOJRvGlqVGYPfgSWvIBVilxepgykOosl00IhNw/edit?tab=t.0#heading=h.l443fckvby27).
1. Update weekly assignment log with incidents discovered or "None".

# cloud.gov security review
1. Review cloud.gov logs for any security events.