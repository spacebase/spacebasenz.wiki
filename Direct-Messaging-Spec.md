<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status](#status)
- [TODO](#todo)
- [Dev WIP](#dev-wip)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Status

As of this writing (12/28/2018), the basic mechanics of this have been worked out, some drupal modules chosen, and a merge request submitted for that.  Front end hasn't been looked into.

## TODO

Direct messaging between members of the spacebase site is a feature we think we need to manage our own projects, especially to allow users to communicate with project and organization owners without a public discussion.

Here are some mechanics we should probably test (subject to scoping due to restrictions of the modules we are using):

* [ ] Single message thread between two users - basic stuff of sending
* [ ] Multiple messages in queue from multiple users - manageable profile view, scrolling or pagination
* [ ] Email notification (will add related issue to this issue for email config)
* [ ] Configuration of direct messaging (should we allow users to disable for all/some senders?)

The mechanics are not always easily separable from the views, but here the view to discuss are:

* [ ] Hints that new DMs are available in the menu bar or somewhere (usually an envelope icon next to the user avatar when logged in)
* [ ] Member profiles need to allow members to nav to their inbox, read and respond, and access any controls.
* [ ] The view for an individual messaging thread itself needs to be created and reviewed.
* [ ] Private messaging link on user profiles for other logged in users (A "DM Rich" button or similar for logged in users.)
* [ ] A button on Project and Org profiles allowing signed-in-members-only to direct message Project and Org owners.

## Dev WIP

Tom and James have been working on [Issue 280](https://github.com/spacebase/spacebasenz/issues/280) and [MR 223](https://github.com/spacebase/spacebasenz/merge_requests/223)

