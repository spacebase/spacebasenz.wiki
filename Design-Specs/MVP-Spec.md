<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [MVP Project Summary:](#mvp-project-summary)
    - [Status:](#status)
    - [Summary](#summary)
    - [User Stories / Use Cases:](#user-stories-use-cases)
    - [[[user-stories]]](#user-stories)
    - [User features:](#user-features)
        - [To clarify the rules for user interaction with orgs (it's all very much the model of linkedin):](#to-clarify-the-rules-for-user-interaction-with-orgs-its-all-very-much-the-model-of-linkedin)
    - [Admin features:](#admin-features)
    - [Bonus features:](#bonus-features)
- [Data](#data)
        - [User data](#user-data)
        - [Organization data](#organization-data)
- [Mock-ups](#mock-ups)
        - [Home Page](#home-page)
        - [Search Results](#search-results)
        - [User Profile Edit and Login](#user-profile-edit-and-login)
        - [User Profile View](#user-profile-view)
        - [Org Profile View](#org-profile-view)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# MVP Project Summary:

## Status:

This is an ancient spec that was developed when the initial consulting team was first gathered to discuss the overall goals for an MVP site.

The user stories, linked below, evolved from this into a more complete MVP feature spec.  Use them primarily to get the main ideas.

This MPV spec is frozen as of this writing, Jan 24.  

We'll be modding, discussing, and iterating on features in github issues.

We'll be implementing designs on the production site, and we will put mocks from the design team somewhere so that you can see the what is in queue to be implemented.

A more structured process will be adopted once we reach a stable MVP.

[Mocks from Mike can be found here.](https://drive.google.com/drive/folders/1JFyHVvSTC9NJypoIbeB7Hx6oPXqElbwr)

## Summary

We are building a directory of people and organizations.

## User Stories / Use Cases:

## [[user-stories]]

## User features:

People and organizations both have profiles with the typical, linkedin-type information - name, etc. (see the Data section below).  

An organization has one owner.  Any number of people can be members of an organization.  People can be members of any number of organizations.

People (users) create organizations - this makes them the owner by default.  Anyone can apply to become a member of an organization.  Owners of organizations get to verify whether people are members of that org.

People and Organizations are searchable on the home page (full text search box).  Search is the primary function of the MVP for most end users.  The only use cases for end users that don't start with search involve users adding profile data or organization data.

So, then - the basics (we will need unit tests for these):

1. Registered people (users) have profiles
1. Organizations have profiles
1. Profiles for each person and each organization have their own URL.
1. A person can be email_verified, or email_unverified.  
1. Full text search works on all user and org fields.

### To clarify the rules for user interaction with orgs (it's all very much the model of linkedin):

1. Users can create orgs. 
1. The creator of an org is it's sole owner, and they control the org profile. (see admin functions below - admins can create an org with no owner, or the owner *admin*, whichever is easier)
1. Users can be added to orgs by the owner (the apply to join thing is a nice plus)
1. Users can create as many or as few orgs as they like.
1. Users can be members of as many or as few orgs as they like.
1. When a user becomes a member of an org, they can declare their "role" in that org.  
1. All of the orgs a user is a member of, and their roles (if filled out) show on the user profiles.

## Admin features:

1. Administrators can upload a spreadsheet of people who are email unverified, creating profiles for all of them.
1. Administrators can upload a spreadsheet of orgs who have no owner, creating profiles for all of them.

## Bonus features:

1. Key bonus feature is to add a what little profile data we have via linkedin.  We think most of our users would import their linkedin profile data, and link their account.

# Data

There is a many to many table somewhere for Orgs and Users, but an org can only have one user as it's owner.  Here are the MVP fields.

### User data

```
First
Last
Image
Tagline
Bio
Linkedin
Home Location (Country, City)
Email
Website
[Member of Organizations]
```

### Organization data

```
Name
Headquarters Location (Country, City)
Industry Segment
Image
Description
LinkedIn
Website
User ID of Org Owner
[Users in Organization]
```

Those two are joined by this user_org many to many table (or equivalent):

```
Org ID
User ID
User Role in Org
```

# Mock-ups

### Home Page 

The only functional parts of the home page are the Search and the user dropdown which allows login or profile edit if logged in.

Search is a full text search on profile text for users and orgs for now.

Everything else on the home page is CSS and links, which we can edit.  You can put in placeholders and use something responsive.

![mvp_home](/uploads/751b4284b7515a7a263c3cdf911a8b19/mvp_home.png)

### Search Results

![search_results](/uploads/43cfa88313a9cf6b886c9673031a1388/search_results.png)

### User Profile Edit and Login

Purposely leaving off user registration flow.  It is assumed that a default mechanism will be quickest.  

Also left off org creation button - might be best to have that below the org list on this screen for now.

![user_profile_mock](/uploads/92cf72b82715bcc9ca2d261752f894be/user_profile_mock.png)

### User Profile View

Below, the green checkmark shows email_verified, and the star indicates organization_owner.  Role pulled from many to many table user_org.

![user_profile_view](/uploads/a28522c5658f876c833e63b38328114b/user_profile_view.png)

### Org Profile View
![org_profile_view](/uploads/d9dd6613dc34753f0e5e31625b0194ee/org_profile_view.png)