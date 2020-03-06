<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Manual Regression Test of SpaceBase](#manual-regression-test-of-spacebase)
    - [Basics](#basics)
        - [Setting up to test](#setting-up-to-test)
        - [Nav](#nav)
        - [Basic Search, Feedback, Wiki, Events](#basic-search-feedback-wiki-events)
        - [Users and Orgs](#users-and-orgs)
    - [Advanced Search and Map functions](#advanced-search-and-map-functions)
    - [Events Calendar](#events-calendar)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Manual Regression Test of SpaceBase

This is a basic regression test template to help you test the basic functions and data access logic of spacebase.co.  

See [this document](https://github.com/spacebase/spacebasenz/wikis/ACLs%20by%20user%20type) to understand how data should be accessed on the site.

### Basics

#### Setting up to test

**IFF** you want to log this regression test in gitlab:

- [ ] Copy this list into a new gitlab issue
- [ ] Give the issue the label "Regression Test" and describe what you are testing in the issue title something like so: "QA of PROD on DDMMYY" or similar, to tell people what was tested.  It will probably be either prod or dev.

#### Nav

 - [ ] Scroll through the pager - each page traverses and the buttons work on each page
 - [ ] Drop down the grid - the icons make sense and traverse to the pages they should
 - [ ] Open the hamburger - the links work 
 - [ ] No dead links in the footer

#### Basic Search, Feedback, Wiki, Events

- [ ] Search for users you know exist and navigate to their profile pages, make sure they look o.k.
- [ ] Search for orgs you know exist and navigate to their profile pages, make sure they look o.k.
- [ ] Fill out a feedback form and send it off.  Mail should be rcvd at feedback@spacebase.co

#### Users and Orgs

- [ ] In browser 1, login as the spacebase admin
- [ ] In browser 2, create a new user A by hitting the Join button
- [ ] In browser 3, create a new user B by hitting the Join buttton
- [ ] User A creates a new org X
- [ ] User A creates a new discussion in org X, a resource in each category, and edits the org metadata.
- [ ] User A invites one or more people by email address.
- [ ] User B joins org X, can see the member list, and replies to discussion post, creates a new one.
- [ ] User B can click on the resources, and the members.  He can't edit anything he shouldn't be able to.  He can't pin his posts.  Pinned posts stay at the top.
- [ ] User A and B can see but not edit one anothers profiles.
- [ ] All Org nav links work for user A.
- [ ] Logout User B to free up that browser.
- [ ] Anonymous user can view but not participate in the discussions on org X.
- [ ] Anonymous user cannot see org members, or anything he isn't supposed to, but is prompted to join spacebase to do anything he can't do but could as a member.
- [ ] All org nav links work for anon user.
- [ ] As the org owner, you should be able to edit the membership role of any member of org X.
- [ ] As the org owner, you should be able to remove the members of org X.

### Advanced Search and Map functions

**Substring search works:**

- [ ] Searching for "dan" brings up all people with the first name "daniel"
- [ ] Searching for "base" in only the org name fields ("name" checked and "description" not checked) brings up the org spacebase somewhere in the results list, along with any org that has the substring "base" in name field.  No orgs with the word base in the description are returned in the results list unless they have the string "base" in their name.

**Search by title and description:**

- [ ] Searching for "base" with Description_Search:on returns organizations with the substring "base" in the title or description.  This should be a superset of the string search for "name" as lots of orgs have the string "space" in the description.

**Search by organization name and city:**

- [ ] Searching for organization string "SpaceBase" in City:Wellington returns SpaceBase LLC in wellington only.
- [ ] Searching for all organizations in City:Wellington, returns all orgs in that city, and not orgs not in that city.

**Search orgs by industry segment:**

- [ ] Searching for all organizations with Industry_Segment:Academia returns all orgs with that industry segment in the country.
- [ ] Searching or all organizations with Industry_Segment:Academia, City:Wellington, and string "space" in the title with Description_Search:off returns only our fixture (unless spacebase has segment academia, but I think that's not the case.

**Anon should be able to find an org by navigating on the map**

- [ ] Click on the map on the front page.  Look for an organization in a major city, narrow down and select the org.  Then traverse to it's organization page.

**Anon should be able able to find orgs in industry segments on the map**

- [ ] While in the map, click on a segment of the industry segment pie chart.  You should see the number of organizations in view reduce to the number in that segment.

### Events Calendar

- [ ] Log into two browsers 
  - In browser 1, login as the spacebase admin
  - In browser 2, login as user A, an Org-admin

**As an anonymous visitor, I should be able to browse the events calendar in all modes**

- [ ] Try the calendar in day/week/month/year mode to make sure it works and events are present. Click through one event to it's event page.

**As a site member, I should be able to suggest an event**

- [ ] Click on the suggest event buttton on the upper right in the calendar, fill out the event fields (make the event occur in the near future for convenience) and submit.

**As Admin, I should be notified when an event is suggested**

- [ ] An email should go out to all-editor-mail@spacebase.co 

**As Admin, I should be able to publish a suggested event**

- [ ] Log into the admin console, click on content, look at new events, the event just created should be there.  Click publish. 

**Published events should should show up on the event calendar for anon**

- [ ] The event just created should show up on the event calendar at the time and date on the form.




