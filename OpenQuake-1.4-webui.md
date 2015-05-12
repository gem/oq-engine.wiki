~~ DRAFT ~~

# Start the webui
content
# Start the calculation
content
# Use the webui
## Download the outputs
content
## Watch the log
content
## Remove a calculation
content
# Advanced use
## Authentication support
`local_settings.py`
```python
LOCKDOWN = True
```
### Sessions and users DB bootstrap
```bash
DJANGO_SETTINGS_MODULE="openquake.server.settings" python manage.py syncdb --database=auth_db
```
### PAM
Process owner must be member of the `shadow` group
`local_settings.py`

```python
AUTHENTICATION_BACKENDS = (
    'django.contrib.auth.backends.ModelBackend',
    'dpam.backends.PAMBackend',
)
```