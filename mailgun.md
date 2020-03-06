<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
- [Current Setup](#current-setup)
    - [beta.spacebase.co](#betaspacebaseco)
    - [mail.spacebase.co](#mailspacebaseco)
    - [sandbox](#sandbox)
- [Administering Mailgun](#administering-mailgun)
    - [Authorized recipients](#authorized-recipients)
    - [Viewing Mail Logs](#viewing-mail-logs)
- [See also](#see-also)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Summary

We're using mailgun to send system email.  All spacebase received mail is delivered to google apps.

## Current Setup

### beta.spacebase.co

We are currently using this for prod outbound system mail. 

### mail.spacebase.co

This is the domain that we intended to use for prod in the long run.  Currently unused.

### sandbox

As of this writing: sandbox35e5e50d73a0477cbe0bf547f77ccb50.mailgun.org

Authorized recipients is turned on for the sandbox.  A [google group](https://groups.google.com/a/spacebase.co/forum/#!managemembers/mailtesters/members/active) is on the authorized list: mailtesters@spacebase.co.  Lots of the devs are managers of that google group.

## Administering Mailgun

### Authorized recipients

Mailgun authorized recipients has an unconventional UI and is generally not flexible enough for what we want to do.  Here are the docs:
 
https://help.mailgun.com/hc/en-us/articles/217531258-Authorized-Recipients

There is a whitelist of up to 5 valid recipients for outbound mail from the sandbox. That list is hidden in the account prefs menu in mailgun:

![Screen_Shot_2018-08-29_at_12.09.58_PM](/uploads/3509dbac7e93f5dfd34368d984494738/Screen_Shot_2018-08-29_at_12.09.58_PM.png)

You can see if Authorized recipients is turned on for the sandbox in the domain settings like so:

![Screen_Shot_2018-08-29_at_12.13.31_PM](/uploads/164b2926541adedfd82861d474e2ac9e/Screen_Shot_2018-08-29_at_12.13.31_PM.png)

### Viewing Mail Logs

[Examine from the CLI](https://github.com/spacebase/spacebasenz/wikis/Examine-Email-Logs)

[View on Mailgun](https://app.mailgun.com/app/logs/beta.spacebase.co)  - You can choose the domain on the left hand side.

## See also

[All system emails and triggers](https://github.com/spacebase/spacebasenz/wikis/design-specs/email-notification-strategy)
