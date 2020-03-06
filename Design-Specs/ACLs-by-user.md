<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [ACLs (Access Control List)](#acls-access-control-list)
        - [General permissions](#general-permissions)
        - [Organization permissions](#organization-permissions)
        - [Organizations & member summary](#organizations-&-member-summary)
        - [Calendar permissions](#calendar-permissions)
        - [Blog permissions](#blog-permissions)
        - [News articles](#news-articles)
        - [Video entries](#video-entries)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## ACLs (Access Control List)
The permissions set for access to major features presenting data.
#### User Profile
| **Feature** | **Action** | **Anon** | **Site Member** | **Site Admin** | **Notes** |
| --- | --- | --- | --- | --- | --- |
| User Profile   | view public profile data |  X | X | X | Everything except email and contribution credits is public as of this writing |
|   | view private profile data |   || X | The system needs the users email to notify and complete signup.  The user needs to be able to edit their own email. |
|   | edit own profile data|   | X  | X | |
|   | delete own, delete any|   |  | X |  |

#### Organization Data

| **Feature** | **Action** | **Anon** | **Site Member** | **Org Member** | **Org Admin** |**Org Owner** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |--- |
| Org Profile | view | X | X | X | X | X |  |
|   | edit |   |  |  |   | X |  |
| Org member list | view | | X | X |  X | X | |
|  | edit | |  |   |   |X | |
|  | transfer ownership | |  |   |    |X | |
|  | make someone an org-admin in the group | |  |   |    |X | |
| Request Transfer of Org Ownership | request |  | X | X | X | X | any site member can see and click on the link on administratively owned orgs |
| Org resources | view| X | X | X |  X |X | |
|  | create, edit own, edit any, delete own, delete any|   |   |   |  X |X | |
| Org discussions |view| X | X | X |  X |X | Org Members can currently read and edit but not delete their own if sub-comments remain |
|  |create post, edit own, delete own|   |   | X | X | X | |
|  |edit any, delete any|   |   |   | X | X | |
|  |topic pinning|   |   |   |  X |X | [#132](https://github.com/spacebase/spacebasenz/issues/132)  |

#### Organization summary
Any site-member can create an organization, which will make them the Owner of that Org. They can then invite members, but not direct-add them. Org-Owners can edit members' membership and title in the organization.

#### Project Data

| **Feature** | **Action** | **Anon** | **Site Member** | **Project Member** | **Project Admin** |**Project Owner** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |--- |
| Project Profile | view | X | X | X | X | X |  |
|   | edit |   |  |  |   | X |  |
| Project member list | view | | X | X |  X | X | |
|  | edit | |  |   |   |X | |
|  | transfer ownership | |  |   |    |X | |
|  | make someone a project admin in the group | |  |   |    |X | |
| Request Transfer of Project Ownership | request |  | X | X | X | X | any site member can see and click on the link on administratively owned projects |
| Project resources | view public | X | X | X |  X |X | |
|  |  view private |   |   |   |  X |X | |
|  | create, edit own, edit any, delete own, delete any|   |   |   |  X |X | |
|  | make group private|   |   |   |  X |X | On a thread by thread basis, resources can be made group-private|
|  | make public once private|   |   |   |   | | You can never revert private data to public|
| Project discussions |view public threads| X | X | X |  X |X | Org Members can currently read and edit but not delete their own if sub-comments remain |
|  |view private threads|   |   | X | X | X | |
|  |create post, edit own, delete own|   |   | X | X | X | |
|  |edit any, delete any|   |   |   | X | X | |
|  | make group private|   |   |   |  X |X | On a resource by resource basis, resources can be made group-private|
|  | make public once private|   |   |   |   | | You can never revert private data to public|
|  |topic pinning|   |   |   |  X |X | [#132](https://github.com/spacebase/spacebasenz/issues/132)  |


#### Projects summary
Currently only the Site-Admin user can create a project and assign a Project Owner. Project Owners can invite members. Project Owners can edit a members' membership to the project.

Projects have private discussion threads and resources.  Only the project owner or the site-admin can make project data private.  This is a one-way switch.  Once made private, a resource or discussion cannot be made public.

#### Calendar Data
| **Feature** | **Action** | **Anon** | **Site Member** | **Notes** |
| --- | --- | --- | --- | --- | 
| Calendar, Site-level |view| X | X |  |
|  |create post, publish post, edit own, edit any, delete own, delete any|   | |Admin only |
|  |export to google calendar|  X | X | [#143](https://github.com/spacebase/spacebasenz/issues/143)  |
|  |suggest an event| | X | |

#### Blog Data
| **Feature** | **Action** | **Anon** | **Site Member** | **Org Member** | **Org Admin** |**Org Owner** | **Site Admin** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |--- |--- |
| Site-Level Blog |view| X | X | X | X | X | X  |   |
|   |create|   | X | X | X | X | X |   |
|   |edit own before publishing|   | X  | X | X | X  |  X |   |
|   |edit own after publishing|   |   |   |   |   |  X |   |
|   |publish/unpublish|   |   |   |   |   |  X |   |
|   |delete|   |   |   |   |   |  X |   |

#### News articles
| **Feature** | **Action** | **Anon** | **Site Member** | **Org Member** | **Org Admin** |**Org Owner** | **Site Admin** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |--- |--- |
| news article |view| X | X | X | X | X | X  |   |
|   |create|   | X | X | X | X | X |   |
|   |edit own before publishing|   | X  | X | X | X  |  X |   |
|   |edit own after publishing|   |   |   |   |   |  X |   |
|   |publish/unpublish|   |   |   |   |   |  X |   |
|   |delete|   |   |   |   |   |  X |   |

#### Video entries
| **Feature** | **Action** | **Anon** | **Site Member** | **Org Member** | **Org Admin** |**Org Owner** | **Site Admin** | **Notes** |
| --- | --- | --- | --- | --- | --- | --- |--- |--- |
| video entry |view| X | X | X | X | X |  X |   |
|   |create|   | X | X | X | X | X |   |
|   |edit own before publishing|   | X  | X | X | X  |  X |   |
|   |edit own after publishing|   |   |   |   |   |  X |   |
|   |publish/unpublish|   |   |   |   |   |  X |   |
|   |delete|   |   |   |   |   |  X |   |
