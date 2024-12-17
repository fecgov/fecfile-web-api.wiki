**Remediate errors**
Reference https://github.com/3YOURMIND/django-migration-linter/blob/main/docs/incompatibilities.md for information on remediating errors.

**Running locally**
Inside docker:
API container, exec tab:
```python manage.py makemigrations```

**Deprecate field**
See https://github.com/3YOURMIND/django-deprecate-fields/?tab=readme-ov-file#usage
1. Mark field as deprecated (see above)
2. Generate migration
3. Enter follow-up issue for future sprint to remove the field. Example: https://github.com/fecgov/fecfile-web-api/pull/1224/commits/f151ecf4cd1125460a6b3709e694d6d3603464a4