<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
- [Status and General Notes](#status-and-general-notes)
- [Feature Set:  NZ Space Industry Inventory](#feature-set-nz-space-industry-inventory)
    - [Priority: 1](#priority-1)
    - [Status: 90%](#status-90%25)
    - [Business Case and Description:](#business-case-and-description)
- [Feature Set: Content Collaboration](#feature-set-content-collaboration)
    - [Priority: 2](#priority-2)
    - [Status: 66%](#status-66%25)
    - [Business Case and Description:](#business-case-and-description-1)
- [Feature Set: Impact Projects](#feature-set-impact-projects)
    - [Priority: 3](#priority-3)
    - [Status: 50%](#status-50%25)
    - [Business Case and Description:](#business-case-and-description-2)
- [Feature Set: OSS](#feature-set-oss)
    - [Priority: 4](#priority-4)
    - [Status: 0%](#status-0%25)
    - [Business Case and Description:](#business-case-and-description-3)
- [Feature Set: Report Rollup](#feature-set-report-rollup)
    - [Priority: 5](#priority-5)
    - [Status: 0%](#status-0%25-1)
    - [Business Case and Description:](#business-case-and-description-4)
- [Feature Set: Opportunity Board](#feature-set-opportunity-board)
    - [Priority: N/A](#priority-na)
    - [Status: 0%](#status-0%25-2)
    - [Business Case and Description:](#business-case-and-description-5)
- [Feature Set: Regions](#feature-set-regions)
    - [Priority: N/A](#priority-na-1)
    - [Status: 0%](#status-0%25-3)
    - [Business Case and Description:](#business-case-and-description-6)
- [Feature Set: Federation](#feature-set-federation)
    - [Priority: N/A](#priority-na-2)
    - [Status: 0%](#status-0%25-4)
    - [Business Case:](#business-case)
- [Feature Set: Industry Collaboration](#feature-set-industry-collaboration)
    - [Priority: N/A](#priority-na-3)
    - [Status: 0%](#status-0%25-5)
    - [Business Case:](#business-case-1)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Summary

Read this to understand the future direction of this software platform.

## Status and General Notes

This is a snapshot that will be re-conceived as needed.

Here we will:

* Translate our organizational goals into very high level feature sets for this, our platform software.
* Link out to design specifications.  

Here we will not: 

* Talk about implementation.
* Link out individual issues or milestones

We seek to create a common understanding and vision for the future of this platform, so that the team has enough background to make progress towards that vision.

**Last snapshot:**

* March 14, 10:18PM PST - Reflecting 2019 AeroSpace Challenge Sprint

## Feature Set:  NZ Space Industry Inventory 
### Priority: 1
### Status: 90%
### Business Case and Description:

Host an inventory of the companies, people, organizations, and events in the NZ space industry.  The inventory is valuable only if it is searchable/mineable in a way that our staff and other target customers (govt, industry, and community) deem useful. 

We believe we have most of the data and features in place for the directory.

Te only reason this is listed at below 100% is that, in order to get some basics working, we downgraded the [faceted search](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/Faceted-Search-Spec) and [map search](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/Maps-for-content-navigation) features below MVP functionality for the directory.

## Feature Set: Content Collaboration
### Priority: 2
### Status: 66%
### Business Case and Description:

SpaceBase NZ staff currently generate useful homegrown content - videos, blogs, and news, mostly.  This mostly externally hosted or cross-posted to youtube, medium, and facebook. 

We have a high-level description of our strategy to develop content collaboration [here](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/Content-Channels).

The summary of this:

1. Site-editors can create content of each type (videos, blogs, and news), and that content is adequately displayed on the site (searchable/browseable, etc.)
1. Site-members can create content that must be approved by site-editors.  Like the directory and calendar, we believe that members will contribute to this effort in the long run, but it's just the site-editors today.  
1. Development of content will generate a record of content creation by site-members, giving them credit for each contribution, and allowing others to find their content via their user profile.  

That last bit, the creation of a public contribution credit record, will be critical in later stages of our platform development.  As soon as the content creation record  exists, it will be pegged to a blockchain.  That feature set is called [Contribution Credits](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/Contribution-Credits).  

We intend to credit users for doing things other than just generating original content - site-members will be considered to have contributed when they do useful things like report bugs, fully complete their profile, bring others to the site who complete their profile, etc. There is a lot we can usefully track and, ultimately, reward.

## Feature Set: Impact Projects
### Priority: 3
### Status: 50%
### Business Case and Description:

[Impact Projects](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/Projects) are projects that have a positive impact on the NZ Space Industry according to our mission and values.     

The acid test for the first implementation of this feature set is that editors can describe and organize the NZ AeroSpace Challenge on the site, and report out our progress.  

Projects require [Direct Messaging](https://github.com/spacebase/spacebasenz/wikis/Direct-Messaging-Spec) The Direct Messaging UI needs a lot of work.  We would like any site-member to be able to DM any other site-member, and any site-member to DM any project or org owner.

In the long run:

1. We want other site-members to use the site to implement impact projects.  We ultimately envision a few Impact Projects run by our staff in NZ, and a dozen or so Impact Projects run by site-members, which we will support with time and other resources.  This requires Project 
1. We will want voting to be added to the system, so that members with contribution credits can "spend" those to vote on the projects they prefer SpaceBase staff spend resources supporting.
1. Donations are a major feature set that we would like to make available to project owners.

## Feature Set: OSS
### Priority: 4
### Status: 0%
### Business Case and Description:

We are looking to collaborate with others on the development of this software in an open manner.  In order to get that done, we need to update the docs, license, and collaboration tools a bit.  

This is something that can be done at any time we have the bandwidth to do it, and promotion can be done at a later date, and probably that's the way it will go down.

No spec for this, we'll knock this out of the park over time, but on day one it will be a very soft launch.

## Feature Set: Report Rollup
### Priority: 5
### Status: 0%
### Business Case and Description:

[Impact Reports Spec](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/impact-reporting)

We will build a mostly static impact report as an MVP, highlighting our activities.

Long term, our impact report will automatically aggregate reports from all impact projects into an impact report for our entire organization.  

Even Longer term, the federation would want to roll up all the impact reports from all the spacebases.  

## Feature Set: Opportunity Board
### Priority: N/A
### Status: 0%
### Business Case and Description:

This is useful when we have traffic, which might not happen for quite a while.  We did spec it [here](https://github.com/spacebase/spacebasenz/wikis/opportunity-board), though.

## Feature Set: Regions
### Priority: N/A
### Status: 0%
### Business Case and Description:

More docs, devops, and hosting analysis will need to be done to bring additional regions on board.  

Teams will run their own SpaceBases as admins, but we will likely host the first few of them.

## Feature Set: Federation
### Priority: N/A
### Status: 0%
### Business Case:

Depends on: having a second regional spacebase.

Not going to cover this because it's so forward looking, but we have a [description here](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/United-Federation-of-SpaceBases).

## Feature Set: Industry Collaboration
### Priority: N/A
### Status: 0%
### Business Case:

Not going to cover this because it's so forward looking.  We will integrate the spacelaunch prototype here.
