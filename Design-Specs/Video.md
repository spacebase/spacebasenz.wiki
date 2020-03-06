<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
    - [Content today](#content-today)
    - [Content going forward](#content-going-forward)
- [Design requirements](#design-requirements)
- [Publishing process](#publishing-process)
- [Challenges](#challenges)
- [See also](#see-also)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Summary

We are building a page with video content on spacebase.co.  We will not host raw video, but we will host metadata, links and embeds.  The page will probably be a very basic grid of videos with search capability.

This is an early spec that we are running fast and loose with.

### Content today

Spacebase Limited currently has a youtube channel: https://www.youtube.com/channel/UCU7P6XYXBtQxgUXNwqlnXTg

We have been posting videos in standard youtube categories with standard youtube licenses.  

There are currently about 50 videos posted.

### Content going forward

On our video page: 

1. We will post videos from our impact work and lectures, as well as explainers about spacebase - our forward looking plans, how to become a member, and our original work in tech, etc.
1. We will also encourage members of spacebase.co to add videos to our site, and we will publish them as we deem appropriate.
1. We will ultimately (not on day 1) want to support other video hosting sites than youtube (vimeo, etc.) as our users may host video on sites other than youtube.

## Design requirements

**Browse**: Videos need to be browseable on mobile and desktop.  Pagination is probably in order.  Sorting is a good idea, although a lot of that might not  be easy on day 1.

**Play**: Video embeds should be playable without leaving spacebase.co

**Submit**: Users can submit videos to the site.  They cannot publish.  Editors and Admins can publish or deny.

**Search**: Users can search for videos with strings in metadata (title, description, metadata, category, submitter, date).

## Publishing process

1. Video posted to youtube
1. Add video button clicked on spacebase.co
1. Form filled out with youtube video link, metadata (title, description, category), then submitted 
1. If submitted by non-admin, admin is notified clicks on the moderation link, and approves
1. Video shows up on our video page.

## Challenges

**Licensing**: As with all content published on our site, the license should be cc-by-sa-4.  To comply with GDPR, we need to be explicit with users on this point.  We know that we're in the clear with youtube on this with our videos (although we need to re-license the existing ones), but it is probably not clear enough for our users at this point.  We will probably need a warning on the submission form for users that all content submitted to spacebase.co must be cc-by-sa-4 licensed, with a link to an explainer page.  This might be useful for all of our content submission features.

**Categories**: Although we can start with the youtube categories, it might make more sense to start with no categories, and pause until we can add our own.  Ultimately, we will have categories for videos and faceted search should be available.

**Non-youtube sources**: This will make sense as a feature when our users demand it.  

## See also

[Content channels](https://github.com/spacebase/spacebasenz/wikis/Content-Channels)






