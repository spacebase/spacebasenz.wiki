<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status](#status)
- [Summary](#summary)
- [MVP Summary](#mvp-summary)
- [Longer-term features summary - NOT MVP:](#longer-term-features-summary-not-mvp)
- [Major differences between Projects and Orgs](#major-differences-between-projects-and-orgs)
- [Minor differences between Projects and Orgs](#minor-differences-between-projects-and-orgs)
- [Project workflow:](#project-workflow)
    - [Creation and Definition:](#creation-and-definition)
    - [Backing in the MVP is the Needs section:](#backing-in-the-mvp-is-the-needs-section)
    - [Adding members and content](#adding-members-and-content)
    - [Reporting:](#reporting)
    - [All other project activity](#all-other-project-activity)
    - [Archival:](#archival)
- [Longer term features that are **not** in the MVP](#longer-term-features-that-are-not-in-the-mvp)
    - [Voting - NOT MVP:](#voting-not-mvp)
    - [Full Financial/Service Backing System - NOT MVP](#full-financialservice-backing-system-not-mvp)
    - [Full Reporting System - NOT MVP](#full-reporting-system-not-mvp)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Status

MVP spec

TODO (MVP):

* [ ] Review with Tom - make sure the vision and features are clear.
* [ ] Design session with Laura - ideate and decide on solutions that fit all this data into a project - the current wireframes are pretty weak.
* [ ] Probably come up with a better name for Affiliates.

## Summary

The purpose of a Project is to allow any site member to manage an impact project that SpaceBase the company, or our members, might be interested in enough to want to help implement.  Most of the features of Projects either make it easy for others to help the project succeed, or make it easy to measure success.

The big vision has two parts:

First, using a project, any site member can describe their impact project idea, add team members, ask for and obtain help, and report out on their work.

Second, we will be able to roll up all reports from every impact project on the site into a summary impact report.  In the long run, more than one spacebase (aka The Federation) could roll up their reports into a Federation Impact report.  

**The reason for reports:** Soon, we want to build a "reports" section of our website - this would searchable, potentially faceted by spacebase, by project, and any other way we want to slice the data.  This is consistent with our strategy of a decentralized infrastructure that works together on a global level, utilizing regional knowledge and expertise, and focusing on impact that is required locally.

## MVP Summary

* [ ] A site member can create a project, making themselves the project owner.  
* [ ] Project Owners must fill out their Project Profile, including text sections in the profile for "Mission", "Description" and "Success Metrics".  The entire profile is *required*.
* [ ] Projects have a section for "Affiliates" (which we might need to rename) - a set of links to other projects on the same spacebase.  For example, we would make a Challenge into a project, and we would make all the teams that are competing in the challenge into affiliate projects of the challenge project.
* [ ] Projects have a section for "Needs" which is a list of short text fields representing contributions the project requires.  This is the MVP version of the original "backing" feature.
* [ ] Projects can be archived by the owner or site admin, putting them in read-only mode.  Only site-admins can un-archive, but the owner can request un-archive, which sends email to the site-admin group.  So the project owner always sees an option to either archive or un-archive.
* [ ] Projects owners can write "Reports", which are effectively blog posts with an author/title/date and four rich text fields:
```
               * Impact Stories
               * Resources Obtained 
               * Impact Metrics
               * Additional Information
```
* [ ] Projects have members and member management 
* [ ] Projects have discussions 
* [ ] Projects have resources 

## Longer-term features summary - NOT MVP:

* [ ] Voting Works - Depends on completion of Contribution Credits - site members can vote for a project - transferring their contribution credits to the project, under the control of the project owner.  Project profiles display the contributions received to date. 
* [ ] Donations work - All CASH donations are deposited into SpaceBase Ltd.'s coinbase or stripe commerce account, and held there for totally manual distribution to the project owner. An email is triggered to spacebase staff any time a financial donation is made. SB staff talks to the parties involved and makes the transfer (first version).
* [ ] Restrictions on Voting and Donations - If a project owner does not issue a report at least monthly (or some other period we choose), then votings and financial donations are disabled until the owner issues a report. 
* [ ] "Sponsor logos" section - links that (optionally) include an image.
* [ ] Private projects - it is likely that people will want some private data features for projects (most likely discussions) - we are going to have to measure this need and weigh the cost benefit, but it looks like it's a desired feature.
* [ ] Quantified Metrics - we will want to create normalized metrics for a few things that projects can use to measure their progress - in defining them, we will leverage UN SDGs, and other standards for positive social and industry impact.

## Major differences between Projects and Orgs

As a content object, we have envisioned the Project as a special case of an Organization - it has all the same features plus a few new **major** ones.  Nt all of these are MVP features:

1. Reporting System - documenting impact, stories and metrics. (MVP)
1. Backing System - contribution asks, contribution tracking - financial and services. (Only a "needs" system in the MVP - see below)
1. Voting System - site members can vote with their contribution credits. (NOT MVP)
1. Archival System - the project owner or a site-admin can put the project in read-only mode. (MVP)
1. Affiliates - A list of projects that are affiliated with the project (in the case of the NZ Space/AeroSpace challenge, these can be projects that are competing teams in the challenge. (MVP)

## Minor differences between Projects and Orgs

* The Org "Members" Page changes its name to the Project "Team" Page.  This seems more common terminology for a project, and saves the overloaded namespace of "members" from further confusion.

* The Resources Page has *only* the following subtabs: About, Communication, File Sharing, Other.  The other resources tabs are org-related and will not be included in projects.

* The Project Creation page, unlike the Org Creation Page, has no Headquarters Location, Linkedin URL, or Map Address.  It does, however, have Mission, Description, and Success Metrics, which are new fields in the profile.  The mission is just a text box, the Success Metrics are lists of short, tweet-length or less text fields.

Here is a sample project profile mock for the MVP:

![MVP_Project_Profile](uploads/a479aeec7d9e03c66c06570f2709407e/MVP_Project_Profile.png)

Here is a sample project profile page mock - not MVP:

![Project_Profile_V2](uploads/96e0f69b723562589011ca2f45af5e8e/Project_Profile_V2.png)

## Project workflow:

### Creation and Definition: 

Any site member can create a project.  That site member is the one and only Project Owner.  The Project Owner is expected to fill out all required fields on the Project Profile page.

After creation, the Project is published.  Every other activity after creation may remain ongoing until the project is Archived.

As mentioned above, the elements of the Project profile that differ from the Org profile are the Mission, Description, and Success Metrics.  

Here is a sample mock of a Project Profile:

![Project_Creation_Form](uploads/b93466fc1c2cdd1c9b1a921d3287d8fc/Project_Creation_Form.png)

### Backing in the MVP is the Needs section: 

Initially, the backing feature is simply a list of project Needs that the owner manages - this is where they can list stuff they need to achieve their mission: financial, in-kind, team members, and services. 

Backing is envisioned as an ongoing thing - you can't fail to raise funds and get cancelled like crowdfunding sites (that's a weird and somewhat arbitrary artifact of the history of crowdfunding).

Long term we will make financial backing a legit way to gather financial resources - for the MVP no money changes hands - we just have that list of needs.

### Adding members and content

The Project Owner adds members to the project team - this UI and functionality should be copied over from Orgs.  

Discussions are copied straight over from Orgs - project team members can participate in threaded discussions there.  This is the only content that members create.

Resources are copied over from Orgs, with some minor differences (see above) and the Project Owner uses them to direct team members and visitors relevant sites on the web.

Affiliated projects are added by the project owner, to identify other projects that are related projects that are working together with this project to achieve the same impact goals.   

### Reporting: 

A tab/section will exist that will allow Owners to report on progress and impact.  This will allow supporters to analyze the projects in an informed way.  It's a bit of a meritocracy as far as we are concerned - a project with no reports/progress/activity won't get any backing from us. 

### All other project activity

99% of project activity will take place in the real world or on other sites - classrooms - labs - github - etc. - that is where people will implement things.  

### Archival:

Projects can be archived by the owner or a site admin.  This puts all features in read-only mode, and the project has the word "ARCHIVED" on it's profile with the date of archive.  Only a site-admin can un-archive a project.

## Longer term features that are **not** in the MVP

### Voting - NOT MVP:

**Depends on**: Contribution Credits

Site members who contribute to the site will have contribution credits that they can award to projects by Voting for the Project with as many of their contribution credits as they wish.

The SpaceBase staff will consider contribution credits when choosing which third party projects to support with our time and other resources.  ***In the future, as Contribution credits find more uses, a project owner may redeem them in exchange for things that will aid in the success of their project, like satellite services. That's important.***

### Full Financial/Service Backing System - NOT MVP

**Depends on:** Direct messaging, Payment account implementation, Legal disclaimers/review

The backing system allows project owners to make a list of requests for help in either service or cash/tokens:

* Service Backing
* Financial Backing

The primary UI would be implemented as a "Backing" tab on the Project page.  Progress bars for service and financial backing would be present on the profile page.

Project Owners can configure or change/cancel the backing requests on the backing page.  Anyone not the owner doesn't see config, but is instead presented with the list of requests, and given the ability to donate to the project.

Here is a sample mockup - pretty speculative:

![Project_Backing_Page_-_Page_1](/uploads/db2ae7fbd1b70208442e9cc37c97d45d/Project_Backing_Page_-_Page_1.png)

**TODO**: Long term we may want to require project owners to email our staff and all backers when deliverables change - you have to send the email with the old deliverables, new deliverables, and explanation before you can save them to the project profile.

We are different from other backing sites in that we are going to *require* some reporting, as **we** will be measured on our impact.  Therefore we will require a little bit more information than, say, kickstarter, when a project asks for resources.

The Service Backing MVP (looking for feedback on this) is a way to add a number of small requests.  A service request when viewed looks like:

* Short Description
* Outcomes (we don't want people asking for things with no clear deliverable.)
* Details (rich edit box)
* Offer button (allows someone to offer to help)

The offer button allows any site-member to leave a short message for the project owner regarding that service request. The messaging mechanics are TBD.  Messages could:

* Be emailed to the site-member as a daily digest
* Create a new discussion thread between the Project owner and the site-member
* Use a drupal-centric or external messaging system that is embeddable

That's the idea behind Service Backing.  We're lacking the messaging design, here, and that should spark some design discussion, perhaps about member-member messaging.  

Importantly, we have not researched the "right" way to do financial backing.  It is very likely that SpaceBase Ltd. in NZ will need to create a [Stripe](https://stripe.com/docs) or [Coinbase Commerce](https://commerce.coinbase.com/) account, pool donations, and distribute them to project owners.  This will have to be a completely manual process on the back-end.

Financial requests have:

* Amount requested
* Deliverable/outcome

Note: this requires us to have the project owner agree to some legal stuff first, so when this is implemented, we need to make sure we have a "Project Owner T&C" page that is agreed to by the owner upon project creation - not a killer - we can turn that around in a week or less.

The work still to do here for the MVP is to probe the APIs (or just ask support) at stripe and coinbase and discover whether we can track donations - that's going to be needed for the progress bars, which is an analog for our site's impact work on this project in this first iteration.

A more advanced system requires us to build out economic business logic on the backend.  That's not MVP stuff.

### Full Reporting System - NOT MVP

**Depends on**: Reporting section of the spacebase where all project reports roll up.

Our goal is very different from getting project owners to blog.  We are trying to get project owners to analyze their activity and the impact they are having in the world.  This is something that all impact orgs struggle with.

As discussed above, the MVP of the reporting system is a single tab on the Project called "Reports".  We envision that we may ultimately expand the Reports to include structured data and numeric fields in their reports by section: 

* Resources obtained - automatically filled out
* Impact Metrics - include optional UN SDG metrics and others
* Impact Stories - stays blog-like

In the MVP, where we don't have a full financial/services backing system, we would simply allow the user to fill all that in themselves - free form.  This would all be very fast and loose and each section would be like part of a blog post.

When we have a full-featured backing system the financial resources obtained could be filled out automatically - Resources would be filled in with the deliverables/outcomes they were collected to achieve.

When we attempt to collect impact metrics as structured, numeric data: A metric probably has a title, and a quantity, and an optional unit type. i.e. "Number of kids taught to build a rocket." - "30" - "Kids taught".  Or, "Number of challenge applications completed" - "20" - "Applications".  Homogenizing that kind of data across projects is nigh impossible, but we think we can do something reasonable when we have a few third party projects under our belt.

Finally, there is the "auditing" of these reports that needs to take place in the very long term.  This is something that Kiva.org solved with the Kiva Fellows program, a very successful financial auditing system - we may have to start our own, if we ever get that big.



