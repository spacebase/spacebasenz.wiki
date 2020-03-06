<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Development Addendum (to main Development doc : favorite commands, common problems, explanations to confusing parts.](#development-addendum-to-main-development-doc-favorite-commands-common-problems-explanations-to-confusing-parts)
    - [Visualization of git, composer and database flow](#visualization-of-git-composer-and-database-flow)
    - [Git challenges: composer, drush cex, Special Cases](#git-challenges-composer-drush-cex-special-cases)
        - [`lando drush cex`](#lando-drush-cex)
        - [composer for contrib code](#composer-for-contrib-code)
            - [new modules](#new-modules)
        - [Working together before pushing to dev](#working-together-before-pushing-to-dev)
        - [`git pull` and permissions problems](#git-pull-and-permissions-problems)
        - [Problems & commands that might help](#problems-&-commands-that-might-help)
            - [Locally](#locally)
            - [Working branch (or dev or master) servers](#working-branch-or-dev-or-master-servers)
        - [rsync files](#rsync-files)
    - [Dev environment tips](#dev-environment-tips)
    - [Lando and Docker & Locahost Issues](#lando-and-docker-&-locahost-issues)
        - [Mac Problems](#mac-problems)
            - [Platform and Path Problems](#platform-and-path-problems)
                - [](#)
            - [Efficiency & Docker](#efficiency-&-docker)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Development Addendum ([to main Development doc](/Development) : favorite commands, common problems, explanations to confusing parts.

## Visualization of git, composer and database flow

https://docs.google.com/drawings/d/1ncwjq14osO4dgAygZETQ6SvLC07bivspZ9yKmAgcvGs/edit?usp=sharing

After using the commands on the dev page by rote, try again following this diagram, and hopefully things will make sense. Notify/edit where it doesn't!

## Git challenges: composer, drush cex, Special Cases

### `lando drush cex`

That command creates configuration files from your Drupal database and puts them into 
config files, for example if you create a view using the browser. If you don't need
to do this step — if all your changes are in code — skip it!  If you do need to put
configuration into files (editing a view, for example), use 
`git add ...` to add exactly
the files you need, and no others, and check carefully after the merge — especially
make sure that other people's recent work isn't overwritten.

### composer for contrib code

Our custom code is straightforwardly handled by git. Contrib code is downloaded from online sources by composer, which is sometimes but not always handled by platform:

`lando platform build` will run composer as you set up your environment; 
 `lando composer update` can be run after pulling in new composer files via git.
 
 This takes the composer.json file (and composer.lock file, to determine versions) and collects the necessary code for the project. Note that for modules and themes, we have /contrib and /custom folder right next to each other in the code: composer will handle the contrib folder, and git will handle our custom folder.

#### new modules

Add modules with `lando composer require drupal/module-name`

Run it in your main directory, being careful not to create a new composer.json file
in an inside directory.

Work with whoever is handling the complex merges if you have to do this, since work can easily
overlap and the composer.lock file is tricky...[edit]

Amazing educational cheat sheet: http://composer.json.jolicode.com/

### Working together before pushing to dev

If you're working on a branch with someone else, passing work back and forth:

When you are starting a branch someone else is working on:
(someone please confirm that these commands work and help me fix || erase this note)
1.  `git checkout branchname`
2.  `git pull origin branchname`
3.  `lando composer update` .   
5.  `git checkout branchname`

Sample command to pull the database from a different environment, instead of dev:

platform db:dump -f database-from-branchname.sql.gz --environment environment-branchname

(If you are working with someone else, and working with views or similar, you can either use the same database, or lando drush cex to put changes into code and then 


### `git pull` and permissions problems

Drupal locks down 'web/sites/default/' (and perhaps other directories) from writing.
If you edit those, then
`git pull origin dev` will produce an error like:
error: unable to unlink old 'web/sites/default/drushrc.php': Permission denied

Solution:
Tell the team to run these commands before pulling your changes, from their main directory:
`chmod 755 web/sites/default/`
`git pull origin dev`
`chmod 555 web/sites/default/`

If you get the error, undo anything that git successfully pulled before running it again, one way to do that is:
`git status``
If anything changed, check it back out or stash it, eg
`git checkout -- web/modules/custom/email_group_administrators/email_group_administrators.module`
(`git reset --hard HEAD` will also get you back — especially useful if there are many files.)
Then sandwich your git pull in the chmod's as above. 

Using `sudo git pull ...` can mess other things up.






### Problems & commands that might help

#### Locally 

`lando info`
`lando rebuild` (with caution)
`lando composer update` to get your contrib modules to match the git branch.
`lando drush cr`      (cache rebuild for Drupal)
`lando logs`


#### Working branch (or dev or master) servers

clear cache:
`platform drush -e branch cr`

get login: (another technique than above command - try either. When my mac dev environment
was suffering, the below was more consistent:)
drush -p  https://dev-54ta5gq-ensz4qdpjmziw.us.platform.sh/ uli

Instructions
https://docs.platform.sh/frameworks/drupal8/developing-with-drupal.html
This includes commands for sync'ing databases, which I haven't used yet.



### rsync files

notes If you're running rsync on MacOS, you should add --iconv=utf-8,utf-8-mac to your rsync call.

_untested_ copy files from master (consider using dev) to local. Be sure not to 
go in the wrong order.
rsync -a --delete --iconv=utf-8,utf-8-mac ensz4qdpjmziw-master-7rqtwti--app@ssh.us.platform.sh:/app/web/sites/default/files/  /app/web/sites/default/files/  

This should work — it didn't when Mac platform was imperfect, to copy files 
dev to local. [edit if you try — watch for going in wrong direction!]
platform drush rsync @platform.dev:%files @platform._local:%files 


## Dev environment tips
Set up your site for dev — don’t commit this:
lando drupal site:mode dev


## Lando and Docker & Locahost Issues

###  Mac Problems

#### Platform and Path Problems

Flavors of this have been occurring for many Mac users, intermittently:
[StephenCataldo:~/lando/spacebase] cataldo% lando platform build
/bin/sh: 1: /var/www/.platformsh/bin/platform: not found

Duplicating ~/.platformsh at /var/www seems to be a solution, more testing needed.

Re-installing platform and trying to fix errors was working, but we need better notes:
curl -sS https://platform.sh/cli/installer | php

A fix is in the works. Edit this again.

#####

If you see this error:

```
  Invalid refresh token.                                                     
                                                                             
  Please log in by running:                                                  
      platform login   
```

And then are told you are already logged in, `platform logout` the `platform login` and everything came back. I believe on my system I've got platform installed, and am logged in, both at `/var/www/.platformsh/bin/platform` and `/Users/stephencataldo/.platformsh/bin` — I think this is related to fixes the above problem.


#### Efficiency & Docker 
Explanation of the main problems: https://blog.datasyndrome.com/docker-on-os-x-hyperkit-not-ready-21c3ca74562a
(and a recommendation to use something else!). 

Interesting posts if anyone is still having problems: 
https://forums.docker.com/t/com-docker-hyperkit-up-cpu-to-340/13057/73
Getting docker to see your files as cached or delegated seems to be a key — 
but the problems stopped for me when I bought a new computer, so untested.
General advice by people who seem expert:
https://apple.stackexchange.com/questions/10738/how-do-i-debug-an-out-of-control-kernel-task-process/232402#232402
https://apple.stackexchange.com/questions/178281/how-to-investigate-high-kernel-task-memory-usage/178353#178353
