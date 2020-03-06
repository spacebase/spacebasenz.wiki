<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
- [Mappable Content](#mappable-content)
    - [Organizations](#organizations)
    - [Events](#events)
- [Map Navigation Challenges](#map-navigation-challenges)
    - [Embedded Maps](#embedded-maps)
    - [Full-page Maps](#full-page-maps)
    - [Map Content Filters and Analytics](#map-content-filters-and-analytics)
- [Map Navigation Solutions](#map-navigation-solutions)
    - [Add a "full-page" mode to the embedded maps](#add-a-full-page-mode-to-the-embedded-maps)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Summary

Our plan is as follows:

We will develop ways to use maps, as needed, to make discovery of regional content easy for our users.  (Content like Orgs and Events near them)

Today, we have only one map.  That has been implemented on the front page as of this writing.  The size of that map is full width, and a small portion of the page height - it's an "embedded" map.

## Mappable Content

Orgs, People, and Events can all have locations associated with them, so those are the candidates for maps.  

Right now it's just Orgs and Events.

There may be a future world in which "spacebases" have locations, and I think that's a good idea.  We're not in that future world at the time of this writing.  Mapping people can be a little creepy so we will probably never do that.

All content gets clustered via leaflet clustering, and clusters appear with numeric indicators of the number of items in that cluster.  That's pretty standard stuff.  Clicking on a pin pops up an info bubble about the content, allowing the user to traverse to that content on the page.

### Organizations

We almost always have full addresses for these.  We only map orgs with full addresses.

### Events

We sometimes have full addresses for these.  Sometimes we have no address (virtual events).  We only map events with full addresses.

## Map Navigation Challenges

### Embedded Maps

Embedded maps add visual interest and functionality to otherwise plain pages, but they come with a number of UX challenges.  The remaining challenges as of this writing are:

1) Scrolling trap - maps trap scrolling, so if you have a map embedded in the middle of a page at full width, you can't easily scroll past it.  The workaround for this (in place) is to require a keypress to trap scrolling for the map.  It's a fairly complicated solution that works to some extent, but it's not a 100% solution.

2) Info bubbles get hidden - when you click on a pin, you are trying to navigate to a content page or at least see some content in the info bubble.  The problem we encounter with this is that info bubbles sometimes get cut off by the top of the map and by any overlays on the map, making it impossible to read/click on them.  We don't have a good solution for this, yet.

### Full-page Maps

Full page maps **do not** generally suffer from the same UX problems embedded maps suffer from (see above).  By definition they can't be embedded along with other info.

### Map Content Filters and Analytics

We have a sidebar on the right hand side of the map showing:

**Organizations** - show an industry segment pie chart in the map region, clicking on industry segment pie slice selects only those orgs - the other orgs not in that industry segment do not show on the map.

**Events** - show the events visible in map the	region that are	upcoming by next event start time.

## Map Navigation Solutions

### Add a "full-page" mode to the embedded maps

The idea we had here is to implement the full-page map first on it's own page.  Mike Hoffman basically did this and we just need to give it a URL.

So, the plan is:

1) Get Mikes full-page-map branch working with the current search system.  Mike can help.  Or, xequals can fully re-implement it.

2) Put a static image of map nav on the front page, with the same descriptive text we have today.  The static image should hyperlink to the full page map.  It should look a bit better than this:

![Screen_Shot_2018-12-11_at_9.51.13_AM](uploads/c570cd7a9a01bb2b102a6d25f2c95a2b/Screen_Shot_2018-12-11_at_9.51.13_AM.png)



