<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [DNS](#dns)
- [Mail](#mail)
- [Chat](#chat)
        - [How to use chat](#how-to-use-chat)
    - [Mediawiki](#mediawiki)
- [Drupal-Specific devops tasks](#drupal-specific-devops-tasks)
        - [Drupal security updates](#drupal-security-updates)
- [Monitoring and Analytic Systems](#monitoring-and-analytic-systems)
    - [Uptime Robot](#uptime-robot)
    - [New Relic](#new-relic)
    - [Google Analytics](#google-analytics)
- [Hosting](#hosting)
        - [Basic Account Management](#basic-account-management)
        - [Learn platform.sh in 60 minutes:](#learn-platformsh-in-60-minutes)
            - [Platform.sh terminology:](#platformsh-terminology)
            - [Activating branches](#activating-branches)
            - [Platform.sh routing:](#platformsh-routing)
                - [Redeploying for https cert generation](#redeploying-for-https-cert-generation)
            - [How platform.sh turns branches into clusters:](#how-platformsh-turns-branches-into-clusters)
            - [The layout of the platform.sh config files:](#the-layout-of-the-platformsh-config-files)
            - [Gitlab integration](#gitlab-integration)
    - [See Also](#see-also)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# DNS

DNS for spacebase.co is handled through cloudflare.

Cloudflare Apex routes and CNAME flattening: https://blog.cloudflare.com/zone-apex-naked-domain-root-domain-cname-supp/

Setting up beta.spacebase.co for test site, so a CNAME is fine for that.

We will switch over spacebase.co, and set up a route for that apex domain sometime before the 1st.

We have a "pro" cloudflare site, and we are experimenting with the "access control" feature (a new cloudflare-specific thing that may or may not work for restricting access to some things).  We don't have an enterprise account so we have to share rich's password.

# Mail

Mail to spacebase.co delivers to google apps.

Mailgun is a valid mail sender for beta.spacebase.co and mail.spacebase.co.  Beta.spacebase.co is set up with a cname pointing to the prod instance.

FYI, we also have a few other related domains that google apps receives mail for and that mailgun will be a valid sender for eventually (spacelaunch.co, and a couple others).

Ask Rich if you need creds to configure mailgun.  He'll add you to lastpass.

We have a page describing our [System Emails](https://github.com/spacebase/spacebasenz/wikis/design-specs/email-notification-strategy) and on [MailGun](https://github.com/spacebase/spacebasenz/wikis/mailgun)

We have a [google group for email testers](https://groups.google.com/a/spacebase.co/forum/#!managemembers/mailtesters/members/active) and a [google group for site-admins that audit/publish production content](https://groups.google.com/a/spacebase.co/forum/#!forum/all-editor-mail).

# Chat

Our slack instance is here: https://democratizespace.slack.com

Every 30 days an admin needs to generate a new invite link.  Rich is currently tasked with that.

https://democratizespace.slack.com/admin/shared_invites

That invite link goes on SpaceBase.co on the Help page and in our SpaceBase and NZ Space Challenge group communication sections.

We currently use slack, which has a free limit of 10k messages before slack starts deleting data and charging a crazy price per user to keep the delete wheel from crunching older messages. 

### How to use chat

Probably best to check in on the dev chat once in a while to see if you have any messages, and to stick to the one chat system when you can.

Chat is essential for quick back and forth communications about undeveloped and unstructured discussions, to obtain some structure and understanding, AND to handle real-time issues, which a lot of management issues entail.

As a rule of thumb - never use chat as a data store - it's just a crummy way to manage/sort/index/isolate/store things.  Document things in documentation systems like this one or our google docs instance for long term knowledge capture.  Use chat for chatting.

## Mediawiki

Spacebase has a mediawiki instance for hosting some of our content.  See the page about:

 [[wiki.spacebase.co]]

# Drupal-Specific devops tasks

### Drupal security updates

Oh, sh*t, we don't have any docs on this.  Ooops.

# Monitoring and Analytic Systems

## Uptime Robot

We do keyword monitoring and basic uptime monitoring with http://www.uptimerobot.com/

Ask rich for a login or to be added.

## New Relic

Ask Rich to be added to the NR instance.

To get it going, we followed this guide: https://docs.platform.sh/administration/integrations/new-relic.html

New Relic offers a PHP extension to the runtime.  Learn about configuring those here: https://docs.platform.sh/languages/php/extensions.html

The new relic dashboard will show drupal module specific stats [here](https://rpm.newrelic.com/accounts/1863489/applications/331558102/drupal/modules)

## Google Analytics

TBD - ask Rich for a login

# Hosting

We use platform.sh.

### Basic Account Management

Platform hosts Projects which have the following billable features, each independently controllable by the project owner:

![Screen_Shot_2018-10-30_at_9.48.25_PM](uploads/7f3a19d0caefac81f3e320387b271301/Screen_Shot_2018-10-30_at_9.48.25_PM.png)

Users are managed in a totally non-intuitive way.  There is just now way to describe this more consisely than the [platform instructions on user management](https://docs.platform.sh/administration/users.html).  You have to perform a specific git action to rebuild the project after each user is added or removed - see link in previous sentence.  In any case, here's a screenshot of user management - note that theoretically super users can add users, but it's not clear you don't have to get rich involved:

![Screen_Shot_2018-10-30_at_9.57.32_PM](uploads/a1ccaa67877c19bd2f76b83b5b6ae13a/Screen_Shot_2018-10-30_at_9.57.32_PM.png)

Since master is a protected branch, I think the best way to trigger user ACL rebuild in platform.sh is to:

```
git co dev
git pull
git commit --allow-empty -m'rebuild' && git push
```

### Learn platform.sh in 60 minutes:

If you this summary, and read two documentation pages, and watch the two videos mentioned below, you will at least have a decent idea of how platform.sh works.  We still might not know how everything works, but we know enough to get things done.

#### Platform.sh terminology:

https://docs.platform.sh/overview/structure.html

We should use consistent terminology when talking about platform.sh:

* Our "project" will contain many branches/clusters but one git repo.
* Each branch we have checked in, when activated, creates a "cluster" - a live environment available on the web.
* Each cluster fires up a "router" an "application" and "services" like dbs and solr.
* The branch "master" is always assumed to be the production site.

#### Activating branches

A branch doesn't create a cluster until it is "activated".  You can activate the branch in the platform.sh UI, by showing inactive branches, selecting the one you want to activate, and going into it's config.  

Once you activate the branch, you can, theoretically, route to it.

#### Platform.sh routing:

It is not clear how all of this actually, mechanically works, but the syntax of mapping http request URLS to branch/clusters is described on the following documentation page and contained in your routes.yaml file:

Routing: https://docs.platform.sh/configuration/routes.html

That page is simple enough.  

Basically, your ***project*** has a "default domain".  The default domain ( i.e. spacebase.co) replaces the word {default} in routes.yaml.

Currently, in our platform.app.yaml, we have one app, named app.  That is our "upstream" application.

All of our routes direct to that upstream app, because we tell the router do do that like so:
```
"https://{default}/":
    type: upstream
    upstream: "app:http"
```

All sites should be accessed using the HTTPS protocol, and without a "www" prefix (or "beta" prefix either), so the platform routing yaml file contains redirect rules to direct any sessions using HTTP or a prefix to the equivalent HTTPS connection, as follows:
```
"http://{default}/":
  type: redirect
  to: "https://{default}/"
```
##### Redeploying for https cert generation

If you don't have a push within 30 days, your automatically generated letsencrypt cert will expire (platform makes 30 day certs, I guess), and you will have to perform a platform redeploy to get that regenerated.

https://docs.platform.sh/configuration/routes/https.html

Notes on routing:
1. The expression {default} is replaced by the actual assigned domain name for each site (eg "dev-54ta5gq-ensz4qdpjmziw.us.platform.sh" for the dev site, or "www.dev-54ta5gq-ensz4qdpjmziw.us.platform.sh" if you accessed it with the www prefix).  This allows a single routing rule to apply to all envionments generated by Platform.sh.
2. There is no way to map domains to  more than one branch/cluster for a project/repo.  I can't say: spacebase.co always maps to branch "master", and beta.spacebase.co always maps to branch "dev" - I think the answer to this is "You don't do that" - you just map all domains to your master branch.  You use the branch URLs to view those branch/clusters, but that means that "beta.spacebase.co" is useless as a url - it will never map to anything but master.  You don't use beta.spacebase.co.  You use the generated URLs.  And I suppose that's o.k.  I actually just sent an email on this to see if that's the case.

ON 2, ABOVE, from platform.sh support:
```
We do not support applying custom domain to any non-master environment currently. What you could do is using a reverse proxy that serves at beta.spacebase.co while it changes the Host header to dev-54ta5gq-ensz4qdpjmziw.us.platform.sh and forwards the request to dev-54ta5gq-ensz4qdpjmziw.us.platform.sh.

Custom domain on non-master environment is on the roadmap but we're not able to offer any ETA now.
```
Further note on 2 above:
It would be possible to have custom code that generated different results depending on whether the site was being accessed via "spacebase.co" or "beta.spacebase.co", if there was a valid use case for this behaviour.

So the way to do things is to map your external URL to master, and just use the generated URLs for staging sites.  That's how they roll, that's how we roll.

#### How platform.sh turns branches into clusters:

This is the meat and potatoes of platform.sh - it shows you how:

1. each feature branch creates a cluster available at a new, unique URL, 
2. how you can pull the code and data from the master branch down to that cluster with the sync button
3. how you can merge your feature branch into master

https://youtu.be/LJE3cd3X2N8

That video only works if you don't use gitlab.  We merge via gitlab from features to dev, and from dev to master.  We can use the sync button, but its operation isn't 100% clear to me - it pulls down config and db stuff from one environment to another.

#### The layout of the platform.sh config files:

https://youtu.be/rnyA8mXr2c0

#### Gitlab integration

I skimmed this.  Gitlab is pretty much a pass-through environment to platform.sh.  Whatever you branch and merge on gitlab branches and merges on platform.sh.

The key integration is in getting the gitlab pipeline to trigger when a merge or push is made.  Matt set up that webhook.  Platform.sh creates an environment for each new branch created on a merge request, and rebuilds each branches environment on every push to that branch.

There are still a bunch of things you need the platform.sh CLI to do, though.  Those are probably on the [Development page](development).

## See Also

[SiteOps](https://github.com/spacebase/spacebasenz/wikis/SiteOps)
[[All SpaceBase LLC's External Content Sites]]




