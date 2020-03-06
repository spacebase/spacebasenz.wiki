<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
    - [Status](#status)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Summary

This feature involves snapshotting our dataset for time series analysis.

It gives us beautiful options for dashboards like: https://developers.google.com/public-data/

We should be able to see, over time, how many organizations, users, events, etc. have been taking place by any of their facets.

It might also be really useful for embedding in blog posts (embed: https://support.google.com/publicdata/answer/1101193?hl=en )

It's not totally straightforward to do this, but we can start by setting up a cron to grab the directory orgs and users that we already export, so we can see the progression of those over time.

The first step would probably be to grab the csv files and save them as json.  Then, we would massage those into DataSet Publishing Language (DSPL) along the lines of this totally appropriate tutorial:

https://developers.google.com/public-data/docs/tutorial

Then, boom.  Access to cool shit.

A directory API should follow in place of the spreadsheet export, and all SpaceBases should publish in the same format.

### Status

Feature discovery stage.