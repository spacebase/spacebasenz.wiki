<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Import Data into SpaceBase](#import-data-into-spacebase)
    - [Quick Instructions for Adding Organizations / my cut-and-paste to go live](#quick-instructions-for-adding-organizations-my-cut-and-paste-to-go-live)
        - [Enable Modules:](#enable-modules)
        - [Prep CSV and it in files:](#prep-csv-and-it-in-files)
        - [Load the Yaml config in the browser:](#load-the-yaml-config-in-the-browser)
        - [sftp the files, then run drush to apply config, on the environment:](#sftp-the-files-then-run-drush-to-apply-config-on-the-environment)
            - [In the warm-up runs on localhost, expect back-and-forths:](#in-the-warm-up-runs-on-localhost-expect-back-and-forths)
    - [Discussion of above](#discussion-of-above)
        - [UI vs Drush](#ui-vs-drush)
            - [Nerd.](#nerd)
- [Exports](#exports)
            - [Users:](#users)
            - [Organizations:](#organizations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Import Data into SpaceBase

## Quick Instructions for Adding Organizations / my cut-and-paste to go live

The code is already committed. The steps below are for the first migration to master, and worked. Changes to do this on localhost I hope will be obvious. First CSV and config are attached.

The basic process is to prep the spreadsheet and put in the public directory (Or adjust the yaml. All the info is public for orgs;  be more careful if not.) Then prep a yaml config sb_migrate_orgs_definition.txt and load it in the browser, then run the migration with drush.


### Enable Modules:
migrate_process_extra
Migrate Process Extra Plus for SB
Migrate Source CSV
Migrate plus, tools.
(Probably turn these off when done. Some were already on.)

### Prep CSV and it in files: 
match the style of the original csv, sp_primer_companies_no_segment.csv 
Then:
sftp ensz4qdpjmziw-master-7rqtwti--app@ssh.us.platform.sh
Remote working directory: 
cd /app/web/sites/default/files
put sp_primer_companies_no_segment.csv 
** this assumes there is no private information, as is currently the case **
Erase this file when process is done.

### Load the Yaml config in the browser:
Edit  sb_migrate_orgs_definition.txt. Set a new id (such as increasing the count integer) and if it takes more than one upload, edit the id each time. Everything else should be the same.  (Future: either go all UI, or no UI and do this via drush.) In browser:
http://spacebase.lndo.site/admin/config/development/configuration/single/import
Select “Migration” (Not “Group Type”!)
Cut and paste the file.

### sftp the files, then run drush to apply config, on the environment:
I found it easier to ssh, so the commands are the same on practice-branch, dev, master.
Go to Platform and get the ssh access for the branch you want to perform the migration on.

[1] Go to the directory with your csv. replace ssh with sftp from the access and run it. 
`cd /app/web/sites/default/files`
`put _add_nz_orgs_formatted_x.csv`  
... do the last steps in another window, but eventually come back to here: `rm _add_nz_orgs_formatted.csv` 


[2] in another window, use the access info to ssh:
[lando] `drush cache-clear drush`
(Do again if forget to enable modules, or anything else)
`cd web`
`drush migrate-import  your_organizations_import_id_x`

#### In the warm-up runs on localhost, expect back-and-forths:

// look at the messages. If the import says they’re all imported, and no messages here, success!
lando drush mmsg 

// fix problems in the spreadsheet
// Roll back migration 
lando drush migrate-rollback migrate-id

// If necessary, edit and change id on yaml and start over.

More drush commands: https://www.drupal.org/node/1561820

* The migration isn't perfectly in tune with search, that's ok, ignore these messages:
"Warning: While indexing items on search index Sitewide Search, 1     [warning]"

* There were issues with URLs. The current setup accepts blanks, and tries to turn www.example.com into http://example.com. It tries the urls. You might need to edit the spreadsheet. In general, remove problematic data and add again by hand (it was 2 out of 60 on the first dataset.)

* There can be some confusing entries: if their server is down you might get a 404. You can always cut out a url (leave the commas) and deal with it by hand later. 
* "A colon cannot be used in an unquoted mapping value" => This means you are off by a space in the config file! Nothing to do with colons, at least for me…

If things go wrong, `drush migrate-stop id` might help (or in my experience hangs at “is busy with another operation: Stopping“ = try to work out kinks on localhost.)





## Discussion of above

### UI vs Drush

I was hoping for a site-administrator-ready way to do this, but found the state of the UI is a mess. The above method of using the browser UI to load the config and then drush to run it is I suppose inelegant but works; might switch to all UI if that advances, or would recommend all drush, next time.

#### Nerd.

The Group module aims to be a standard entity. As such, it doesn’t need special code 

migrate_ui module has been abandoned, and in general I regret efforts to stay in the browser; drush development is just further along.

Groups are glued to nodes via Group Content. 
For our data migration, most of the advice out there is for connecting imported nodes to existing groups, instead of creating groups. => importing content or users and attaching it to groups is both harder and better-exampled than creating groups.
This seems like the best discussion, but I didn't have to do the things here: https://www.drupal.org/project/group/issues/2797845

CSVs to model on and migration to paste:
[_add_nz_orgs_formatted.csv](/uploads/98da03f4b610aa240d4046b9b8d0549e/_add_nz_orgs_formatted.csv)
[sb_migrate_orgs_definition.txt](/uploads/5afd628cb0e9c66fa8ec1248ff9345f5/sb_migrate_orgs_definition.txt)


# Exports

These views can be modified easily if you need a slightly different data export. Log in with sufficient permissions, and expect a file to download (what is on the screen is not important; not spec'd yet.)

#### Users:
https://spacebase.co/admin/exports/users.csv?_format=csv

#### Organizations:
https://spacebase.co/admin/exports/spacebase_nz_orgs?format=csv 
