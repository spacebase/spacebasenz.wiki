<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Steps to edit an email:](#steps-to-edit-an-email)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


This is how you change any system email that goes out to end users.  

Editing is like your word processors mail-merge function or any automated mailing system.

System mail is stored in templates, which may include "tokens", like the current users name, etc.  Adding a "token" like user:name to a template tells the system to insert the current users name in that location in the email.

  
*****IMPORTANT NOTE******* You MUST message the Product Manager after you have changed an email template on production for two reasons: 

1) He can help you test the outbound email.

2) Email template config needs to be copied over to the staging site, so that we are sure we never overwrite email templates when pushing from staging to production.  The product manager can do that.

#### Steps to edit an email:

1. Log in as an admin
1. Click on "Configuration" in the top menu
1. Click on "System | Mail Templates" ([shortcut](https://spacebase.co/admin/config/system/mail-edit))
1. Click on the Mail Template you would like to edit.
1. Edit and save the template.  
1. Test by creating a user if needed and performing the action required to send mail to the user.

Tips: Check out the Available Tokens you can insert by clicking on the "Available Tokens" link - the sections are expandable - like so:

Editing an email template
![Screen_Shot_2018-06-05_at_12.09.21_PM](/uploads/69400c948528a1a9f8138c350e4f206e/Screen_Shot_2018-06-05_at_12.09.21_PM.png)
Clicking on the "browse available tokens" link and viewing available tokens list, unexpanded
![Screen_Shot_2018-06-05_at_12.09.42_PM](/uploads/7a1ae93c3bf325e04e8af31898ec9c06/Screen_Shot_2018-06-05_at_12.09.42_PM.png)
Detail of unexpanded available tokens 
![Screen_Shot_2018-06-05_at_12.10.13_PM](/uploads/7581813bfc00a34b3a77084089079f55/Screen_Shot_2018-06-05_at_12.10.13_PM.png)
Detail of one expanded section of the available tokens, showing all of the tokens of that type:
![Screen_Shot_2018-06-05_at_12.10.33_PM](/uploads/67737f279581782b618d3d506f022703/Screen_Shot_2018-06-05_at_12.10.33_PM.png)