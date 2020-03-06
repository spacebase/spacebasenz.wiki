<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Summary](#summary)
    - [Summary](#summary-1)
    - [Use cases for user skills](#use-cases-for-user-skills)
- [Discussion](#discussion)
    - [Benefits of LinkedIn user skills:](#benefits-of-linkedin-user-skills)
    - [Costs/Liabilities of using Linkedin user skills:](#costsliabilities-of-using-linkedin-user-skills)
    - [Refs:](#refs)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Summary

The goal is to to build a taxonomy of user skills on spacebase.co by adding the user skills feature to user profiles and indexing it.

I decided to research the F out of this and write it up because I was tired of this sitting in limbo.

### Summary

User skills are the  professional skills searched for in the space industry.  They will be an unlimited number of short (40 char or less), free-form text fields on user profiles that allow users to be found in search results.

There is no taxonomy that makes sense in existence, and any attempt to make one (see linkedin) is probably doomed, and definitely a maintenance nightmare.  

### Use cases for user skills

* Primarily: Site members searching for other site members who have a specific skill (they would need this to collaborate on an impact project, etc.)
* Secondarily: We gain a useful dashboard tool for research and tracking of statistics (to us and govt entities and impact programs, mostly).

## Discussion

Most questions center around the data - do we create our own taxonomy, integrate with someone elses?

There are actually a bunch of options:

1. We could try to use the linkedin skills taxonomy. 
1. We could just create our own (fixed) taxonomy. 
1. We could punt and make user skills a long text field (no faceted search available).
1. We could create our own (extensible) taxonomy and allow users to write in their own skills - we would just seed it with a few skills.
1. We could work with the [Open Knowledge Foundation](https://okfn.org/) to utilize their OpenSkills work and create a taxonomy off of that, contributing back some summary data.
 
Both 1 and 2 those give us faceted insight into our users, what is present and what is missing in skills.  A text field for user skills doesn't do that, nor does the OpenSkills dataset (see: [this sample of that data](http://dataatwork.org/data/research/?prefix=title_count/)).  Extensible taxonomy could be added later - extensible taxonomies have ongoing costs and benefits.

### Benefits of LinkedIn user skills:

* LinkedIn has been around for a while and probably has a good user skills taxonomy, which we would attempt to inherit.
* Most of our members will have a linkedin profile.
* We could implement an "import from linkedin" feature to save user time during profile creation.
* We will probably federate authentication with linkedin et. al. someday. 

We've talked about other linkedin integrations as well, but unless someone raises their hand, that's the argument for linkedin as far as I can see.  

### Costs/Liabilities of using Linkedin user skills:

* We have to spend some time studying the legality of import, or just wing it and suck up the risk (this could be a good bit of research, licensing, etc.)
* We probably have at least two features to implement, Auth and Import.
* Users who import data will probably not be able to sync data over again, and certainly not be able to sync data back to linkedin (linkedin would never allow it).

This seems like a couple weeks of work, at least, for a limited gain in functionality, more if you consider that at this point, all new data fields need to be snapshotted daily for analytical purposes (trend dashboards).

### Refs:

Some linkedin stuff I looked at and a few refs to other taxonomies:

* https://developer.linkedin.com/docs/ref/v2/standardized-data/skills
* https://developer.linkedin.com/legal/api-terms-of-use
* https://developer.linkedin.com/blog
* https://www.dice.com/skills/Ontologies.html
* http://dataatwork.org/data/
* https://blog.indorse.io/our-vision-for-skills-validation-and-aip-7d081f81710c
* https://developers.google.com/public-data/