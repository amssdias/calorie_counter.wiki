# SendGrid email settings

```
# EMAIL SETTINGS
EMAIL_ENABLED = True
EMAIL_HOST_USER = apikey
EMAIL_HOST_PASSWORD = sendgridapikey
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_BACKEND = os.environ.get("EMAIL_BACKEND", None)
DEFAULT_FROM_EMAIL = os.environ.get("DEFAULT_FROM_EMAIL", None)
```

For more info:

https://www.twilio.com/blog/using-twilio-sendgrid-send-emails-python-django

https://docs.sendgrid.com/for-developers/sending-email/django