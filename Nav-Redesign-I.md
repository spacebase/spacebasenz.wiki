<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
- [Discussion](#discussion)
    - [History and problem](#history-and-problem)
    - [Potential solutions.](#potential-solutions)
        - [Text dropdowns](#text-dropdowns)
        - [Condensing hamburger](#condensing-hamburger)
        - [Second menu bar](#second-menu-bar)
        - [Slider](#slider)
        - [Help/tour](#helptour)
- [Current thinking](#current-thinking)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Summary

This is pretty early and raw, but we are talking about nav mods, here.

Initiated largely by n=1 observations of our content marketing expert Megan, we are discussing nav redesign for spacebase.co with the primary goal of making the high-level content objects and features more obvious to new users.

## Discussion 

### History and problem

Mike and Rich initially had all of the high level content objects listed in the top nav.  That was, we felt, optimal, and we kept it for a number of revs.  

However, on mobile a lot of text in a line does not work, and we are approaching the 50 plus character mark for minimally describing our stuff: "blogs news people organizations videos events projects"

So Mike and I played with that a bit, and decided that we would use the grid menu pattern ala google.com or linkedin.com.  (you may have to at look at sites mentioned to get these explanations).

The advantage of that is that it works really nicely on mobile-first apps, and people who have used the site more than once know what's there and go right for the grid.  The disadvantage is that if you just look at the site and do not click on any nav items, you don't know what content types and features are there, as with google/linkedin.

Ideally, users would know at a glance what every feature and content type is on the site, why they should use them, and would be exactly one click away from any one of them.  From a nav perspective this is possible, but the nav would be pretty massive.

### Potential solutions.

*(Annotating these as discussion progresses)*

#### Text dropdowns

This used to be the pattern of sites like Telsa.com, nested text dropdown menus.  This is old school, still hides the content from new users, but gives clues as to content categories - the hope being that the user is more likely to click on one of the text dropdowns than the grid menu.

This makes things fit. The challenge here is to create categories.

#### Condensing hamburger

The current tesla.com site pulls the top few sections out of the hamburger into the top bar as text items, and leaves the less interesting items in the hamburger menu all the time.

When you condense the page, it is responsive.  The text for highlighted section links get queued into the top of the hamburger list, pushing the rest of the items down, and the user is left with a hamburger on mobile.

#### Second menu bar 

Apple puts section items in the top menu in text form as categories (mac, iphone, etc).  When you click on an individual category, you get a 

#### Slider

We can make the slider at the top of the home page NOT slide automatically, and put info/links/buttons/image-map of the top level content features on the first slide.

#### Help/tour

When new users sign up, they can be taken to a page that shows them all the high level sections of the site want them to be familiar with.

## Current thinking

After Em, Eric, Rich, Mike discussed this on 9/27/18, we decided that we like both tesla and apples current designs - they are responsive and that is practical for us.  

We're going to get rid of the grid menu for now, and add some text links to the nav, crushing the search box down to an expanding magnifier icon.

Rich, Em, and Eric are tasked with:

1) Choosing between the "text dropdown", "second menu bar" or "condensing hamburger" UX mechanisms.

2a) Defining categories (if we choose "text dropdown" or "second menu bar") with the sub-items for each category.

2b) Defining the highlighted sections of the site if we are going with the "condensing hamburger" method.

3) Giving Mike a spec.

