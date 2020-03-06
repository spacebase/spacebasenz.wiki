<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status](#status)
- [MVP Summary](#mvp-summary)
- [Mockup](#mockup)
- [Feature Breakdown](#feature-breakdown)
    - [Summary block](#summary-block)
    - [Projects Section](#projects-section)
    - [Organization sections](#organization-sections)
    - [Content Section](#content-section)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Status

MVP sections reviewed and in development.

## MVP Summary

We would like to create a central page for reports that aggregates report data from the site.  

To make things easy for the MVP, we need a page layout and very little automation.  This will be used by the admin staff to publish their impact report, and can be expanded later.

## Mockup

This is the desktop mock - if we can make this somewhat reactive that's a plus:

![Report_WireFrame](uploads/27b469be5db72cc504efa8e9cf06fece/Report_WireFrame.png)

## Feature Breakdown

### Summary block

This is just a custom block that the spacebase team can drop html into.  

In the long run, we would like to have some automation in the summary block with numeric counts of projects, orgs, people, reports, and content, but for now we can just do that manually to make this quick.

### Projects Section

The SpaceBase team will pick zero to four projects to highlight, and a summary of those projects will be displayed in the projects section as in the mock.  Logo, Name, and links to the most recent two reports from each.  Some custom code will be required to allow the spacebase admins to pick projects rather than hand-code each highlighted project.

A small block to the right of the highlighted projects should be present to allow the SpaceBase team to manually create some summary data about project activity (probably we will screenshot a line chart from a spreadsheet showing project report activity growth over time, because that is easy.)

### Organization sections

This is almost the same as the Project section.  We want some highlighted orgs, and it would be nice implement something to make that easy.  As with the projects section, we can skip automation, and just create a block to the right of the highlighted projects that the spacebase team can use to manually drop in a statistical summary of the growth in our directory (number of orgs over time, most likely).

We mostly want this section so that we can highlight orgs whose profiles have had a lot of work go into them, which mimicks most other regional space industry reports.

### Content Section

Similar to the other two sections, we would like to be able to select content to highlight, and have the title and a thumbnail or snippet of the content (or just punt and drop an icon instead of thumbnail or snippet) appear in each of the highlighted content boxes.  We will hand code the stats box to the right of the highlighted content boxes (probably showing, again, the number of content of each type growing over time).

