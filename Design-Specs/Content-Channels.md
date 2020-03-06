<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
- [Summary](#summary)

    - [Summary](#summary)
    - [Content that will be added](#content-that-will-be-added)
    - [Common features of Sitewide content channels](#common-features-of-sitewide-content-channels)
- [Differentiating features of content types](#differentiating-features-of-content-types)
    - [News](#news)
    - [Blogs](#blogs)
    - [Video](#video)
    - [Events](#events)
- [Organizations and People as Content types](#organizations-and-people-as-content-types)
- [Q and A](#q-and-a)
    - [Legality](#legality)
    - [Backlinks and SEO](#backlinks-and-seo)
    - [Incentives - credit for contrib](#incentives-credit-for-contrib)
    - [Incentives - voting and project support](#incentives-voting-and-project-support)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Summary

This document describes our implementation strategy with regards to content collaboration.

The impetus for this particular feature set is:

* SEO - raising the profile of our site by creating permanent URLs for valuable, searchable content.
* Member engagement - users who make the site more valuable get rewarded.

If we handle each content type in a similar way, then we will have a consistent user experience, and a somewhat shared codebase between the features.

We're calling the code and pages that manage each content type a "content channel" for now.  We have content for the following channels today:

* Blogs - cross-posts to medium.com
* Events - cross posts to facebook.com
* News - cross posts to facebook.com
* Video - cross posts to youtube.com

Note: Those are currently Rich's best guesses at what we should cross post to where.  Those don't have to be the only places we cross post to.  Twitter and linkedin can get a blurb about pretty much every new content item as well, if we think it's appropriate.

This dovetails nicely into our international publication ambitions - we can have an international channel for the federation in each category.

### Content that will be added

We will have a regular stream of content being added to this site.  We should expect content to be added daily by us and by others.

As of this writing, we (spacebase staff) also have a backlog of content that we will be adding to the site on our own (50 videos, a lot of news items).

We believe that all of this content should be cross-posted to other sites, at least at first, with a link back to our site, to generate traffic and engagement.

### Common features of Sitewide content channels

We are looking forward to having a consistent experience for users who post content, and for editors who evaluate it and cross-post it.  We think it might be useful to have some light automation built for cross-posting as well, although that feature hasn't been defined well enough to exit the idea stage.

Here's a table with the current status and feature set that we think we want:


| **Channel** | **Admin can publish** | **Members can submit** | **Admin can cross post manually** | **Admin notified** | **Searchable on spacebase** | **Credit for Contrib** | **Automation in cross posting** | **RSS** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| Blogs  | x | x | x |   |   |   |||
| Events | x | x | x |   |   |   |||
| Videos | |   |   |   |   |   |||
| News  | |   |   |   |   |   |||


And a definition of each of those common features:

| Feature | Definition | 
| --- | --- |
| **Admin can publish** | The D8 form that allows admins to CRUD/publish works | 
| **Members can submit** | The UI that allows members to CRUD but not publish works | 
| **Admin can cross post manually** | The admin can export content in a way that makes it easy to cross-post to a site with higher SEO |  
| **Admin notified** | Admins and Editors of spacebase.co get a daily report if they have things to do, including moderating content |   
| **Searchable on spacebase** | On spacebase.co, this content type is searchable on both sitewide search and on it's own faceted search page, or equivalent | 
| **Credit for Contrib** | The user who contributed the content has links to his contributions on his user profile and gets a preset amount of spacebase tokens for his contributions, determined by the site admin. |  
| **Automation in cross posting** | Rather than manually copy the content and meta-data over, an approval process in D8 triggers an API integration to copy the content over to the cross-posting site automatically |  
| **RSS** | An RSS feed exists for this content type |  

## Differentiating features of content types

There is some research to do on cross-posting to external sites, and, ultimately, probably some coding to do to support that.   Each cross-post workflow may end up being handled slightly differently.  All will be handled manually before they are automated at all.

### News

News is the extremely brief stuff that you see on our facebook feed.  The content itself is a link and a blurb and maybe an image or video.

100% of a news items content, except perhaps some external embeds, is posted on our site first, then cross posted to facebook.

I haven't even looked to see if there is metadata that facebook requires to create a feed post.  We will obviously have to include all the facebook required fields in our requirements for creating a news post.  

Feature spec in progress here: [News](https://github.com/spacebase/spacebasenz/wikis/News)

### Blogs

Blogs are cross posted to our medium publication.  They are 100 hosted on our platform, and 100% copied to the medium publication.

A medium publication has sections.  We should have sections on our site as well.  We would do well to have our cross-posting automation create the sections that are needed to post to medium.  

Blogs are live on the site today but no content has been added, so the page is blank.  We are waiting to get our first post out.  It will go live here: http://spacebase.co/blog

### Video

Video is an oddball content type.  Videos get posted to youtube, vimeo, or wherever first.  After that, the embed code and metadata (title/description) are supplied to spacebase.co.  So the workflow is different from other content types, here.  We simply publish or not - we are the secondary site and there is no subsequent cross-post.

We have a youtube channel today, and it has playlists and a few other bits of metadata.  That's our highest priority content today.  The video content world is highly fragmented, however, and we will want to support more than just youtube in the long run.  

It would be useful to have our own tag system for this feature at some point, allowing users to use or create tags.  Mimicing playlists or other tags on our Youtube channel may not work for contributors, who we hope to be our biggest content sources.  The reasoning here is that we are in a highly specialized industry vertical that youtube probably doesn't have tags for.

[Feature spec in progress here](https://github.com/spacebase/spacebasenz/wikis/Video)

### Events

These are an oddball content type, too.  All content is created on our site.  There is no easy way to create content on an external calendar and import it - in a user friendly way.

Export of individual events and calendars, however, is necessary.  Users should be able to subscribe to spacebase.co calendars with their google calendar, or, users should be able to add a single event to their google calendar.

There is no cross-posting of this content type.

[Events are live on the site today](http://spacebase.co/events/month)

## Organizations and People as Content types

Organizations and people are content types only in terms of search.  They really don't match up well with other content types.

Incentives still exist for members to add organizations and invite people to the site, but calculating those are less simple than other content types.  We might, for instance only provide tokens for inviting users after the invitee has created a profile.

[Organizations](http://spacebase.co/search/organizations) and [People](http://spacebase.co/search/people) are live on the site today.

## Q and A

I don't see any blockers, but there are some justifiable questions about all this:

### Legality

Our site content is 100% CC-SA-BY-4 right now, and copyright it's authors.  What do the sites we want to cross-post to think about this?

Youtube encourages this: https://support.google.com/youtube/answer/2797468?hl=en

It is legal to do this on Facebook: https://meta.wikimedia.org/wiki/Legal/CC_BY-SA_on_Facebook

It is encouraged to do this on Medium.com: https://blog.medium.com/explicit-post-licensing-3aa1df783f8d

### Backlinks and SEO

We have not looked into how much can be done to get the SEO gains we want.  We know we can get some backlinks in the channels on youtube, facebook, etc.  In some content we can get links in the description.  However, we don't know if we can do more - add bumpers to submitted videos, etc.

### Incentives - credit for contrib

We will want to add a section to user profiles to highlight contributions that users have made to spacebase.co content.  Anon visits their profile and can tab over to a contribution section, and see the history of public contributions of that user.

We're not going to expose token accounting right away.  No implementation need be done on this until other features of Content Channels are complete.

On day 1, this is an internal mechanism.  We will come up with algorithms for calculating contribution value based on user activity, which we have a handle on.  We will make those algorithms public, calculate the contribution value generated by each user, and award tokens accordingly.  All of this will be triple-entry accounted on the blockchain via D8 blockchain integrations.

The first uses for spacebase tokens will probably be voting on projects and the opportunity board.  These things have non-zero value so it's important to make the token awarding algorithms fair and deterministic.

### Incentives - voting and project support

I mentioned incentives so it's only fair that I add context.  I'll pull this later as it's only here to add context for you to voting and projects until the token economy paper and explainer are published.

The order of operations for project support, in case you are interested, is:

SpaceBase token holders:

1. make contributions to the site
1. get credit as spacebase tokens
1. vote on project support or use the opportunity board with their tokens

SpaceBase Staff:

1. spacebase.co gets donations and revenue in
1. we evaluate direction of spacebase token holders
1. we choose to support impact projects on our site with expertise and/or financial support (many of which are probably in the idea stage) 

It's not more complex than that in the first implementation.
















