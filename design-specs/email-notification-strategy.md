<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status](#status)
- [Summary](#summary)
- [Triggers & Destinations for automated system emails](#triggers-&-destinations-for-automated-system-emails)
    - [When there are pending applicants to organizations:](#when-there-are-pending-applicants-to-organizations)
    - [When new content is submitted (not published):](#when-new-content-is-submitted-not-published)
    - [When a users org membership is accepted or rejected:](#when-a-users-org-membership-is-accepted-or-rejected)
        - [Definitions/Destinations:](#definitionsdestinations)
    - [Things that are not fully implemented](#things-that-are-not-fully-implemented)
        - [We do not use yaml files to determine who to send mail to](#we-do-not-use-yaml-files-to-determine-who-to-send-mail-to)
- [Email addresses that non-automated email will probably be sent to from site members.](#email-addresses-that-non-automated-email-will-probably-be-sent-to-from-site-members)
    - [Mail to the Managers](#mail-to-the-managers)
- [Content Editor mail groups](#content-editor-mail-groups)
- [See also:](#see-also)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Status

As of 9/27/18 - Correct as far as we know, but we need to clean up the mailgun config, and test the most recent fixes.

## Summary

This page covers the following:

* What triggers code that generates an automated email from the system.
* What email addresses do those code paths send system mail to.
* What email addresses are out there that users of the site will see and manually send mail to, or send to via forms, and who is recieving them on the spacebase team?

That's the minimum we need to debug this when things go wrong.

## Triggers & Destinations for automated system emails

This section contains the name and/or description of each and every feature or code_path that sends system emails.  We are not, of course, looking for line-by-line explanations, but we do need to know what triggers system emails, because there needs to be a place to look for this information when things go south, as they do when Murphy says they do.

**Note:** Look for hook_node_insert in content modules like "spacebase_news_node_insert".  Each content type implements hook_node_insert.

### When there are pending applicants to organizations: 

* 1: email_group_administrators_cron, fires after midnight, summarizing the pending applicants to one organization, and goes to: the email address of the Org Owner.  If the org owner has more than one organization, he or she receives only one email with the list of orgs and pending applicants in each.

### When new content is submitted (not published):

**Note:** Both a daily summary and immediate option for new content notification are available to all users for content notifications - this is a config feature of user profiles, including of the site-wide admins user profile.  The site wide admin is user id 1.

* 2: New content for site-admins: spacebase_core_cron, run just after midnight, summarizing the previous days **unpublished** content submissions of site-wide content types (blogs, videos, news, calendar events, etc.).  Note: site-wide content types are those content objects that are available site-wide and managed by site-admins.  This system email goes to all-editor-mail@spacebase.co, which is configurable via drupal site-admin config.  

* 3: New content for org-owners: spacebase_core_cron, run just after midnight, summarizes any actionable unpublished content for org owners.  As of this writing this is not used because there is not content submitted to orgs that org owners want to be notified about.  When we expand orgs to have content that is useful, we'll use this code.

### When a users org membership is accepted or rejected:

* 4: NOT IMPLEMENTED: Users apply to join organizations.  When when an admin accepts or rejects your organization membership, spacebase_orgs_mail sends email to the applicant with an acceptance or rejection. (SC: There is code, but I don't think it is currently/ever run?)  We should try to test this, and if it doesn't work, we will have to re-spec and put the feature in queue.

#### Definitions/Destinations: 

"Site-wide content" means content that is not part of a group. It currently goes to all-editor-mail@spacebase.co, which is a [google group](https://groups.google.com/a/spacebase.co/forum/#!forum/all-editor-mail)..

We have a [google group for email testers](https://groups.google.com/a/spacebase.co/forum/#!managemembers/mailtesters/members/active) that is authorized to receive mail from the mailgun sandbox.

Organizations are also capable of containing content, and there is code in there to send to Org Admins if new content is created, but we don't use it.

### Things that are not fully implemented

#### We do not use yaml files to determine who to send mail to

The initial intention was that Site Admins (as read from a yaml file of user ids) would get those site-wide content emails.  We updated the spec to send site-wide content notifications to: all-editor-mail@spacebase.co. The code for the original spec is commented out in spacebase_core.module.

## Email addresses that non-automated email will probably be sent to from site members.

### Mail to the Managers

* @feedback - we use this for everything help or site-adminy - it's at the bottom of every web page on the site.
* @trademark - this is just mentioned in the terms and conditions
* @privacy - mentioned in privacy policy.

## Content Editor mail groups

We only have a few members sending email and a few staff, so everything should go to all staff.  We are setting up a hierarchy of groups for future use, though.

**All emails are listed without @spacebase.co in the diagram below** and team@spacebase.co is all staff at the time of this writing.

![Editor_Mail_Groups_-_Page_1](/uploads/ef38a9a926b4648d7c5de4e9b329886d/Editor_Mail_Groups_-_Page_1.png)

## See also:

[Examining Email Logs](https://github.com/spacebase/spacebasenz/wikis/Examine-Email-Logs)

[[SiteOps]]

[Editing System Emails](https://github.com/spacebase/spacebasenz/wikis/Editing-System-Emails)

[Notes from Stephen and Kurt on behat testing email](https://docs.google.com/document/d/1jt-GCTH6bgZN311qyUjHK-soJfcfNLMBoh6rqx8YEpA/edit#heading=h.22co9wdi70cy)





