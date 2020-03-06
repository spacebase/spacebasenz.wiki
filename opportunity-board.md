<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary:](#summary)
- [Status:](#status)
- [Basics:](#basics)
        - [Opportunities have:](#opportunities-have)
        - [List/Sort Opportunities](#listsort-opportunities)
        - [Search Opportunities](#search-opportunities)
        - [Post a new Opportunity](#post-a-new-opportunity)
        - [Pause and re-post](#pause-and-re-post)
        - [Timed expiration of an opportunity](#timed-expiration-of-an-opportunity)
        - [Email notification](#email-notification)
        - [UI notes](#ui-notes)
        - [RSS feed](#rss-feed)
- [Contribution Credits:](#contribution-credits)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Summary:

The Opportunity Board is a classifieds ad system that site-members can post on.  It costs at least one contribution credit for 30 days of ad visibility.  In the current design, we have to count the number of days an opportunity is published, so that site members can get their fair share of visibility.

## Status: 

V0.1 - first draft - no implementation - looking for feedback

## Basics:

Site members can create opportunity postings if they have a contribution credit.

#### Opportunities have:
* Type: Need Service or Have a Service
* Post Date: on first publish
* Days Posted: Internal counter
* Title: Basic shorter-than-twitter-length description of the opportunity.
* Description: Rich text description of the opportunity in detail
* Contact: Detailed contact information if member-member messaging is not enough (also needed if we get cross-posting with other sites)

#### List/Sort Opportunities
This is the default view of the classified ads.  One line description with a link to the opportunity, paginated list, sort by type.

#### Search Opportunities
Paginated results from any search by text string on title and/or description.  Search only one of the two types if needed (we might have more facets later, but that's the MVP).

#### Post a new Opportunity
Create all the basic content types.  ToS agreement and possibly a captcha will be needed for this form.  Site member must have a contribution credit to post.  Part of posting is "adding credits", in which the user can add as many contribution credits to the post as they like, as long as they have them.  When they hit "post" those credits are locked up, awaiting publishing of the post.

#### Pause and re-post
We need a way for people to temporarily take their opportunity down (pause), and request re-publishing (re-post).  The opportunity owner can publish, get it approved, then unpublish their opportunity, and later request to publish it again.  It still expires at it's one-month expiry date.  We only count days published against their 30 days.

#### Timed expiration of an opportunity
Opportunity owner gets an email telling them that the opportunity has been unpublished, and that they can add another contribution credit to republish for another 30 days.  The ad goes into the paused/unpublished state until they edit the ad, where they will see a button to "add credits".

#### Email notification
Initially, we need an email sent out to all-editor-mail@ when an opportunity is created, and the user needs to be notified that their post will be approved as soon as possible.  This is the general pattern of all other content creation right now - we check it and publish it manually, and let email notification drive us.  This might change in the future, but we'll change it for most content types at the same time.

#### UI notes 
We are generally looking to be lightweight, include little in the summary view, and be fast.  

#### RSS feed
It would be ideal to have RSS feeds for opportunities of both types and an overall feed.  Most things on the site should support RSS, it's still very handy.

## Contribution Credits:

SpaceBase Admins get to set the number of contribution credits required to do anything on the site.  So an entry in the admin console will be enabled to set the number of contribution credits required to make a post for 30 days.  The credits are not subtracted until the moment the opportunity is published the first time.

Contribution credits used by site-members get "burned" in a transaction with the opportunity board.  That is, the users contribution credits are debited, and no credits are added to any other account.  This is unlike projects, in which credits stay alive and are placed in control of the project owner they are granted to.
