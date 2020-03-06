<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Open questions](#open-questions)
- [Internal Docs](#internal-docs)
    - [Re-generating solr search indexes:](#re-generating-solr-search-indexes)
    - [Searching substrings:](#searching-substrings)
- [External References](#external-references)
    - [Drupal.org docs for Apache Solr](#drupalorg-docs-for-apache-solr)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Open questions

* Is there any documentation of the Drupal UI we are using that is not mentioned below in the external references section? - (because those docs don't seem to cover any of the UI)

  * Connerton: I'm not sure, I will look into it.

* What modules are we using to enable this feature set?  Are there good tutorials/docs that we can identify for those?  Or contribute to?

  * Connerton: We are using the apachesolr module for solr, facet module for facets, and views module for the frontend. We have some custom code for the frontend as well under spacebase_core.

* What were the tricky parts of the config - things that took time and were not obvious?

  * Connerton: The only actually tricky part is indexing the text content so it will be able to be used as either a facet OR searchable text. Full text which is searchable has a couple of different types as well. I'm still looking into the right type. The rest is all pretty straight forward. 

## Internal Docs

### Re-generating solr search indexes:

First regenerate the main db index: 

https://spacebase.co/admin/config/search/search-api/index/sapecebase_user_content

Hit "Queue All For Reindexing" at the bottom of that page.  It will take about 5 minutes.

Then re-index the Solr index:

https://spacebase.co/admin/config/search/search-api/index/default_solr_index

Hit "Queue All For Reindexing" at the bottom of that page.  It will take about 15-20 minutes.

### Searching substrings:

We configure for solr_text_ngram instead of text to make this happen. See the commit in issue #83 for this mod.

## External References

None of these seem to cover the installed admin UI well, but they give you an idea.

### Drupal.org docs for Apache Solr

Apache Solr D8 module documentation home page: 

https://www.drupal.org/node/1999280

Apache Solr D8 module configuration:

https://www.drupal.org/node/2009760
