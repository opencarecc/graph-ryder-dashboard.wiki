Graphryder is built to work with instances of Discourse platforms that have facilities for in-platform ethnographic coding, such as edgeryders.eu ([Github repo](https://github.com/edgeryders/discourse)). 

At any given moment, there are several projects going on at the same time in Edgeryders. Any Graphryder instance must refer to one project. It must fetch and process all the contributions and annotations relative to that project, and only those.

The convention used in Edgeryders to identify Graphryder-ready material is to use tags. The naming scheme for the tags is `ethno-PROJECTNAME`. These are Discourse native tags, not to be confused with the ethnographic codes. The OpenCare project is identified by the tag `ethno-opencare`. The Open Village MENA project by the tag `ethno-openvillage-mena` and so on. 

The general scheme for populating a Graphryder instance, so, is the following:

1. Get all contributions (topics, with the related posts) that are tagged with the corresponding tag. For example, OpenCare is at https://edgeryders.eu/tags/ethno-opencare. 
* Get all users who authored these contributions.
* Get all annotations that refer to these contributions
* Get all ethnographic codes that were used for those annotations.

APIs work as follows.

Contributions are consumed through standard Discourse APIs. Documentation is accessible [here](http://docs.discourse.org/). Additional information available in the https://meta.discourse.org community of developers. 

Annotations and codes are consumed through bespoke APIs, as they have no equivalent in a vanilla Discourse instance. Endpoints for annotation and codes are always protected: an API key is needed, and it needs to be associated to a user with the Moderator or Admin role. Ask an admin (such as @albertocottica) if you need one. Authentication with an API key works as in standard Discourse, so refer to standard Discourse documentation.

Annotations endpoint is accessible at https://edgeryders.eu/administration/annotator/annotations.json

To date the following GET attributes can be passed in to filter annotations:

* topic_id - Return annotations which belong to the given topic.
* post_id - Return annotations which belong to the given post.
* creator_id - Return annotations which were created by the given user.
* discourse_tag - Return annotations which are tagged with the given Discourse tag.
Note: The tag name needs to be passed in - not the database ID. A list of available discourse tags can be found here: https://edgeryders.eu/tags
code_id - Return annotations which are tagged with the given Open Ethnographer code.
Filter can be combined as needed. E.g. to return all annotations that belong to a certain topic and were created by a specific user:
https://edgeryders.eu/administration/annotator/annotations.json?topic_id=111&creator_id=222

By default not more than 100 annotations will be returned. This can be changed with the per_pageattribute:
https://edgeryders.eu/administration/annotator/annotations.json?per_page=200
If there are more annotations available than the given per_page limit they can be accessed by setting the pageattribute:
https://edgeryders.eu/administration/annotator/annotations.json?page=2
If no further annotations are available an empty array is returned.

Codes endpoint is accessible at https://edgeryders.eu/administration/annotator/codes.json
Codes can be filtered by creator like this: https://edgeryders.eu/administration/annotator/codes.json?creator_id=3323
Request info about a single code with its ID: https://edgeryders.eu/administration/annotator/codes/13.json
