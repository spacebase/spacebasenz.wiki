<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
- [Vision:](#vision)
- [Mechanism Ideas:](#mechanism-ideas)
    - [Federated Search:](#federated-search)
    - [Federated Blogs:](#federated-blogs)
    - [Federated Calendars:](#federated-calendars)
    - [Federated Login:](#federated-login)
    - [Federated Value Transfer](#federated-value-transfer)
- [About Orgs who are Federated with us but not using our drupal stuff](#about-orgs-who-are-federated-with-us-but-not-using-our-drupal-stuff)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Summary

See [[United Federation of SpaceBases]] for more background.

This page discusses how we might share data with other spacebases (instances of this software), who we would probably host.  We also would like to support organizations that don't use this software, in some cases, to do the same things.  That's a fun, fun part of this all, designing the protocols that enable that support.

It's mostly notes for now:

## Vision:

Users of any spacebase can:

***Required***

* Users can search across all Federated SpaceBases. (People, Orgs, Projects, Events, Blogs)
* Users have a unified login so that they can move from one SpaceBase to another.
* Users share a decentralized international calendar (and ultimately an interplanetary one).
* Users share an international publication (a collection of blogs, like a medium publication - kind of a best of all spacebases thing).

***Optional***

* SpaceBases can have value sharing agreements, converting one flavor of SpaceBase token to another.  This is more relevant if you have been working on the spacelaunch project.  Each spacebase has a funding mechanism available to it, and that mechanism can make site-wide spacebase tokens valuable.  If one spacebase wants to support another, it can offer conversion of it's tokens on a limited basis for the other spacebases tokens.

## Mechanism Ideas:

### Federated Search: 

Medium difficulty: This has been done with Apache Solr.  Searching across a number of spacebases should be possible just using the Apache Solr API, but it's not necessarily trivial.  

See: https://drupal.tv/external-video/2019-02-16/federated-search-drupal-solr-and-react

**Tricky bit**: We may want a rubric for data organization such that there is no duplication of org, person, blog, or event data across spacebases.  That way we can "roll up" a search across all spacebases without duplication, or with de-duplication possible.

For Example:

* An event calendar would hold in-person events for a region - you couldn't add events outside of that calendars region.  
* People would have a home spacebase.
* Orgs would have a home spacebase.
* Virtual events would be listed as such, and de-duped at the Federation level.  
* Blogs would need to be attributed to a person, who is at a home spacebase. 
* Projects would have a home spacebase.

There are a lot of tricky things to consider here, such as people or orgs moving from spacebase to spacebase to get the most bang for their buck in contribution.  "Warping" a person or another object to another home spacebase should be considered and discussed.

### Federated Blogs: 

The SpaceBase Publication.  Fairly easy.  It's hierarchical promotion from the org level straight up to the interplanetary level (we don't think we'll get beyone Sol in this lifetime, so that's an SEP).  We'll work out cross-posting to medium, etc. but that's a secondary, optional feature that can be turned on for any blog.  Decentralizing requires voting on each issue.  Centralizing requires voting only on the representatives.  So we'll go with hierarchical and voting on the representatives at first.  We suspect that publications are better edited by fewer people.

### Federated Calendars: 

Medium level but fun: This could be centralized at the spacebase level, but at the inter-spacebase level, it can be decentralized.  The international and interplanetary calendars could post event data via a protocol to a blockchain, and those calendars could be read back from that blockchain by an process on a periodic basis.

### Federated Login: 

HARD: this is probably a configuration of oauth, such that all spacebases respect the other spacebases login request, verifying only the server, and allowing only member-level privileges.  There is the namespace thing to resolve. Orgs and projects and users could have addresses at a specific spacebase, to differentiate, i.e. richbodo@nz.spacebase.co or richbodo@chicago.spacebase.co.

### Federated Value Transfer

HARD: There are just a lot of rules and regs to work out.  Blockchain tech does, in fact, make this kind of thing more easily automatable.  See also:

 [[Federated Markets]].

## About Orgs who are Federated with us but not using our drupal stuff

There are organizations that are stuck in their existing software platforms, and can't use our, more awesome, platform.  To federate with them, we have to expose APIs that allow those organizations to contribute and retrieve data from the rest of the Federation.  This is just a placeholder for this design discussion.








