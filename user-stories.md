<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Status:](#status)
    - [1 - Research a user, sign up to chat with them.](#1-research-a-user-sign-up-to-chat-with-them)
        - [1.1 - Basic search](#11-basic-search)
        - [1.2 - Non-member joins from an Org profile page](#12-non-member-joins-from-an-org-profile-page)
    - [2 - Join SpaceBase and Join an Organization](#2-join-spacebase-and-join-an-organization)
        - [2.1 - Join SpaceBase using the "Join" button](#21-join-spacebase-using-the-join-button)
    - [2.2 - Join an Organization](#22-join-an-organization)
        - [2.3 - Moderate user applications to join an org you own](#23-moderate-user-applications-to-join-an-org-you-own)
    - [3 - Join SpaceBase and create an Organization](#3-join-spacebase-and-create-an-organization)
        - [3.1 - Join and re-edit user profile](#31-join-and-re-edit-user-profile)
        - [3.2 - Create an Organization and invite members](#32-create-an-organization-and-invite-members)
        - [4 - Invite someone to join SpaceBase](#4-invite-someone-to-join-spacebase)
        - [5 - Resources](#5-resources)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Status:

These user stories are frozen as of this writing, Jan 24.  They served their purpose of getting the desired functionality described.

We'll be modding, discussing, and iterating on features in github issues.

We'll be implementing designs on the production site, and we will put mocks from the design team somewhere so that you can see the what is in queue to be implemented.

A more structured process will be adopted once we reach a stable MVP.

[Mocks from Mike can be found here.](https://drive.google.com/drive/folders/1JFyHVvSTC9NJypoIbeB7Hx6oPXqElbwr)
  
### 1 - Research a user, sign up to chat with them.

Before we begin, all of the pages on spacebase have a few common UI elements.  There is the logo in the upper left that takes you to the home page - always.  There is the user menu in the upper right that allows you to login, logout, or visit your profile page.  There is a header (a few links at the top of the page), and a footer (a few links at the bottom of the page).

![](images/every_page.jpg)

#### 1.1 - Basic search

At a Yuri's night party, Alice tells Bob that SpaceBase is the place to reach the other members of her Tech Week Challenge team.  She mentions something about a guy on her team that can program Arduinos that would be happy to help Bob.  Bob promptly forgets everything except the URL: spacebase.co, and the first name of who he was talking to: Alice.

The next day, Bob brings up the spacebase.co ***home page***, types "Alice" into the search box, and hits the search button.  
![](images/home.jpg)

A paginated list of organizations and site members containing the case insensitive substring "Alice" show up on a ***search results page***, sorted with the organizations at the top.  Bob can't remember Alices last name, but the list provides enough information to select the correct Alice - picture - tagline - primary organization.
![](images/search_results.jpg)

Bob selects the correct Alice, clicking on her picture or her name, and is presented with her ***User Profile page***, and sees that she is a member of four organizations.  
![](images/view_user_profile.jpg)

If Bob were just looking to contact Alice, he might have what he wants, because Alice can put her linkedin URL on her profile, getting Bob from A to B.  However, Bob is digging SpaceBase, and hoping to find the right person without bothering Alice, so he selects the "Tech Week Team X" org on Alices profile, because he's pretty sure the Arduino guy is in that org. 

Bob is presented with an ***Org Profile page***.  The org profile page for Org X tells him enough to confirm that this is the org he's looking for.  The org has 100 members, listed in some way that makes sense (maybe a scrollable list).  
![](images/view_org_profile_non_member.jpg)

#### 1.2 - Non-member joins from an Org profile page

Bob is about to give up, but he sees a link at the bottom of the profile page for Org_X.  It reads: "Become a member of Org_X to chat".  We call that link the ***Non-member org-join link***.

Keep in mind that bob is not a member of spacebase, yet.

His goal is to become a member of the site, and a member of Org_X, and chat with the members of Org_X to connect with the right person.  

Bobs case is different than that of a user who first becomes a member of spacebase, then applies to join an org.  We need to add him as a member of an org when he fills out his profile to become a member of the site.

Bob clicks on the link "Become a member of Org_X to chat".

He is presented with a ***user profile creation page***. As in the next use case (no need to duplicate all of that text) he fills out his profile, clicks save, receives and clicks on an email confirmation link in the email sent to him, and he's back on the site.
![](images/user_profile_creation.jpg)

Because he joined from the ***Non-member org-join link*** for Org_X, he finds that he is a member of Org_X.  This is shown on his profile page, in the list of organizations to which he is a member.  Each org name in that list is clickable.

Bob clicks on the link for Org_X, and is able to participate in chat with the members on the Org_X profile page as a logged-in member of the org.

### 2 - Join SpaceBase and Join an Organization

#### 2.1 - Join SpaceBase using the "Join" button

Terry types "spacebase.co" into his phone.  The ***home page*** loads.  His/her eyes are drawn to the spacebase logo on the upper left, then to a centered search box in the middle of the page, a GO button to the right of the search box, then some text which Terry ignores, and a finally "Join" button below that.  Everything else is off the page on his tiny phone.

Terry is here because he was told to join RocketLabs_Kids, an organization that runs a model rocketry club.

Still on the home page, Terry could click Join, or he could search for RocketLabs_Kids.  

He decides not to search, and instead clicks the Join button.  

He is presented with a ***user profile creation page***.  Terry fills out the absolute minimum number of required fields - just his name and email address - and clicks the save button.  

He is taken to an ***email confirmation page***, which tells him to click on the email verification link in his email to complete registration.  An ***acct_verification_email*** is sent to terry with a link to verify his account on spacebase.co. Terry clicks on the link in his email, and is taken to his ***user profile page***.  Terry is now email_verified.
![](images/email_confirm_page.jpg)

As logged in user, who just joined, he is shown an alert that says 'Your email has been verified.  Click here to join an organization!' or 'x - cancel'.  

That alert (the ***new_user_join_org_alert***) is at the top of his profile on mobile or desktop versions of the page.  That alert will keep appearing on the ***user profile page*** for the logged-in owner of that page, until that person clicks on one of the two links.
![](images/new_user_join_org_alert.jpg)

### 2.2 - Join an Organization

Terry clicks on the 'click here to join an organization' link.  He is taken to the ***org search/creation page***.  The ***org search/creation page*** has the text 'enter the name of an organization' next to an edit box with a go button (keeping consistent elements where possible.)
![](images/org_search_creation_page_default.jpg)

Terry enters 'rocketlabs' in the search box and clicks the go button. 'rocketlabs' is a case insensitive substring of RocketLabs_Kids, so Terry sees the following organizations come up in on the ***org search results page***:

* RocketLabs

* RocketLabs_Kids

![](images/org_search_create_exact_match.jpg)

Terry clicks on RocketLabs_Kids and is taken to the ***organization profile page***.  He scrolls down and, as a logged in user that is not a member of this organization, Terry sees a link below the members list that says "click here to join the organization and chat with members".  He clicks on that link.  

He sees the ***you_applied_alert*** that says "Your membership request has been forwarded to the owner of this organization - we will send you an email when he is done processing the request."

Terrys application is entered into the list of members awaiting approval by the owner of the RocketLabs_Kids organization.  

#### 2.3 - Moderate user applications to join an org you own

The owner of that organization, Nancy, gets a daily ***moderators_email*** from the system if and only if she has members to moderate, with links to the organizations that have moderation tasks for her.  Naturally, she filters this stuff out and never checks it.

But Nancy is a pro, and she knows that kids need to build things that shoot fire, fly into the air, and sometimes blow up.  So she checks spacebase often, and approves Terrys application same-day.  Terry gets an email saying that his application has been approved, with a link to the ***organization profile page*** for RocketLabs_Kids.  

Terry clicks on the link in his email, goes to the ***organization profile page*** for RocketLabs_Kids.  He is a member.  He can find himself in the members list, and he can see and use the chat forum on the organization page for RocketLabs_Kids.  He chats with the other kids.

![](images/org_profile_page_member_view.jpg)

### 3 - Join SpaceBase and create an Organization

#### 3.1 - Join and re-edit user profile

Sam hears about spacebase, visits, sees that his org, BlasterCo, is not listed in the directory.  He joins spacebase, and fills out his personal profile, verifies his email, and is taken to his profile.  

He reflexively cancels the ***new_user_join_org_alert***, but reads through his profile.  There are minor errors, so he hits "edit", fixes them, and hits "save".  He is returned to his profile.

#### 3.2 - Create an Organization and invite members

Sam sees that he is not a member of any orgs (an empty org list on the right hand side of the profile).  Below the org list on his logged-in profile, there is a persistent UI element for all logged in users on their profile page: "find an organization or create one".  He clicks on that link.

He is taken to the ***org search/creation page***.  He sees the text: "Enter the name of an organization".  Sam does so and clicks 'go'.  

The "go" button on the ***org search/creation page*** returns any orgs with the same name as the search string, or with a name that the search string is a substring of (we can improve search as time goes on).  

If BlasterCo exists as an exact match (modulo case sensitivity), then Sam will see the organization as a search result, and there will be no link to create an organization.

To the right of the org search result entry for BlasterCo (and any other results) there will be two buttons - ***apply*** to join the org - or ***view*** the org profile page.  Clicking on the apply button would fire off the ***you_applied_org*** alert: "Your application to org_name has been forwarded that organizations administrator. You will receive an email with the result."  

As long as there is no exact match for BlasterCo Sam will see a link at the bottom of the page to "Create the organization BlasterCo".

![](images/org_search_creation_no_exact_match.jpg)

Whether there is an org with an exactly matching name or not, there will be two links at the bottom of the page after every search:

"Search again" - resets the ***org search page***, and a link to send feedback on this page to the administrators, which fires off an email to feedback@spacebase.co. 

In this use case, BlasterCo doesn't exist - the list is empty (or, equivalently, results don't contain an org with a name that is an exact match for that string).  

In the case of an empty or search results list, the user gets the "Create the organization BlasterCo" link.

So, Sam clicks on the link offered to create the organization.  He is taken to the ***organization profile creation page***, with the name "BlasterCo" already filled in - no way to modify that.  

![](images/org_profile_creation_page.jpg)

Sam fills out the rest of the organization profile data, and clicks save.  He is now the only member of the org and the owner the org.  If he wanted to cancel because he got the name wrong, he could have hit cancel instead of save, which would take him back to the ***org search/creation page***.

We want Sam to tell others about his org, so the final step of the org creation process is to take him to a ***tell others about your org page*** that just lists the URL for the org, and tells Sam to give that URL to anyone he wants to apply to join.  There is an o.k. button on the page.  Sam copies the URL and clicks o.k.

![](images/tell_others_about_org_page.jpg)

He is taken to the ***org profile page*** for BlasterCo, where he sees the org profile he has just created, with an edit button (the save/cancel edit buttons appear if he goes into edit mode).

He gives the SpaceBase org URL for BlasterCo to the folks that he wants to apply, and they join up, and apply for membership.

Now when Sam visits the ***organization profile page*** for BlasterCo - logged in as the owner - he sees an owners view of the page.  In addition to the members list, which non-owners can see, he has a profile edit button, and an applicant_list.

The applicant_list is a scrollable, checkable list of users who have applied but not been accepted or denied. There is a select-all element at the top, and approve and deny buttons at the bottom of the list.  He selects all, then deselects Fred, because Fred's a troll.  He clicks Approve.  He selects Fred, and clicks Deny.

![](images/org_profile_page_owner_view.jpg)

Everyone who has applied, except Fred, is now a member of the organization BlasterCo.

When anyone who is logged in to spacebase and a member of the org BlasterCo goes to the org URL, they see a chat forum at the bottom of the page and they can post messages to threads.

Notes: The basic idea of the ***org search/creation page*** is that you start by searching for an org, which is what people really want half the time, and you only get to create an org if the search fails.  This could probably be a lot less clunky with an autocomplete on the ***org search/creation*** page. 

#### 4 - Invite someone to join SpaceBase

Note: Why allow users to invite someone to join?  Because in many parts of the world, people do not like to toot their own horn, or describe themselves, or draw attention to themselves.  Only when someone else asks them to join and describe themselves, will you find them joining a service.

Jackie visits spacebase.co.  On the front page, below the search box, she sees a button with the text label:

"Join!"

She signs clicks on the Join button, creates a profile, and is taken back to her profile page.  She is now logged in.

When logged in, UI elements appears in two places allowing her to refer users to the site: 

First, at the bottom of her profile page, centered, she sees:

"Invite someone to join SpaceBase"

![](images/user_profile_logged_in_owner.jpg)

The second UI element designed to encourage invites is in her user menu drop down in the upper right, where she sees Profile|Logout|**Invite**

If she clicks on either of those, she is taken to the Invite page.

Jackie wants to tell her friend Jill about this, so she clicks the Invite button at the bottom of her profile and is taken to the ***recommend page***.

![](images/recommend_page.jpg)

On the ***recommend page***, she sees a little instructional information at the top, a formatted email below that, and two buttons at the bottom.

The instructional information:

"Enter the email address of the person you would like to recommend join this site, then click send.  We will send the invite email below to that user."

The ***invite email***:

We will just note that the email will be carefully crafted to reflect the sensibilities and requirements of the region that SpaceBase is serving.  Text TBD - something like: "Hey Kramer, Newman asked us to tell you that you would be an awesome addition to the SpaceBase, a directory of space industry people and organizations that Kramer is using to coordinate with other space industry folk to get things done."

The buttons: 

Jackie sees two buttons below the email in the right hand corner: Send and Cancel.

In the lower left corner, there is a link to "send us feedback on this page".

"Send" Sends the email displayed to the address specified.

"Cancel" takes the user back to their profile page.  

"Send Feedback" opens the Feedback page, which is a form that allows users to send an email to feedback@spacebase.co.

Jackie enters an email address of someone she would like to join, and clicks Send.  

The send button sends the email, and an ***invite_sent_alert*** pops up, with only a little x in the corner to make it go away.

Jackie thinks to herself, "well, this UI isn't ideal, but I can always go back to the home page", and clicks on the spacebase logo to get there.

#### 5 - Resources

Elon creates a group.  When he is filling out the group profile, he sees that he can add a few Group Resources (bonus points if he can add as many as he wants).  The resources consist of a URL and a Description.  He adds the following:

| Description   | URL           |
| ------------- |:-------------:| 
|  Dropbox      | http://dropbox.com/foo/bar/123421341234 | 
|  Mailing List | http://groups.google.com/foo/bar/baz534535 | 
|  Slack        | http://slack.com/bar/biff/baz1322342       |   

When a member of the group who is logged in sees the group profile, they see the resources, like so:

![](images/org_resources.png)

Note: This is something that we can implement, hopefully, in a much shorter period of time than the forums, and might be quite a bit more powerful.
