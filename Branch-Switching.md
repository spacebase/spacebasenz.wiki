Drupal contains run-time logic in the codebase (/web and /vendor) and the database, and logic can be committed and imported into the database (/config/sync). 
The spacebase git configuration excludes

* drush/contrib
* vendor
* web/core
* web/modules/contrib
* web/themes/contrib
* web/profiles/contrib
because these can all be rebuilt based on the contents of composer.lock. 

When switching between existing branches, this only changes the composer.lock and composer.json files and config, along with custom modules and themes, meaning that on each branch switch the local codebase needs to be rebuilt to allow for changes to contrib modules and related patches to be applied.

Similarly, if a new branch was checked out but the database from the previous branch was left in place, any database changes (ie config) made locally and then exported as changes to /config/sync, would overwrite config previously exported and committed to that branch, but that was not present on the database currently being exported from. 

This can clearly get very messy (especially if there is config-import failure on platform). This next list will save you.

When switching branches. 

1. Checkout the branch
2. Download the database from dev (which will have had its database logic successfully built from the /config/sync directory on the dev branch) <code>platform db:dump -f database.sql.gz --environment dev --gzip -y</code>
3. Import the database <code>lando db-import database.sql.gz</code>
4. Build the local codebase with <code>lando composer install</code>
5. Update the local database from the codebase with <code>lando drush updatedb</code>
6. Install the branch config with <code>lando drush config-import</code>
7. rebuild local caches with <code>lando drush cr</code>

After every pull repeat 4,5 6 and 7. This is in case someone working on the same branch has exported config, added another module with composer etc, as this will not be reflected in the codebase after the pull.

If you need to quickly return to the branch you were on, it may be efficient to make a local database dump (eg database.branch-number.date.sql.gz) before switching, so you can importing this database again afterwards.



