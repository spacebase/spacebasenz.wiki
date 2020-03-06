<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About this page](#about-this-page)
- [Front Page](#front-page)
- [Controls](#controls)
    - [Hamburger Menu](#hamburger-menu)
    - [Grid Menu](#grid-menu)
    - [User Menu](#user-menu)
    - [Search Box and Facets](#search-box-and-facets)
    - [Logo - Home](#logo-home)
- [Icon Meaning and Behavior Conventions](#icon-meaning-and-behavior-conventions)
    - [Eyeglass](#eyeglass)
    - [X](#x)
    - [Check Mark](#check-mark)
    - [Pin](#pin)
    - [Star](#star)
    - [Plus](#plus)
    - [Trash can](#trash-can)
    - [Pencil](#pencil)
    - [Sheild](#sheild)
- [Icon Placement Conventions](#icon-placement-conventions)
    - [Owner CRUD - pencil and trash](#owner-crud-pencil-and-trash)
    - [Badges - sheild, etc.](#badges-sheild-etc)
    - [Highlights - Pins and Stars](#highlights-pins-and-stars)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## About this page


These standards add UI/UX consistency across the site.  This page needs to be updated when we change these standards, which will happen after each UI/UX redesign.

## Front Page

On the front page we have a slider at the top that gets the following:

Slides are our place to highlight:

1. New features of SpaceBase.co
1. New partnerships or impact programs
1. Our Mission, or any other important "about"-like info that we think needs to be there to keep the bounce rate to a minimum.

We have a map representation of all of our faceted geo data as well, so that users can nav to find org and event locations near them.

There are a number of other less important drupal "blocks" on the front page, and the standard nav controls as listed in "controls" below.

## Controls

This site always has three control sets and search in the header.

### Hamburger Menu

Contains links to important static pages the user might need to nav to - for convenience.

This is always in the upper right hand corner of the screen.

### Grid Menu

Contains icons linking out to major content objects.

The grid menu is always in the upper right corner of the screen between the hamburger and the user Menu.  

### User Menu

Contains profile/logout links and other user specific links.

This is always in the upper right hand corner of the screen to the left of the Grid Menu.

### Search Box and Facets

Search boxes are context sensitive and have placeholder text inside the search box, before anything is typed by the user, indicating the context ( context will either be "site search" or the name of a major content object.)

On the home page, the Search box is always in the upper left corner of the screen to the right of the Logo, and is always a "site search", which searches all major content objects that are currently indexed.

On major content item pages (events, people, orgs, etc.) facets are listed below the search box on the left hand side of the screen.

### Logo - Home

The SpaceBase logo is always in the upper left hand corner 

## Icon Meaning and Behavior Conventions

### Eyeglass

The Eyeglass always means **search**.  It is either embedded in the left side of an edit box, or expands into a usable search UI when clicked upon that includes an edit box.

### X

X always means **cancel** or **reject**.  It never means anything else.

Cancel: X in the corner of a dialog means cancel.  Cancelling a dialog cancels any further action of the dialog and makes it disappear.  

Reject: When space is tight, X may be used in lieu of the trash can to indicate that a request should be rejected.  So far we only use this in the member management dialog.

### Check Mark

The Check Mark always means **Accepted**.  So far we only use this in the member management dialog.

### Pin

Pins should always be used where data elements require pinned ordering.

**A pin fixes data to the top of a default-ordered results list**.  When the data is in default order, pinned items are always listed before unpinned items.  Search results can show pinned items in their natural recurring spot in sort order.

### Star

We should never use stars if there is a more precise way for users to express themselves.  Consider eliminating stars entirely from the site.

* A star is an element used to decorate data. 
* A star means **IMPORTANT** and nothing else.  
* A star does not mean that the order of elements should be changed, or that any other site behavior is required.

When you star a resource, or a discussion, or any other data item on the website, it indicates that the element you added a star to should be viewed as more important than any other element without a star.

This is somewhat useful for reminding YOURSELF of what is important.  It is somewhat useful in reminding other people of what you consider important, but in practice, it rarely works to deliver any kind of accurate meaning.

### Plus

Plus always means **add or create a new data item**.

### Trash can

Trash can always means **remove a data item**.

### Pencil

Pencil always means **edit a data item**.

### Sheild

Sheilds decorating user avatars indicate rank/responsibility. Right now these only show up in org member lists.

We have the following ranks on the site that can(but do not always have to) be indicated by sheild icons on user avatars:

* "Org Owner" - Gold Sheild
* "Org Admin" - Silver Sheild

## Icon Placement Conventions

### Owner CRUD - pencil and trash

Edit and Delete are usually in the upper right of a data element in a grid view, to the right of an element in list view.

### Badges - sheild, etc.

Badges such as the "owner sheild" go to the left of the data element in list view, to the lower left of an element in grid view.  Badges are normally only for people and groups of people.

### Highlights - Pins and Stars

Pins and stars go to the left of a data element.  These are for data-elements-that-are-not people or groups of people.






