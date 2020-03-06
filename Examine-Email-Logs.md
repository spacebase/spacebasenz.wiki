For the most recent errors, 

```
curl -s --user 'api:YOUR_API_KEY' -G \
    https://api.mailgun.net/v3/YOUR_DOMAIN_NAME/events \
    --data-urlencode event='rejected OR failed'
```
Keys found here: http://space-base.lndo.site/admin/config/services/mailgun/settings
Docs: https://documentation.mailgun.com/en/latest/api-events.html#examples

The sandboxes have a different DOMAIN_NAME than master, and can only send emails to authorized recipients.

See also: 

[[MailGun]]

[[SiteOps]]