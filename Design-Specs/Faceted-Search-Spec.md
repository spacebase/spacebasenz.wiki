<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary:](#summary)
- [Status:](#status)
- [Overall UI strategy](#overall-ui-strategy)
    - [Basic features of the search page:](#basic-features-of-the-search-page)
    - [The text string is used to search the following fields in objects](#the-text-string-is-used-to-search-the-following-fields-in-objects)
    - [UX when searching more than one domain:](#ux-when-searching-more-than-one-domain)
        - [Use case:](#use-case)
- [Acceptance tests - Search Behavior - TBE:](#acceptance-tests-search-behavior-tbe)
    - [Site-wide search Acceptance Criteria:](#site-wide-search-acceptance-criteria)
    - [Org search Acceptance Criteria:](#org-search-acceptance-criteria)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Summary:

SpaceBase.co has a search function that is used to mine data on the site, including faceted content such as organization data.

The search function is used with the search boxes on the site and via URL - a common way to search via links throughout the site.  

We're not discussing map search here.

## Status:

2/27/2019 - This should be considered a V1.1 beta spec and, currently, a living document.  It is a significant change from the 1.0 spec in which we had an individual landing page for each search object.  The page has been completely rewritten from the 1.0 spec.

The last section "Acceptance Tests" as noted in that section, is being rewritten and does not need to be reviewed.

If you find any issues with this, bring it up with Rich promptly.  Thanks.

## Overall UI strategy

A search edit box is available in the top bar of the home page on all pages except one.  That searches every searchable content type, and lands on the /search page.  

The one page that does not contain a search edit box in the top bar is /search.  The search text string is typed into an edit box below the top bar on that page.  Most of this spec covers the behaviour of /search.

The map is a separate search tool that is covered [here](https://github.com/spacebase/spacebasenz/wikis/Design-Specs/Maps-for-content-navigation)

### Basic features of the search page:

* [x] All search results are paginated.
* [ ] For logged-in users who are authorized to create content, when there is no exact string match for a search, the users is presented with a best-effort list of results and is provided a link to create new content that exactly matches the search: "Didn't find the organization you were looking for?  Create one.".  We encourage content creation, so we're trying this out.
* [x] We don't have any "apply" buttons.  The magnifier is the "search" button in the top bar, and there is a search button on the /search page.  That should be sufficient. 
* [x] There is a search "reset" button to clear all selections and edit boxes on /search.

### The text string is used to search the following fields in objects

For People, Orgs or Content objects, we search in Title, Name, and Description.

### UX when searching more than one domain:

I need a couple terms, so I have to set this discussion up.  Apologies that this is super awkward and hugely long, but I don't know any drupal terms, and I definitely don't want any fuzzy or unclear discussion of specs to hit the page.  I get that terms are different for solr and for drupal native terms and for other contexts.  If anything is unclear about this page, as always, bring it up promptly and we will fix it.

I'm going to use the phrase "search domains" to describe Orgs, People, Video, Blogs, Events, etc.  Organizations would be a search domain containing all organization records.  Events would be a search domain containing all event records.  

I'll use "attributes" for any searchable characteristic of a search domain.  In this parlance, Industry Segment is an attribute of an Organization and Geographic Address(aka Location) is also an attribute of an Organization.  

We have collapsed all search landing pages into one page (I support this choice, as discussed previously) so we don't have individual content search landing pages anymore - we just have "the one search page" on /search.  So, what happens when we are searching for data in more than one search domain?

This is what I think we are going for:

1) Always present on the search page: 
   * Search String edit box
   * "Filter by" Object multi-select list
   * Search and Reset buttons
   * Paginated Search Results, if any.

2) Today we have only one searchable attribute: "Industry Segment".  We want to add more in the future. (Geographic location is an obvious one, lets assume we have added that capability, and that both Location (listed by city) and Industry Segment are searchable.)

3) Attribute boxes (such as Industry Segment) appear when any objects that have those attributes are currently selected in the "Filter by" list.  Attribute boxes that are not relevant to the selected domains do not appear on /search.

4) If more than one object is selected in the "Filter by" list, then the **union** set of all selected objects searchable attributes is used to display attribute boxes in the sidebar.

5) Selecting Filters (i.e. selecting "Education" in Industry Segment) applies those filters the results list in domains with those attributes, but do not restrict any other results lists for domains that do not have those attributes.

#### Use case:

* A search for the string "space" with Content, Orgs, and People selected in the "Filter by" list will display a paginated results list of orgs, content and people with the substring "space" in the title, name, or description.  
* Also displayed will be filter boxes for the attributes "Industry Segment" and "Location", which apply to Orgs and Events but not people or most other content domains.  
* Subsequently filtering by selecting both one or more Locations and Industry segments (Location for this discussion is a list of cities in New Zealand) restricts the results list of Orgs, Events, and any other domain with those attributes, but not the results list of People (neither city nor industry segment are applicable.)

## Acceptance tests - Search Behavior - TBE:

Status: We will rewrite this spec and probably remove it if we can get all of this into behat tests.

This spec is for both technical and non-technical members of the team.  It can be included a manual site regression test or 

**Fixtures:**

All of these fixtures already exist on prod. - you may need to create them in your environment.

1. Org Name: "SpaceBase"; Industry Segment: "Outreach and Education"; City: Wellington; Description contains: "Eric Dahlstrom and Rich Bodo"
1. Org Name: "University of Victoria"; Industry Segment: Universities; City: Wellington; Description contains: "oldest and most"
1. Org Name: "New Zealand Space Challenge 2018"; Industry Segment: Universities; City: Christchurch; Description contains: "SpaceBase"
1. People name: "Rich Bodo" 
1. People name: "Daniel Weissglass" 

### Site-wide search Acceptance Criteria:

**Anyone can find people or orgs using substrings of their names in the site search box:**

- [ ] Searching for "dan" brings up all people with the first name "daniel", including "Daniel Weissglass", at least.
- [ ] Searching for "base" brings up the org "spacebase", and any other org that has the substring "base" in the name.

**Anyone can find people or orgs using the full text of a name in the site-wide search box:**

- [ ] Searching for "Daniel Weissglass" returns only the person "Daniel Weissglass".

### Org search Acceptance Criteria:

**Anyone can find orgs searching by name only using the site search box:**

- [ ] Searching for string "base", returns only the people and organizations with the substring "base" in the name.  Orgs with the substring "base" *in their description field only* (such as the 2018 NZ Space Challenge) are **NOT** returned in the results list.

**Anyone can find orgs searching by name *and* description using the site search box:**

- [ ] Searching for string "base" with Description_Search:checked, returns the people and organizations with the substring "base" in their name or description.  Orgs with the substring "base" *in their description field only* (such as the 2018 NZ Space Challenge) are returned in the results list.

**Anyone can find orgs searching by org name and a selected city facet:**

- [x] Searching organizations by string "SpaceBase" in City:Wellington with Description_Search:unchecked, returns one result: SpaceBase LLC in wellington only.
- [x] Searching for organizations in City:Wellington, with no text string in the search box, returns all orgs in that city (Including "University of Victoria" and "SpaceBase") and no orgs outside that city.

**Anyone can search for orgs by industry segment and name:**

- [x] Searching for all organizations with Industry_Segment:Universities returns all orgs with that industry segment in the database, (Including "University of Victoria").
- [x] Searching for all organizations with Industry_Segment:"Outreach and Education", City:Wellington, and string "SpaceBase" with Description_Search:off returns only the org named "SpaceBase".

**Anyone can search for orgs in several cities and industry segments:**

- [x] Searching for all organizations by entering no string in the search box, Description_Search:checked, city facets: "Wellington" and "Christchurch", then clicking the magnifier, returns "New Zealand Space Challenge 2018", "University of Victoria", "SpaceBase" and all other orgs in Wellington and Christchurch but no orgs in other cities.

**Facet state is saved across searches.**

- [ ] **AFTER** searching for all organizations by entering no string in the search box, Description_Search:checked, city facets: "Wellington" and "Christchurch", then clicking the magnifier, a results list is returned, and all selections are maintained, including the city facets, and the Description_Search checkbox states.  A subsequent search will yield the same result.



