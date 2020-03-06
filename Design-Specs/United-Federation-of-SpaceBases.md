<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [IDEA: The United Federation of SpaceBases (UFS)](#idea-the-united-federation-of-spacebases-ufs)
    - [Summary and Vision](#summary-and-vision)
    - [What are all the software bits and pieces](#what-are-all-the-software-bits-and-pieces)
    - [Modes of Co-Operation](#modes-of-co-operation)
        - [Unfederated:](#unfederated)
        - [Federated in Directives and Mission but not Software:](#federated-in-directives-and-mission-but-not-software)
        - [Co-Habitation:](#co-habitation)
    - [Discussion - Advantages and Disadvantages for us, and for the broader the Space Industry](#discussion-advantages-and-disadvantages-for-us-and-for-the-broader-the-space-industry)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


# IDEA: The United Federation of SpaceBases (UFS)

## Summary and Vision

The vision is that space industry organizations in many geographies use our software.

By using the same open-source platform, each Regional Space Community would contribute to the development of the platform, either by reporting bugs and providing feedback, or coding, or providing content, or other support. 

This speculative union of all Regional Space Communities that use the same software and work together to promote the advancement of the space industry is what I am going to call the UFS for now.

Over time, the platforms (SpaceBases) could become more and more federated allowing their users to:

* Search across all the SpaceBases. (making an international/planetary directory)
* Have a unified login so that they can move from one SpaceBase to another.
* Share a decentralized international calendar (and ultimately an interplanetary one).
* Share an international publication (a collection of blogs, like a medium publication - kind of a best of all spacebases thing).

See also: [The Mechanics of Federating SpaceBase Data](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/The-Mechanics-of-Federating-SpaceBase-Data)

But, on day one, we are simply allowing others to use a website just like ours.  We are making a copy that is not linked to their site.  We are collaborating with them, providing a service, and allowing them to build with us.  In some cases, we may even host them.

This is very similar to the TEDx or SU regional growth models.  Sometimes this works wonders, sometimes it doesn't.  We  need to work on this until we think we have a method that will be successful.

## What are all the software bits and pieces

This section is skippable if you are time constrained - you just need to know that on this page we will only talk about software and software hosting and not legal entities or law or economics or anything else like that.

SpaceBase, for the purposes of this discussion, **IS**:

* A configuration of Drupal version 8, with a bunch of HTML, CSS, and Javascript added.
* Some patches and custom modules that are not always merged in with the Drupal codebase, but that we will maintain and update as we have time with the drupal community.
* A configuration of Apache Solr and MySQL.
* An open-source  software project - it's good to remember that an open-source software project can have any number of participants contributing, using the software for different purposes.  A large community of participants in a project is a healthy outcome and makes a healthy project - a small one doesn't bust anything, but it is less useful for the users of the project as a whole.

SpaceBase, for the purposes of this discussion, **MAY EVENTUALLY INCLUDE**:

* A software-based voting system that is not part of Drupal
* A donation system that can trade financial support for internal tokens.
* A set of integrations allowing federated data sharing and logins.

SpaceBase, for the purposes of this discussion, **IS NOT**:

* SpaceBase Limited, a New Zealand LLC.  Right now just trying to talk about the software, how it's hosted, and how we work with other space communities and share data to the advantage of all. 

I'm not going to say that the UFS needs to be a thing right now.  But it could be.  You could see the need for an organization of some kind if we were to ever share financial value tokens, for instance.  

The UFS might be a set of smart contracts with no owner, and some signatories to agreements on IPFS - that's a very geeky discussion for another time.  Today, the UFS is just an idea - a way to talk about the group of people that we make agreements to work with and federate our platform with.

## Modes of Co-Operation

I'm just going to break down the world of people who we might collaborate with along a few axes.  This should prompt some discussion.  I'm not trying to say that these are fixed categories that we must put people into.  I'm trying to think this through and document those thoughts.

### Unfederated:

These are users of our open source SpaceBase software that will never really be part of the space industry.

They do not share our directives and mission.  They could be a group in another industry - artificial intelligence, perhaps.

Still, by participating in the open-source project, they are unfederated partners of the UFS.  We welcome them and collaborate with them through cooperation as any other open-source project would, through code and communication around that.  Almost no user of a complex piece of software has zero communication with the community around it.

Unfederated user groups rely on themselves and the community that has been built around the open-source project to do every thing they need to do.   We offer no promise and have no obligation to them, nor they to us.  But we'll probably help if we can, when we can - we do want to be good stewards of our project and engage people who might contribute.

### Federated in Directives and Mission but not Software:  

I was thinking that a lot of groups would like to cooperate, and maybe share data at some point, but would not want to use our software.  We have a mission, we have directives, and if others want to pledge to support those, then that's wonderful.  We should make a web page for them to be signatories of the UFS, or some such.  Those people are federated with us as brothers and sisters in our mission.

There is a very lightweight agreement here.  We all sign on, so that's our word.  We can organize further, and maybe do some governance around that, or not.

It is entirely possible that signatories of the UFS could share in the international calendar and international publication via API, or some other method.

### Co-Habitation:

These are groups that want us to spin up an instance of SpaceBase for them, which we will host and manage.  

We handle most things for these folks.  They are probably mostly drupal editors and we are co-admins.

Hosting is probably going to cost us 10  or 20 bucks a month per spacebase in the long run.  For the first co-habitant, we'll be free to prove it out and fix the bugs, at least for a while.  After that, it will be more like a co-op - we'll simply show them the invoice, ask them for their cut, and that's that - or maybe we'll establish dues of some kind, and vote on features to fund, etc.

These groups get all the features and support and bug fixes we get, when we get them.  They never have to think about DevOps or development or anything else if they don't want to.  It's a really good deal for them.

I think we should only co-habitate very, very selectively.  Groups that we want to work with and that we think are going to have an impact.  We would have to feel we enjoy working with them.  Of course, we'll have to reserve the right to give them a copy of their DB, kick them off, and tell them to spin up their own system.

If we really love a group, like the EHF, then we can spin up a spacebase for them, ask them to contribute what they can, and just call it even.

The agreement here is a business deal that needs to be signed and respected.

For Co-Habitants, they are signatories of the UFS, **AND**:

* We control software updates (it's all automated), backups, and part of the footer, and the help pages.  
* They agree to a certain level of quality and attribution.  The attribution is probably something in the footer with our logo, saying "THIS IS SPACEBASE CHICAGO - learn more about SpaceBase" or something like that, with a link to our site.
* They sign something saying they will behave and that we can kick them off and send them a zip file of their data if they don't.

Co-habitants (we could use a more spacey name for this) would be the first to experiment with us on features, such as the international calendar.

## Discussion - Advantages and Disadvantages for us, and for the broader the Space Industry

It's a really good deal for the world if we kick more communities into hyperdrive that would otherwise stagnate.  So it's good impact.

It's a really good deal for people who get to re-use our stuff or co-habitate with us.  It's  a huge time and money saver, for one thing.

But I think the biggest advantage might come when we really start putting our heads together with other organizations and create something like the UFS.  The international calendar and publication could be a network effect thing as well.

Downside is that we will have to take the lead and put this together.