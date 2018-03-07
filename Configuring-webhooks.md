To ensure that you get up to date statistics in Preside, you should setup webooks in Mailjet to report back. To do so, navigate to [https://app.mailjet.com/account/triggers](https://app.mailjet.com/account/triggers) and enter the following URL for all of the events **except for the 'open' event** (Preside has built in open tracking):

```
https://{your.domain.com}/mailjet/hooks/
```

That's it :). You can verify that this is working by checking Email Centre logs in Preside. You should see that you get delivery notifications _before_ open notifications, etc. You can also test by sending to non-existent email addresses and seeing failure notifications come through in the logs in Preside.