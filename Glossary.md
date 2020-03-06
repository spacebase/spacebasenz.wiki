<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Glossary](#glossary)
    - [Canonical Design Terminology](#canonical-design-terminology)
        - [Roles presented to users](#roles-presented-to-users)
        - [Other vocabulary presented to users](#other-vocabulary-presented-to-users)
    - [Drupal Terminology](#drupal-terminology)
        - [Drupal Roles](#drupal-roles)
        - [Drupal Group Roles (also Organization Roles)](#drupal-group-roles-also-organization-roles)
        - [Organization Roles](#organization-roles)
    - [[ACLs (Access Control Lists)](ACLs by user)](#acls-access-control-lists)
    - [Our philosophy](#our-philosophy)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Glossary

If we have agreement on this vocabulary, then we can more easily spec bugs, features, and tests.

### Canonical Design Terminology
This stuff will be used in help docs for the public.  This is also what we put in use cases - they are meaningful to the design team and to end users - they are the only roles we are sure will persist across platforms. 

---

#### Roles presented to users

* **Anonymous** - Unauthenticated site visitor.
* **Site-Member** - Authenticated site visitor.
* **Org-Pending-Member** - A Site-Member who has applied to join an organization but has not been accepted is a pending member on that organization until the Org-Owner changes that.  Aside from being in the pending members list on that org, has the same powers as a Site-Member.
* **Org-Member** - Authenticated member of an org (used in the context of a specific member and org).  Each org member can set a Title within each org they are a member of.
* **Org-Admin** - Can administer Org data, but cannot make/remove admins or transfer ownership of org.  Also an Org-Member. (**NEW**)
* **Org-Owner** - Authenticated owner of an org (used in the context of a specific member and org).  Can transfer ownership and make/unmake members admins.  Also an Org-Admin.

#### Other vocabulary presented to users

* **Organization** - A high level entity on spacebase.co that has its own discussion forum, members list, etc.  Currently implemented as drupal groups.  For all of our external users, and in all UI elements, it is called an Organization.  Organizations are our only use for the Drupal Group object and associated code at the time of this writing.  


---


### Drupal Terminology 
This is stuff that we use in internal engineering discussions of architecture and code.

#### Drupal Roles 
These are **site-wide** roles, not to be confused with Drupal **Group** Roles (Organization-wide roles), in the next section. These have been called "Drupal Site Access Roles." Dev-level details here: https://spacebase.co/admin/people/roles 

* **Anonymous** - unauthenticated site visitor sessions
* **Authenticated** - a visitor that has a user account and is logged in
* **Administrator** - This is for Drupal admins
* **Editor** - This is **NEW**, it is a role for content creators who we do not want to have full admin powers on the entire site, spacebase.co (in Drupal admin see: https://spacebase.co/admin/people/permissions/editor). 
#### Drupal Group Roles (also Organization Roles)
The Drupal Group Roles are those roles associated with Organizations within SpaceBase. Details here: https://spacebase.co/admin/group/types/manage/organization_group/roles

* **Admin** 
* **Accepted Member** (formerly "Verified") This is synonymous with Org-Member.
* **Moderator** (**COMING SOON**... "moderator" is as yet undecided a name) 

New roles can be easily created if there's a need for more granular permissions for new features. The only role not under our control is also a default role once people request to join a group, which the group module calls member (and we do not; that's our Org-Pending-Member). 

#### Organization Roles 
Our working names for Organization Roles, based on the names flying by on slack and gitlab:

1) **Org-Owner** - ("Admin" in the interface.) SpaceBase will allow only one site-member to have this role for each org--this role can edit any group info, and accept or reject other site-members who have applied to join the group.  This is analogous to an Organization Owner (see **Canonical SpaceBase Design Terminology**, above).  
   We use the Drupal Group Role "Admin" to implement the permissions for Organization Owners. Ownership always comes with that role (this is the default setup for the groups module, and allows us to make changes without pain moving forward.) We have removed the ability of the Org-Owner to add new Org-Owners (in spacebase_core, in the form_alter... may need to loosen this and re-allow default behavior for some admin options in the future... this may not be implemented perfectly).  

2) **Org-Admin** (**NEW**) (as yet unimplemented)
This role is one step below Org-Owner in power. This is intended as the role that an Org-Owner would bestow upon one or more Org-Members in order to assist with administration of the organization. There can be multiple Org-Admins in an organization (whereas, just one Org-Owner).

3) **Org-Member** ("Accepted Member" in the interface.) This is for site-members who have also been accepted as members of a group.  (see **Canonical SpaceBase Design Terminology**, above).  
**Dev note:** machine name: `organization_group-verified` (as in verified as a real member of the group) but this should never be shown.  (Sometimes "group" is substituted for "Organization," but these roles and permissions are specific to Orgs, perhaps the groups module will be used for something else later, so Org is more clear.)  
**Dev note:** Organization Member relies on the Accepted Member [easy to change] role `organization_group-verified`. For Organization Admins it's basically semantics whether they are Organization Members, but they are always treated as such: in all the lists, with all the permissions (plus more permissions.)

4) **Org-Pending Member**  
**Dev note:** This is the base role for people who've applied, the group module calls them "members" (and we do not, and are stripping pretty much all permissions from this role).   
**Dev note:** The Pending Member functionality relies on the Group module's default Role; it relies on a user being a member WITHOUT either `organization_group-admin` or `organization_group-verified`. The group module never lets you edit this... there's no checkbox to unclick except removing people from the Group. 

### [ACLs (Access Control Lists)](ACLs by user)
For further details on the permissions.

### Our philosophy

* All of our data, and all of the data that people post to the site, should be assumed to be CC-By-4 licensed, that is, open-source attribution required.  That's going in our T&C.  It's necessary for the federation we want to do going forward.
* The only things that we hide are PII, and the member has to identify that they want it hidden, so that's got to go in our signup T&C.
* We want to encourage people to become members of organizations.
* We want to encourage people to become members of the site.
* We want to default to open data for SEO **and** to make the site useful to people who are not members.

