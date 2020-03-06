
This document is incomplete, but this is the problem statement:

Org transfer starts with a user sending email to feedback@ (we put a link on org profiles that sends email to feedback@ when users want to talk to us about org ownership)

We generally get a username and an org name, and we have to add the user as an admin then remove the old admin.

Stephen came up with:

1) Log in as admin, go to that orgs member page, 
2) in the url, replace `*group_id_number*/members` with `*group_id_number*/content/add/group_membership` and add them as an Admin.
3) Go to Related Entities and delete the admin membership.

Notes:

* These steps do not change the owner of the organization, or remove the org transfer message on the profile page.  We still have to inform the user that we will make them the owner when we have our act together.
* Before you try those steps, you need to log into spacebase as a drupal admin, then log out of your password database - For some reason, LastPasss will go nucking futs on drupal member management pages and mangle all the data. 
* Before you try those steps, you want to have the org member page for the new org owner open, so you can copy their exact user name.
* Many users sensibly use their email address as their username.  Since we have not clearly resolved and tested user profiles with symbols in them, we need to manually create a url alias for those users that doesn't have those characters.  As of this writing, even if you do everything right, below, you won't fix the user profile bugs from the snail mail address feild that we wanted removed and couldn't remove for some reason, so those users profiles will still be broken.  This is bad.  The only thing I have come up with to solve it is to change the members username from the sensible email address to a shorter name, and inform them that you did that.

Note: the below screenshot is almost correct for steps 1&2, but you have to change the users username from their email address to something else before it will work so instead of vanessa@orbica.com you need to change it to vanessa or something:

![Screen_Shot_2018-05-25_at_5.08.15_PM](/uploads/81b1b7952fd04210d376d06761912046/Screen_Shot_2018-05-25_at_5.08.15_PM.png)

Note: For step 3, of course we mean you want to remove the "SpaceBase Admin" member from the group, which you should do on the organization "Related Entities" page with the "Delete Relation" selection in the dropdown to the right of "SpaceBase Admin" like so:

![Screen_Shot_2018-05-25_at_5.20.41_PM](/uploads/a960122bb0ce1c111e790b8041e1104c/Screen_Shot_2018-05-25_at_5.20.41_PM.png)

And a final note: Most organizations have an abbreviation, and members tend to use that in communications, but don't always put the abbreviation in their org description, instead using the long form.  I added the keyword NZSSA to the description of the New Zealand Students Space Association to make that org searchable.  While doing that, I found that I had to make up a fake snail mail address for that org to make the save as drupal admin.  This is the same class of bug as with user profiles.

**For reference:**

1) We have a help page for end users on org transfer:

http://spacebase.co/org_ownership

2) We have an invite email that we send to people we want to take over orgs that includes the text:

"
To take over your organization, sign up as a member of SpaceBase, search for your organization, and click on the link that says “recommend a new owner”.  We wrote a page explaining more here (that's a link to http://spacebase.co/org_ownership).

But if that’s too complicated, don’t worry about it. You can just send email to us by clicking on this link (that's a link send email to to feedback@).  That will fill out the subject and our address.  We’ll respond in person, as soon as we see your email.
"

