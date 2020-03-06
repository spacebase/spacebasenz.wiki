<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status](#status)
- [See Also](#see-also)
- [Communication](#communication)
- [Dev and QA Process](#dev-and-qa-process)
- [Prerequisites](#prerequisites)
- [Local Install](#local-install)
- [Rebuilding Lando](#rebuilding-lando)
- [Restarting Lando](#restarting-lando)
- [Stopping Lando](#stopping-lando)
- [Developing](#developing)
    - [Getting Started](#getting-started)
        - [File Permissions](#file-permissions)
    - [Update our local Git Repository](#update-our-local-git-repository)
    - [Starting a new feature branch](#starting-a-new-feature-branch)
    - [Database Sync](#database-sync)
    - [Files Sync](#files-sync)
    - [Site Development](#site-development)
        - [Contrib & Custom Code](#contrib-&-custom-code)
        - [Editing css via scss](#editing-css-via-scss)
        - [Content Export / Sync](#content-export-sync)
        - [Config Export](#config-export)
        - [HOOK_update_N](#hook_update_n)
    - [Completing & Pushing Changes](#completing-&-pushing-changes)
    - [Working with a Colleague](#working-with-a-colleague)
    - [QA Your Work](#qa-your-work)
    - [Getting Admin](#getting-admin)
- [Writing Tests](#writing-tests)
    - [Behat Testing](#behat-testing)
        - [Quick Resources](#quick-resources)
- [Merging and Pushing to Dev and Prod(master)](#merging-and-pushing-to-dev-and-prodmaster)
- [Updating Drupal core and contrib modules](#updating-drupal-core-and-contrib-modules)
- [Viewing Email logs](#viewing-email-logs)
- [HELP!!!](#help)
- [Glossary](#glossary)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Status

Needs to be broken up but there is some useful stuff here.

Tom is working on a forking off the Local Setup section here: 

https://github.com/spacebase/spacebasenz/wikis/Local-environment-setup

Here's [a great blog post](https://thinktandem.io/blog/2017/10/23/killer-d8-workflow-using-lando-and-platform-sh/) that will give you some background on the tools we use.

## See Also

[[Development-Addendum]] 

[[SiteOps]]

[[ProductManagementProcess]]

[Lando slack channel](https://docs.devwithlando.io/) (they will sass you if you don't read the docs first) 

## Communication

1. Keep your contact info and availability up to date on the [People Page](https://github.com/spacebase/spacebasenz/wikis/People).
1. [Set your status on slack](https://get.slack.help/hc/en-us/articles/201864558-Set-your-Slack-status-and-availability) when you come or go.
1. Respond yes or no to meeting requests as soon as you can.
1. If you can't make standups, post your blockers and what you are working on in the slack channel ["#dev_standups"](https://democratizespace.slack.com/messages/GB1AGHV7Z/)
1. Read the this Page, [the Roadmap](https://github.com/spacebase/spacebasenz/wikis/Roadmap), your issues and milestones.  The Product Manager may send you an occasional email as well.


## Dev and QA Process

1. **Updating Content**: When working on content, work on production.  We sync content down from prod to other places.
2. **Writing Code**: When working on a bug/feature, develop on a feature branch and sync to the ***_dev_*** branch.  We sync to master (prod) only from dev, after a review of our work by others.
3. **Writing Tests and Docs**: When Tests and docs are needed for an issue you are working on, you have three choices, you can (A) add them as part of the fix and close when done, (B) Add the Needs-Docs and/or BeHat labels, or (C) open a new issue to create the needed tests/docs.  As always, add/reassign people as needed to get things done.
4. **Requesting QA**: Label work that you need QA'd with one of the QA labels (QA-dev, QA-prod, QA-feature-branch) and it will get QA'd on that branch.  If a feature involves config, mention that and anything else you think is important to the person QA-ing your stuff. 
5. **Performing QA**: When you QA an existing issue: Always explain your QA result in a comment on the issue.  If you find an issue is resolved, mark it as QA-Approved-blah.  If it's not resolved, or if it's a new bug that you just created an issue for, then the bug needs to be prioritized.  If it's obviously critical to the features we are trying to push to dev, make sure it's in the milestone that we are pushing to dev.  If you have any doubt in your mind about prioritization, add the project manager to the issue.  See [the section on QA below](https://github.com/spacebase/spacebasenz/wikis/Development#qa-your-work) for more on QA process and methods.   
6. **Notifying folks**: DM people on slack is the preferred quick notification method.  Notify people any time you are relieving yourself of responsibility (reassigning a ticket, blocked on a ticket, etc.).***
7. **Merge Requests for QA**: When you want someone to QA your stuff, creating a merge request is helpful because platform.sh will create an env for each merge request, and QA will go more quickly and be more accessible to more people.  You must have QA labels on the issues involved or the merge request to get QAs attention.  Notifying the people you want to QA by slack DM is helpful.
8. **Merge Requests for Collaboration on the Merge**: If you can't merge, or need to collaborate on a merge, then notify the folks you need to collaborate with via slack DM and assign them to the merge request.
9. **Merge requests for your own environment**: It's fine to create a merge request for your own use in order to spin up a platform.sh environment - just assign yourself and no one will try to help out with that.
10. **Pushing to dev**: The Project Manager will coordinate a set of features and bug-fixes that we are targeting for the next push to prod each week.  Rich will probably try to QA everything on dev sometime in the middle or second half of the week, and push to prod on Mondays, but that just depends on the circumstances.  We are trying to minimize the amount of merging and QA required on dev by making small milestones and pushing each week - that's not easy to do - everyone should think about this and chip in with advice to help that happen.
11. **Pushing to prod**: If everything on dev is approved, push to prod.  No approval is required to make that push.  We have a howto on prod pushes below.  Everyone should know how to push to prod.  This is something that each new person should do during their first week on the job.  
12. **Filing Issues**: Review and USE our [labels for issues](https://github.com/spacebase/spacebasenz/labels)!  The labels alone will tell you a ton about how we develop - using them is critical to getting the correct next step in place.  When filing bugs, file the bug report you would like to be assigned - URL/Expected Behavior/Observed Behavior at a minimum.

*** If slack DM doesn't work, you should pick up the phone or email to notify people same-day ( or use a google hangout or whatever ).  Our contact info is on [the People page in this wiki](https://github.com/spacebase/spacebasenz/wikis/People).  We expect that the messages on #dev will not always be seen.  #dev is a great place to chat, and should be used for that purpose rather than using anything else to chat, but it's noisy and people will miss some messages there.  Gitlab Todos are really @mentions and although people will use them, we don't currently require that, so please notify people via DM on slack or reach them via another method.  Don't assume people will see all of the #dev messages.

## Prerequisites

These tools and steps are required to get your local system ready to develop on the site. You should only have to run through these steps once.

1. [**Install Docker**](https://docs.docker.com/manuals/). If docker is already installed then you can try to use that version or uninstall and then install the latest version.
3. [**Install Lando**](https://github.com/lando/lando/releases). 
3. **Install Platform CLI** with `curl -sS https://platform.sh/cli/installer | php`. After install on OSX run `source ~/.bash_profile`
4. **Authenticate with Platform.sh** by either running `platform ssh-key:add` or [log into platform.sh and upload your ssh pubkey](https://docs.platform.sh/development/ssh.html#add-the-ssh-key-to-your-platform-account).

## Local Install

These are the steps to get your site installed locally for the first time.

1. **Download Code** with `git clone git@gitlab.com:spacebase/spacebase.git && cd spacebase`
2. **Log into platform via lando** with `lando platform auth:password-login` and logging in with your platform.sh password should work.
3. **Set the platform project** with `platform project:set-remote ensz4qdpjmziw`. This tells the platform cli tool which project to associate with.
4. **Start your local services** with`lando start`. This looks to your [.lando.yml](https://github.com/spacebase/spacebasenz/blob/dev/.lando.yml) file to build and start the docker containers that make up the project.
5. **Build project dependencies** with `lando platform build`. With all the containers created, this command from platform will use the build flavor in the [.platform.app.yml](https://github.com/spacebase/spacebasenz/blob/dev/.platform.app.yaml#L37) file to install and update the dependencies. In our case its set to composer so this will run a composer install.

At this point you should get a status message showing you all your services have been built with the URLs they exist at. If you want more information on your local envoirment you can run the [`lando info`](https://docs.devwithlando.io/cli/info.html) command which gives details on each service.

You can now access the site at `https://space-base.lndo.site/`. Since you are installing this for the first time, your site will not have a database yet so you should be brought to a install screen. Go ahead and install vanilla drupal using the host, user, password and database name you find when you run `lando info`

## Rebuilding Lando
Occasionally you will need to rebuild your local environment. This primarily happens when someone makes a change to the .lando.yml file to add or alter services. Running [`lando rebuild`](https://docs.devwithlando.io/cli/rebuild.html) will rebuild all your local containers. This **should be used with caution** as it will most likely lead to data loss.

## Restarting Lando
Occasionally you might want to restart your local instance if you start to have some problems at that level. It's like a cache clear for the entire application stack. run [`lando restart`](https://docs.devwithlando.io/cli/restart.html) to simply restart the services.

## Stopping Lando
If you want to conserve resources when you are done working for the day, you can spin down your environment by running [`lando stop`](https://docs.devwithlando.io/cli/stop.html).

## Developing
At this point you should be ready to start developing on the site. After a local install you will have a vanilla Drupal 8 install on the master git branch. All of our development will happen in feature branches no matter how big or small the change. We will always create a branch from the `dev` branch.

### Getting Started
How and what you are working on can change how you get started on a new task. Please read through all the steps below before you start so you can get an idea in your head which steps you will have to take and which ones are optional.

#### File Permissions
Regardless if you are starting fresh or have been working on the site for months, file permissions can muck up your git pull. Drupal and Lando will automatically protect certain files such as the settings.php. Before you run a `git pull` ensure your files have the correct permissions. Since we are working locally we don't have to worry too much about the specific file permissions. From the root of the project simply run `chmod -R 0775 web/` to give broad permissions. This is obviously only for local work. Don't run these on shared or public machines.

**Never use sudo to git pull**. That can cause a lot of headache later with file ownership and permissions of the git repository.

### Update our local Git Repository
Everytime we start working as well as every time dev and master are updated, we want to update our local repository with the changes with the following steps:

1. `git fetch` grabs all the remote changes but doesn't make any local changes.
2. `git checkout master && git pull origin master` updates your local master branch with production. You technically should never need this but just in case you need to create a hotfix branch we will keep this up to date.
3. `git checkout dev && git pull origin dev` updates the local dev branch. This is where we will do all of our local branching.

### Starting a new feature branch
With the latest changes from gitlab, we can get started on our local feature branch with the following steps. **Make sure you run these commands from the project root**

1. `git checkout dev && git pull origin dev` was the last command we ran to update our local repository. 
2. `git checkout -b my-feature-branch` will create a new branch called `my-feature-branch` from the `dev` branch. Make sure you name this something short but easily identifiable.
3. `lando composer install` will grab any new additions to your local code-base that have been defined in the composer.lock file from the dev branch.
4. If your receive warnings about the composer.lock file being out of date, then run the command `lando composer update --lock` to update the composer.lock file. Stage and commit this updated lock file to your feature branch.
5. Rarely needed, `lando drush updatedb` to update the database (after database sync).  

### Database Sync
If you are starting fresh for the first time you are going to want a fresh database dump. If you have already been working on dev feature branches then its possible you already have one. Sometimes you won't need to grab a fresh DB from dev if your next tasks doesn't require any other features that were recently merged into dev or any content that was created on production/dev. If you want to always start with exactly what is on dev, then you will grab the DB from platform with the following steps:

1. `platform db:dump -f database.sql.gz --environment dev --gzip -y` will download the database on the `dev` platform environment.
2. `lando db-import database.sql.gz` will **completely delete the existing database** and import the new one.

Again in some cases to save time if you are doing a bunch of small feature branches right after each other, you could skip step 1 and simply re-import the same download if nothing has changed on dev in that time.

### Files Sync
At this point you should have a fully functional local site and database. The only thing that will be missing are the user generated files uploaded to the production website. This is primarily imagery. Typically you won't need these files and can do all your work without them. If you do need them for themeing or some other task than you can rsync those files with the following steps:

`rsync -az $(platform ssh --pipe):web/sites/default/files/ ./web/sites/default/files/`
This command will ask which branch you would like to use: master is normally the best choice.

### Site Development
With your local setup you are now ready to make your changes. To log into your site you can run `lando drush uli --no-browser` to get the password reset link. You don't actually have to change the password, just use the link to log in as user 1. For the most part your changes to the code base will happen in one of three places: Contrib & Custom Code, and Config exports, hook_update_n

IF you want to [put your site into [dev mode](https://www.drupaleasy.com/quicktips/enabling-development-mode-local-drupal-8-site) you can do it with the command `lando drupal site:mode dev`. Just make sure you don't commit the config changes this makes.

#### Contrib & Custom Code
To download contrib modules or themes we use composer. From the project root run `lando composer require drupal/module-name`. This will automatically put the libraries in the right place which is defined in the [composer.json installer path section](https://github.com/spacebase/spacebasenz/blob/dev/composer.json#L92). This means that modules will go in `web/modules/contrib/` and themes will go in `web/themes/contrib`. All of these "vendor" directories are being ignored by git and should never be commited.

All of our module custom code lives in [`web/modules/custom`](https://github.com/spacebase/spacebasenz/tree/dev/web/modules/custom). Ideally when you are working on custom code you want to keep all related functionality together. For example if I was to start working on an event registration feature that required some custom code, I would created a `spacebase_events` module. If I need to make some small redirect for the site as a whole, then I might just add that to the `spacebase_core` module.

There are many resources out there for the best practices of Drupal 8 module development including [Drupal Documentation](https://www.drupal.org/docs/8/creating-custom-modules). If you are unsure how to accomplish something, ask another developer in slack.

#### Editing css via scss

Don't edit css files direction, use https://sass-lang.com, install with `sudo gem install sass --no-user-install` 

Direct edits to css files will be overwritten. Edit .scss files in the `web/themes/custom/spacebase/scss` directory and component subdirectory. Update your css with:

`cd web/themes/custom/spacebase`
`sass scss/style.scss css/style.css`

(You can add the --watch flag instead of doing this by hand.)

We commit the original scss changes, and the css changes, and (?) style.css.map.

#### Content Export / Sync
@TODO How to push content changes for pages and blocks

#### Config Export
In Drupal 8 just about all of the configuration for the site is stored in the database. This configuration can be imported and exported. We don't typically have to deal with importing the configuration locally because we pull down that configuration from the production and development database. We will however export our configuration. Every time we make changes to the site views, content types, fields, settings, etc we will need to export those overrides using the `lando drush config-export` command (or use command alias 'cex').

#### HOOK_update_N
99% of the time most of your changes will simply be module updates or config exports. Every once in a while you will need to add an additional update script. These are functions that get run when update.php is run. For example a module might define a table schema and then need to modify it later. That schema update will exist for new installs, but existing install will need the modification. This happens with [HOOK_update_N](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Extension%21module.api.php/function/hook_update_N/8.2.x). There is a lot of documentation on that page that lets you know where and how to use that function.

### Completing & Pushing Changes
When you have finished your task and are ready to create a merge request you should have a code base with some overwritten code and a database with (maybe) some configuration overrides. Here is where the most care and attention to detail needs to take place so that you are merging no more and no less than what is required of your task.

1. First start with a `git status` to get the lay of the land.
2. If you have configuration updates that you need to push then you will run the `lando drush config-export` command. This will show you a warning of what changes will be made to the files in the local configuration directory. A key thing to remember is you may see some changes that you do NOT want to push and that is ok. Each configuration section is set into its own file. That means you only have to add and commit the changes you want and ignore the rest. Confirm / approve the changes. Run `git status` again to see the updated list of changes.
3. At this point slowly and specifically start staging your commit with `git add`. Again **make sure you are only staging the changes you want**. Don't just stage the entire config folder. User the `git diff path/to/file.whatever` command to see the changes you made.
4. Any configuration changes that you do not want to commit, can be reverted with the command `git checkout path/to/file.whatever` to restore the original version of the file.
5. With all of your files staged do a final `git diff --cached` to see exactly your commit. If you have to make changes to the files, go ahead and make them and then `git add` them again. Make sure you are not adding any development code such as `dsm` in modules or `dump` in themes.
6. Commit your code with `git commit -m "Refs #1234 - my update message"`. Using the exact start `Refs #1234` where 1234 is the gitlab issue you are working on helps tie the commit to the issue. Leave a specific commit message about the changes you have made.
7. Run `git push origin my-feature-branch` to push your branch to gitlab. When you run this command it will give you a status message including a URL you can use to create a merge request. Create a merge request with the url provided. When a merge request is created, an environment will automatically be spun up in platform.sh. If you are going to continue to push to this merge request then start the title with `WIP: ` so that it cannot be accidentally merged to dev.

At this point you can move onto the next step by heading back to [Update our local Git Repository](#update-our-local-git-repository)

### Working with a Colleague
If you are working on a branch with someone else, you will follow the same steps as above with just a few changes:

1. Always [Update our local Git Repository](#update-our-local-git-repository)
2. Instead of starting a new feature branch, you will pull down the existing branch with `git checkout branch-name && git pull origin branch-name`.  You can treat this just like working with dev, creating a new sub-branch from it for a new ticket to do your work `git checkout -b sub-branch-name`, pushing that branch to origin, and creating a merge request into the shared branch-name (this last step is done via the browser). 
3. Or, you can be very careful not to do work at the same time and just share branch-name.  In this instance, always do a `git pull branch-name` before making any local commits to ensure you are committing to the HEAD of the branch.  If you have local changes and need to do a git pull, then you can `git stash save my-changes` to save your changes in a temporary area while you do the git pull to get the latest HEAD.  Then do a `git stash pop` to bring your changes back and apply them to the new HEAD.  If there are any conflicts, then you will need to resolve these before proceeding.
3. Run `lando composer install` to grab any new additions to the codebase from the composer.lock file for the 'branch-name' branch. If you receive warnings about the composer.lock file being out of date, then run the command `lando composer update --lock` to update the composer.lock file. Stage and commit this updated lock file to 'branch-name'.
4. If you want to pull the database from the platform.sh environment for this branch then you will run `platform db:dump -f database.sql.gz --environment pr-1234 --gzip -y` where pr-1234 is the the merge request for your `WIP: ` feature branch


### QA Your Work

**OUT OF DATE**

Note: This stuff changes with the current project manager, so look at [our issue labels](https://github.com/spacebase/spacebasenz/labels) to get a better idea of the current philosophy.

Talk to the project manager if you need help prioritizing bugs. 

We have the following Priority Labels:

* ***P1*** - this is an emergency bug fix to prod and needs to get pushed ASAP
* ***M1*** - this is a required part of a feature milestone - the feature cannot be pushed to prod without it.

See the QA section of the [Dev Process](https://github.com/spacebase/spacebasenz/wikis/Development#dev-process) section to understand the QA process on this team.

We have a regression test site page for the site that covers basic manual regression testing:

[[Manual SpaceBase Regression Test]]

For repetitive tasks, you can either write behat tests or try browser automation.

Browser automation testing is super wonky and weird and broken in almost all tools, but we do have a page on it - maybe we'll get it working:

[[Regression testing spacebase with browser automation]]

### Getting Admin

If you need to get admin access to the remote platform then you can use `platform drush -p https://pr-xxxxxx.platform.sh/ uli`. Remember you don't need to change the password, just use it to log in.

## Writing Tests

Our local environments come equipped to test the site using behat, phpunit, phpcs and phplint. More information on this coming soon.

### Behat Testing

See our page on the topic [Behat Testing](./Development/Behat)


#### Quick Resources

Drupal meets Behat via DrupalExtension - login with a role and similar Drupal integration:
https://behat-drupal-extension.readthedocs.io/en/3.1/drush.html
Also blackbox, for regions: 
http://behat-drupal-extension.readthedocs.io/en/3.1/blackbox.html
These require your feature file (or Scenario) start with @api to integrate with Drupal.
@javascript is an alternative.


## Merging and Pushing to Dev and Prod(master)

Push to dev:
1.	Push the new feature branch to Gitlab.
2.	Create a merge request
3.	QA the change on the merge environment
4.	run <code>platform drush --environment=[qa-environment] config-import</code> to check that the config import was successful (this can currently fail silently).
5.	Take a snapshot of dev
6.	Merge to dev (if there are merge conflicts than abort)
7..	merge dev back into current open feature branches to keep them mergable.

If there were merge conflicts, then resolve these in the feature branch on local environment first by doing a local merge of feature branch into the dev branch to identify the conflicts.  Update the feature branch to resolve these conflicts.  Push the updated feature branch and re-test/QA. Repeat the merge to dev step.

To rollback a completed merge to dev:
1.	Click the “Revert” button on the merge request to generate a new merge request that undoes the effect of the original merge.
2.	Merge the new revert commit to dev.
3.	Restore the snapshot taken just prior to the original merge.

Push to live:
1.	Create a merge request for dev into master
2.	Take a snapshot
3.	Merge to master.  If there are merge conflicts then abort the merge.

If there were merge conflicts then resolve these on a new local feature branch (starting with dev) by merging into master to identify the conflicts.  Commit the conflict resolutions and push the new feature branch.  Create a merge request to merge this into dev and complete the merge.  Repeat the merge to live step.

To rollback a completed merge to master:
1.	Click the “Revert” button on the original merge request to generate an new merge request that undoes the effect of the original merge.
2.	Merge the new revert commit to master.
3.	Restore the snapshot taken just prior to the original merge.


## Updating Drupal core and contrib modules

First get a list of the updates available with `lando composer outdated --direct`.  Examine the list and determine which modules or libraries should be updated.  

To update Drupal core, run `lando composer update drupal/core --with-dependencies`.

To update Drupal contrib modules, run `lando composer update drupal/module-name`

NEVER run a general 'composer update' command, as this will result in all outstanding updates being applied which may cause the site to stop working.

It is recommended to update one module at a time, and to commit the changes from each separately.

Don't forget to run `lando drush updatedb`, `lando drush config-export` and `lando drush cache-rebuild` after the updates (or even after each module update).  If there are any configuration changes from the updates, then commit these to the code-base too.


```
notes from matts first class on this:

**** General

Keep you local development environment repository up to date with `git fetch origin` to get the latest commits to Gitlab.  Also use `git remote prune origin` to remove details of remote branches that have been removed from Gitlab.

If you are starting a new feature branch, then checkout the dev branch (`git checkout dev`) and pull the latest code from Gitlab (`git pull origin dev`).  It is also recommended that you (1) download a copy of the database from the dev environment and restore it to your local environment, and (2) sync the files directory in your local environment with the platform.sh dev environment as described above.
After getting the latest code, and possibly the database and files, you should also update your local code-base with `lando composer install`, and then update the config with `lando drush config-import` followed by `lando drush cache-rebuild`. 

**** Manually fixing merge conflicts:
Edit composer.json if necessary (never composer lock), then run `lando composer install` which will 
create a new composer.lock. If there are warnings about composer.lock being outdated, run `lando composer update --lock` to generate an updated composer.lock file.  Then both composer files can be committed normally. 
(Note that composer.lock might include automatic upgrades — these should be tested in 
the normal course of testing and merged in.)

css-related merge conflicts can similarly be handled by changing the scss, then running `sass scss/style.scss css/style.css`

manually fix merges and	push to	the target and the merge will automatically close


**** merge to dev instructions

Normally check buttons to "squash commits" and "remove branch."
update comment - mention issues. Warning: "Closes #1234"  will actually close an issue!
merge
add qa-dev tag to merge	request
make sure all issues addressed in the merge are in current milestone - label qa-dev
creates	qa env on merge
qa on qa env

**** Rollbacks

(these are first-draft notes after just one roll-back experiment:)

Currently, we don't have a setup to test a merge and easily "undo" the whole process to 
fix something and try again — if you merge a branch, it is merged by git, and whatever
changes the cex does to the database are done.

If you press “revert” it opens a new environment, which can then be merged.  [Further
documentation: you might revert the revert. I'm not sure the best way to go back to the
original branch, fix the problem, and commit the whole thing.]

Our current process does not revert the database: one of the steps when merging to
production is to back up the database, so in an emergency on production [say you deleted
the wrong content type via cex, and it removed content] that could be used. 

Cherry pick instructions (would be helpful to discuss): https://docs.gitlab.com/ee/user/project/merge_requests/cherry_pick_changes.html

**** merge to prod instructions

* snapshot master
* double check https://spacebase.co/admin/config/development/configuration
* create merge request from dev to master	called something like :	prod_03012018_1
that will create a prod qa environment like : https://pr-77-vmrobaa-ensz4qdpjmziw.us.platform.sh/
* qa as needed on the prod qa env - add any data, test config, test as non-admin - full qa
squash commits,	dont remove source branch, update commit message, complete merge
* cursory	qa on prod (spacebase.co)

NOTE: This next step may be out of order - consider intentional config edits on prod (currently simple blocks are in that category) when rewriting these

* hit the sync button on platform to sync prod data to dev so we are back up to speed for next weeks push.

```

## Viewing Email logs
The website is using mailgun for emails. The production website is the only environment that is configured to use the production domain on mailgun. All other branches are set to use the mailgun sandbox which restricts who is allowed to receive emails. If you are having errors you can run the following command
```
curl -s --user 'api:YOUR_API_KEY' -G https://api.mailgun.net/v3/YOUR_DOMAIN_NAME/events --data-urlencode event='rejected OR failed'
```

Links for [API](http://space-base.lndo.site/admin/config/services/mailgun/settings) keys and [Docs](https://documentation.mailgun.com/en/latest/api-events.html#examples).

## HELP!!!

Some times things might go wrong. Don't spend too long banging your head against the wall. If you can't get things back on track with the following tips, reach out for help.

* `lando composer update` will make sure you are not accidentally missing any libraries/modules.
* `lando drush cr` will rebuild your drupal cache.
* `lando restart` will restart the entire set of services.

See also tips and tricks on the [developer addendum](https://github.com/spacebase/spacebasenz/wikis/Development/Development-Addendum) page.

## Glossary

* twig
* drupal
* drush
* lando
* platform
* composer
