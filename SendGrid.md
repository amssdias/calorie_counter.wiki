# SendGrid documentation

```
SENDGRID_API_KEY = os.environ.get("SENDGRID_API_KEY", "abcd")
EMAIL_HOST = smtp.sendgrid.net
EMAIL_HOST_USER = apikey
EMAIL_HOST_PASSWORD = os.environ.get("SENDGRID_API_KEY")
```

For more info:

https://www.twilio.com/blog/using-twilio-sendgrid-send-emails-python-django

https://docs.sendgrid.com/for-developers/sending-email/django