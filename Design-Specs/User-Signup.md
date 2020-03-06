<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [**Principles:**](#principles)
- [**Usernames**](#usernames)
- [**Social Signup and Login Integration**](#social-signup-and-login-integration)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

**WIP**

## **Principles:**

1. The less signup info we require, the more users will sign up, and the more accurate the data will be.  Therefore: ***We require the minimum signup info to identify and communicate with a user***
1. Social logins that offer name and email address are superior signup and login system to username and password logins in almost every way. (https://en.wikipedia.org/wiki/Social_login)
1. We require the absolute minimum PII on signup, and clearly state that all info on the site is licensed [cc-by-sa-4](https://creativecommons.org/licenses/by-sa/4.0/).  We do require email address, and that is the only thing that is not cc-by-sa-4.0, and it is never revealed to anyone outside of our organization.

## **Usernames**

It would be nice to get rid of usernames, and will probably be necessary at some point, but   that might be a difficult problem.

Usernames are a necessary evil with the current design.  It's just the way a lot of drupal is designed, apparently.  Email addresses are required and superior to usernames **as** usernames in many ways, so, in this authors opinion, we clearly have an inefficient design in more than one sense. 

**Allowable usernames today:**

We allow and expect users to use their email addresses as their usernames.

On user signup, we Disallow special characters (on a standard keyboard), save for the space, period (.), hyphen (-), apostrophe ('), underscore (_), the @ sign, and plus sign (+).

## **Social Signup and Login Integration**

Our first spike in the ground for social signup should be a "Login with Google" federated login button for returning users.

Google logins provide us with an email address and a name, at minimum, which should be our minimum required PII.

Social logins by order of importance to us:

* Google - far and away the leader
* Linkedin
* Facebook
