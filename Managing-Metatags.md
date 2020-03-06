<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status:](#status)
- [Summary](#summary)
- [How metatags work on this site.](#how-metatags-work-on-this-site)
- [Editing Metatags](#editing-metatags)
    - [Editing Metattags on site pages](#editing-metattags-on-site-pages)
    - [Editing within the site config system](#editing-within-the-site-config-system)
- [Refs:](#refs)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Status:

WIP, but should still be useful.

## Summary

This covers editing metatags on spacebase.co, which uses the drupal metatag module.

## How metatags work on this site.

There are defaults for everything on the site.  You can configure defaults overall for pages, defaults for specific content types, and defaults for individual content objects or pages.  

You can also insert "tokens" on any object to create dynamic metatags.  The inline help is pretty excellent and it doesn't take too much playing around to find out how to insert dynamic tokens.

See "Editing within the site config system" below to get to the right place to edit defaults.

See the refs for links to the docs on the drupal metatag module.

## Editing Metatags

**Log in as an admin to edit metatags.**

### Editing Metattags on site pages

Mouse over the pencil on any object on the site when logged in as admin and click on it, then hit edit.  Most config pages are very simple and the metatag editing should be obvious.  If it's not totally obvious, search the page for "metatag" and you will find it.

### Editing within the site config system

First, log in as admin and go to config, then find the MetaTags section under "search and metadata".

![Screen_Shot_2018-07-23_at_5.04.07_PM](/uploads/b9c4d59011f6d47b6c12e4044c85c93b/Screen_Shot_2018-07-23_at_5.04.07_PM.png)

## Refs:

Drupal metatag modules we are using:

https://www.drupal.org/docs/8/modules/metatag

Original ticket for the metatags feature with some implementation notes: 

https://github.com/spacebase/spacebasenz/issues/226


