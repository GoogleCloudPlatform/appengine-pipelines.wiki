# Overview
The Google App Engine Pipeline API connects together complex, time-consuming workflows (including human tasks). The goals are flexibility, workflow reuse, and testability. A primary use-case of the API is connecting together various App Engine MapReduces into a computational pipeline.

# Status
This project is open source and community-supported. Please join the [mailing list](http://groups.google.com/group/app-engine-pipeline-api) to ask questions. 
There are implementations in both Python and Java.

# Getting Started
* Read the Getting Started guides for [Python](https://github.com/GoogleCloudPlatform/appengine-pipelines/wiki/Python) and [Java](https://github.com/GoogleCloudPlatform/appengine-pipelines/wiki/Java) to learn about the Pipeline API
* Take a look at the [Python](https://github.com/GoogleCloudPlatform/appengine-pipelines/tree/master/python/demo) or [Java](https://github.com/GoogleCloudPlatform/appengine-pipelines/tree/master/java/example/src/com/google/appengine/tools/pipeline/demo) examples 

# Tutorial
[A series of articles explaining the Python Pipeline API in tutorial fashion.](http://sookocheff.com/series/pipelines-api/)

# Screenshots
The Pipeline library includes a UI for debugging, which shows:
* Status of the pipeline
* Values of all parameters and returned values
* Spawned children
* Status message and links to consoles

Here is an example of a running pipeline with example console:

![Status console](http://appengine-pipeline.googlecode.com/svn/images/status_links.png)

A Pipeline where all elements have completed

![Completed job](http://appengine-pipeline.googlecode.com/svn/images/all_complete.png)