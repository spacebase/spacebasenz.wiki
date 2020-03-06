<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status](#status)
- [Related Issues](#related-issues)
- [Summary](#summary)
- [MVP](#mvp)
    - [User profile UI](#user-profile-ui)
    - [Trackable Contributions](#trackable-contributions)
        - [Public v. Private information](#public-v-private-information)
    - [Forward looking](#forward-looking)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Status

V1 - Reviewed by Rich, Tom, Em, Eric. Stephen

## Related Issues

[303 - Contribution Credits Export View](https://github.com/spacebase/spacebasenz/issues/303)

[298- Contribution Credits on User Profiles](https://github.com/spacebase/spacebasenz/issues/298)

## Summary

1. Contributions of content by a site-member should be listed on that site-members profile.
1. Allow admins to set the value of contribution credits by type i.e. "contribution types": {"profile fully complete": 5, "video post": 7, "blog post": 1, "news post": 37, "calendar event post": 12}.
1. Allow an external python process to retrieve a json list of contributions by user, including the value of each contribution at the time it was earned. (probably means creating a view that generates the json list) 

Practically, this allows us to do the following:

First, the links on users profiles help others find things that a user has produced on spacebase.co (read their blog posts, watch their videos, etc.)

Second, tracking contributions allows the SpaceBase to reward contributors.  We intend to allow admins to determine the value added to the SpaceBase for each contribution type.  A blog post might be 5 points, for instance, once approved by the admins.  The simplest rewards might be superpowers on spacebase.co, such as the ability to post to an opportunity board, or to create a project.  A post to the opportunity board might cost 5 points, creating a project 10 points, for example.  Those are just examples - we are creating a general capability that we know in advance we will need to tune as we gain experience.

Third, exposing a json list of contribution credits and exposing the admin-set contribution credit values will allow us to integrate with external systems.  We intend to allow industry and government to encourage impact by rewarding specific contributions on regional spacebases through an external system called SpaceLaunch.

In later iterations, this Contribution Credits feature will allow us to:

1) Show the user a score for all their contribution credits.
1) Add badges for contribution levels to profiles.
1) Gift contribution credits to impact projects - this is a way to "vote" support for the owner of the impact project, and to provide them with resources.

## MVP

For the MVP, we need the following basic functionality:

* [ ] All content contributions show up on the users public profile as links (probably paginated - see mocks and content contribution types below).  This is issue #298 .
* [ ] A view is created and documented that returns the contribution credit log for all users - this is enough for us to create a report on contributions, and a credit level for all site members, and to demonstrate our integration with other systems.

### User profile UI

Leaving room for design creativity, it's clear that we will need to create space on user profiles for contributions.  Reworking user profiles may be in order.  We need a section for contributions.  We could probably follow the UI pattern of orgs and have a small block for contributions on the user profile page, then have a tabbed section of user profiles.

One way to mock this is to change to the org-style cards and tabs:
(Stephen opinion: Rich, you have a short name... badges above or below name)

![Contribution_Credits_Public_-_Page_1](/uploads/674f25ee779abbf49fa3a8c82346507c/Contribution_Credits_Public_-_Page_1.png)

### Trackable Contributions

There are two types of contribution credits that need to be tracked on user profiles and awarded credit in the MVP:

1) Any content created by users and published by admins: Events, Blogs, Videos, and News.

2) Filling out a user profile completely is a contribution.

Additionally, we envision these other contribution credits (not MVP):

3) Taking over an organization if you are the rightful owner gives you some credits.

4) If a site member invites a non-member and that person joins and completes their profile, that deserves some credit.

5) Donating to a project in FIAT or crypto should give you NZD normalized credits.

6) Fully filling out an impact project profile as the owner deserves credit, as does writing a complete progress report.

We should implement items 1 and 2 in the MVP.

We have a spreadsheet going on this to identify the number of contribution credits to award for each incentivizable behavior, and the limits at which badges are unlocked (basically no work has been done on this, yet):

https://docs.google.com/spreadsheets/d/1jUtNo9H5aFblbLVxlJylDhOaxmucXSQSQc5HuF5jSFU/edit#gid=0

#### Public v. Private information

**Private data:**

Private data to the member who owns the profile page being viewed would include the numeric breakdown of contribution credits (on a per contribution basis), the total number of credits available, and the number of credits earned all time.

**Public data:**

Public data only includes the list of contributions on a per-user basis.

**Not MVP**: This feature would work well with badges for all-time contribution levels, and perhaps contributions levels of certain types or during certain periods.  For instance, we could add:

* Top Contributor all-time
* Top Contributor in a certain content type
* Top Contributor today, this month, this year

That could be public info and give some status to the contributors, or could be used as a gating factor for certain powers on the platform.

Anyone should be able to see badges.

### Forward looking

All content, and all meaningful value transfer, including contribution awards, are going to be pegged to a blockchain.  A daily hash of our internal db backup will as well.

We will need an internal API or process that can queue up transactions for pegging to a blockchain.  They can be dailies at first.





