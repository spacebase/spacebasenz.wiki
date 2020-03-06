<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Behat](#behat)
    - [What to test](#what-to-test)
    - [Getting the tools](#getting-the-tools)
    - [Executing the tests](#executing-the-tests)
        - [Good practices and tips for running tests](#good-practices-and-tips-for-running-tests)
        - [Setting up behat for a new QA or dev environment](#setting-up-behat-for-a-new-qa-or-dev-environment)
        - [Running tests on a remote environment](#running-tests-on-a-remote-environment)
        - [Known problems with behat on remote environments](#known-problems-with-behat-on-remote-environments)
    - [Create a new test](#create-a-new-test)
    - [Follow our status codes style](#follow-our-status-codes-style)
        - [Identify an element on the page](#identify-an-element-on-the-page)
        - [Helpful Hints and behat oddities](#helpful-hints-and-behat-oddities)
        - [Troubleshooting](#troubleshooting)
            - [Javascript](#javascript)
        - [Reference for Drupal API tests](#reference-for-drupal-api-tests)
        - [Next steps](#next-steps)
- [Drush, 3 Examples](#drush-3-examples)
    - [Behat integrates directly with drush, behind the scenes, using aliases similar to the next two examples.](#behat-integrates-directly-with-drush-behind-the-scenes-using-aliases-similar-to-the-next-two-examples)
    - [Run it using platform, via ssh to environment, drush runs at platform:](#run-it-using-platform-via-ssh-to-environment-drush-runs-at-platform)
    - [Run it locally, using a drush alias. This is how behat does it.](#run-it-locally-using-a-drush-alias-this-is-how-behat-does-it)
- [Getting help](#getting-help)
    - [Development Notes](#development-notes)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Behat

### What to test

Testing data privacy and scope is our primary focus - users should only be able to access data and take actions on data that they were intended to.  [We keep our documentation on that up to date here.](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/ACLs-by-user)

Secondarily, features or corner cases of features that might not come up in a cursory regression test are good candidates.

Finally, any bugs found during new feature evaluation should automatically be considered for inclusion in a test. Gitlab has a label, `Behat`, which we add to issues that we feel should be evaluated for testing.

We will never test Drupal itself or any other package that comes with it's own tests.

### Getting the tools

The behat stuff is all in a vendor directory so it should be managed by composer.  We use drush 9 or better so that should be in composer.json.

You will want to have chrome and chromedriver.  Some people have reported this missing on their OS.

Chromedriver *should* come with chrome on your platform.  For me, it was installed as /usr/local/bin/chromedriver, and when I ran it, it displayed the same version as the version that I see in Chrome|About Google Chrome so I'm pretty sure it installs with chrome.

If for some reason you don't have chromedriver you can get it [here](http://chromedriver.chromium.org/).

### Executing the tests

At the command line, issue this:
 
`lando behat --config=/app/tests/behat.yml --name="Test calendar"`

where "Test Calendar" is the name of the feature you'd like to test.

Omit the --name option to run all tests — that is generally not recommended since there may be Status:WIP tests that don't work.

This should run all the regular tests that clean up after themselves:

* `lando behat --config=/app/tests/behat.yml --name="Status:main:clean"` 

This runs additional tests (intended), and is ok to run on dev or qa but may leave some content:

* `lando behat --config=/app/tests/behat.yml --name="Status:main"` 

This is the format that we use in .feature files to tag tests as part of an group of tests that can be executed with behat options:

Status:main:clean-req:content  

That tag will run all the tests that clean up after themselves.  

#### Good practices and tips for running tests

- To run this in a less verbose form add `--format=progress_fail`.
- If a test starts to show failures, don't break out of it: it needs to run to the end to clean up.
- If something goes wrong, check for screenshots in:  app/tests/screenshots
- A likely source of errors while using the tests is if cleanup fails, and users are entered into the database and not deleted. Simply delete them using your browser.

#### Setting up behat for a new QA environment


To set up a new qa environment so that behat tests can be run:


1) Add a yml file here: ./spacebase/drush/sites

Example: pr-286.site.yml contains:

```
pr-286:
  root: /app/web
  uri: 'http://pr-286-wr3x6aq-ensz4qdpjmziw.us.platform.sh/'
  host: ensz4qdpjmziw-pr-286-wr3x6aq--app@ssh.us.platform.sh 
```

Note: the "host" is the command that lets ssh work; ie, if you try to run `ssh ens....` it should work.  Get it from https://console.platform.sh/richard-bodo/ensz4qdpjmziw (possibly other places too) and set the environment, copy the ssh value. 

Also run `platform drush-aliases -r` to refresh drush aliases.

@ToDo: We might be able to link to the platform aliases at .drush/site-aliases or similar, have not experimented yet, perhaps a symbolic link.   

2) Edit ./tests/behat.yml.  Cut/paste/edit the examples at the bottom of the file to add a new stanza for your new environment.

Example:

```
pr-286:
  extensions:
    Behat\MinkExtension:
       base_url: "https://pr-286-wr3x6aq-ensz4qdpjmziw.us.platform.sh"
    Drupal\DrupalExtension:
      api_driver: 'drush'
      drush:
        alias: 'pr-286'
```

As above, the api_driver must be set to "drush" for remote sites, and preferably to "drupal" when testing locally.  The Drupal API driver gives better error messages and has less problems than the "drush" driver. 

#### Running tests on a remote environment

Behat.yml lists all it's default settings for local environments at the top of the file, and there are overrides at the bottom of the file for different remote environments.  You can tell behat which URL to hit, which APIs to use, etc. in that file.  See the bottom of behat.yml for examples of settings for remotes. 

Examples of behat commands for running on remote environments:

* `lando behat --profile pr-286  --config=/app/tests/behat.yml --name="Test calendar"`
* `lando behat --profile dev  --config=/app/tests/behat.yml --name="Status:main:clean"`
* `lando behat --profile dev --config=/app/tests/behat.yml --name="Test home page using javascript"` 

#### Known problems with behat on remote environments

** drush does not seem to be signing in correctly... when doing javascript tests. Currently not budgeting time to keep investigating.  

** These docs are being written before code is pushed to dev, so expect errors ... and delete this line when tested.

### Create a new test

Work from an existing test in app/tests/features when creating a new one--choose one of the existing files as a starting point.

For a "Hello world” equivalent see: basics_hello_home.feature or basics_links.feature.  

For middle-complexity see: main_flow.feature, which goes through users with different access doing things. 

Other test categories: calendar, discussion, link, organization, people, search [may be dated/changed, just check directory]

For javascript tests, set the scenario or the feature with @javascript:

 - @api uses the api_driver set in behat.yml ... which we toggle between drush and drupal as needed. @drush and @drupal are, so far, always chosen based on @api

When we need to code new commands that are not currently available in the behat framework:

Makes sure that behat.yml has a context for the code you want to write in the context section, ex:

```
      contexts:
        - FeatureContext
```

We added our new commands as functions within spacebase/tests/features/bootstrap/FeatureContext.php.  We tell behat how to activate a command with the comment at the top of each command function, like so:

```
/**
   * @Then I click the link containing child element :arg1
   *
   * Intended for fa graphic links
   * Link is immediate parent
   */
```

### Follow our status codes style

At the top of your .feature file, you will add a status code - Example:

```
# Comment
@api
Feature: Test calendar. Status:main:clean.
```

These are all the tags we are using right now:

* Status:WIP
* Status:main:clean
* Status:main:dirty
* Status:main:_____-req:content

#### Identify an element on the page

When trying to identify a place to click on the page, inspect the code to see if there is one of the following available to reference, id|name|title|alt|value. If none of those are surrounding the element you want the test to access, then you'll need to either:

- hunt it down and add, most likely, an `id="behat-new-post'` attribute to the a tag in the code. 
- use or write a custom feature context: see FeatureContext.php "@Then I click the link containing child element :arg1" — we often have links which contain a child element that has a class that identifies the link. Or write something similar to find the content.

For example, when searching for the social media button for Facebook in the footer, you go to the Simple Block admin page (/admin/structure/block/simple-block), and add `id="behat-facebook"` to the a tag so it's like this `<a href="https://www.facebook.com/groups/SpaceBaseNZ/" target="_blank" id="behat-facebook">`.

In another example, when filling out a new user form, this identifier, `edit-field-first-name-user-0-value`, is already available for use on the first name field on the page. We don't have to go into a twig file or code to embed a unique id in this situation.

#### Helpful Hints and behat oddities

* When writing access tests, write a test you expect will fail, and then look at the screenshot to see what that should be, e.g.:  
`And I should not see "You are not authorized to access this page"`
* `Then I break` lets you see the site mid-test.
* `Then print current URL` can check that you're not accidentally testing localhost
* The behat parser can't parse every html string properly.  Sometimes when there are lots of spans and divs in a file it will get confused.  You can often solve this by putting an extra id in the html for it to find.  Not perfect, but it works if you need to get a test written.

#### Troubleshooting

A screenshot is captured anytime an error is returned by a test. You can find the screenshots in ./tests/screenshots. In developing these tests, it's become apparent that when having a line that says something like `Then I should see "My Test Discussion"` it's good to have a companion line that says `And I should not see "Join SpaceBase, then join the organizations you are interested in"` to handle the expected alternate situation being tested. Plus, having an "I should not see" will plainly display the result of what's failing in the Behat results.

To force a screenshot, use this command in a scenario `And I save screenshot`.

##### Javascript

Javascript tests were particularly difficult to set up. There is a wild variety of advice and ways to do it (long notes in Stephen's google drive docs, ask if needed). For our current setup, we found one "gotcha" and expect more...

We use ChromeDriver (currently 73.0.3683.20) to have behat "drive" your chrome web browser. If the versions don't match up (and I bet every now and then composer update can update chromedriver, and every now and then you will update chrome, not in sync!) then things likely stop working. Just make sure the versions match up.

#### Reference for Drupal API tests

There is an excellent resource here that shows all the feature contexts already existing for the Drupal platform, https://cgit.drupalcode.org/doobie/tree/features/bootstrap/FeatureContext.php. 
This link shows Behat example code for Drupal, https://cgit.drupalcode.org/doobie/tree/features/drupalorg/.
They are not that hard to write, but extending our own tests/features/bootstrap/FeatureContext.php

#### Next steps

 - Developers can use drush to run tests on qa and dev environments; automatic execution was decided against.
 - Continuous testing integration with travis or similar is possible, 
 - Some of the tests still require the fixtures of preexisting users or organizations, though these are generally being removed — some may purposefully test for SpaceBase specific known content, labeled appended "\-req:content"
 - Testing the sending of an email notification is nice to have, and tying into Mailgun would be ideal. There exists a Mailhog extension for Behat but we have not implemented it, yet.
 - Testing entering an address is challenging due to the ajaxy way the form renders AFTER selecting the country code from the dropdown. Again, this might be solved with selenium support. —> We are probably ready to do this now with @javascript tests, but no one has budgeted time for this. Might now be easy?
 - Searching needs more extensive testing described and less fixturing ... search tests are tricky because cron needs to run to put new content into the search database[?], unless we force a fixture (searching for known older content.) Locahost and qa testing of search may be broken.

## Drush, 3 Examples

### Behat integrates directly with drush, behind the scenes, using aliases similar to the next two examples.

### Run it using platform, via ssh to environment, drush runs at platform:
`platform drush -v -e pr-270 "ucrt dude4  --password afsadsf --mail d2@spaceshare.com"`
Running command: ssh '-o' 'SendEnv TERM' 'ensz4qdpjmziw-pr-270-ks253ky--app@ssh.us.platform.sh' 'COLUMNS=80 drush --root="${PLATFORM_DOCUMENT_ROOT:-${PLATFORM_APP_DIR:-/app}/web}" --uri='\''https://pr-270-ks253ky-ensz4qdpjmziw.us.platform.sh/'\'' ucrt dude4  --password afsadsf --mail d2@spaceshare.com --verbose'

### Run it locally, using a drush alias. This is how behat does it.
`lando drush @pr-270 ucrt dude5  --password afsadsf --mail d5@spaceshare.com`
No error reported, seems to work (but users not getting logged in when I run behat.)

## Getting help

The doobie project we are using: 

Project Page: https://www.drupal.org/project/doobie 

Support: https://drupal.slack.com/messages/C1BB308HH/?

The underlying php behat suite: 

Project Page: https://github.com/Behat/Behat

Support: https://gitter.im/Behat/Behat

Note: Doobie hasn't been touched in 3.5 years, but the php behat suite is actively maintained.  Mink is actively maintained

### Development Notes

Selenium setup primarily based on this: 
https://github.com/lando/lando/issues/360#issuecomment-404895899

Stephen's work notes, not cleaned up for viewing but may have useful details, are here: https://docs.google.com/document/d/1w5zNdTGSm_swddlyI_bilS5IgaKWERi4Rz-2R-61Is8/edit?usp=sharing