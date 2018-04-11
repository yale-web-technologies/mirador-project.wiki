## Overview

The following are steps/checklists for each component. It isn’t crucial but for the interest of dependencies and testability, the work should probably follow this order:

1. Image server
1. Annotation server
1. Mirador application
1. Drupal portal

## Project Search Portal - Drupal

### Migration steps

* Needed: 
  * Apache server with PHP 5.6
  * MySQL database
* Import DB dump into MySQL database.
* Put Drupal code and Drupal media files into Apache/PHP webserver.
* Install Drush (for Drupal 7) on the Apache/PHP webserver.
* Update database connection string in sites/default/settings.php
* If you need user logins for the website, create an admin user account using Drush on the CLI.  Command for user creation - https://gist.github.com/ecorson/2292564. 
* If you decide to user 3rd party OAuth authentication, add your own keys at <hostname>/admin/config/people/hybridauth.
* If not hosting on Acquia, a Search Server needs to be added to the configuration.  Go to <hostname>/admin/config/search/search_api/add_server to add the new class.  Give it a title and select Solr service as the service class. Once this is selected, the credentials screen will appear below. Enter the Solr path, credentials and click the Create Server button. Once this has been added, go to <hostname>/admin/config/search/search_api/index/acquia_solr_index/edit. Select the new Solr Server you created in the Server dropdown and click Save settings.
* Update the annotation import URLs. Go to <hostname>/import/annotations and enter the Annotation import URL into the URL field. Make sure the endpoint URL exists and has a working annotation feed. Click Import. Do the same thing for the Annotation Resources import at <hostname>/import/annotation_resources.  If the Click Import button is not there, but a greyed out button with the text of Importing (%) is present, click on the upper right hand tab that says unlock.  Then click the Unlock button on that page and it will allow you to enter an import URL now.

### Yale Tasks

* Provide database dump. - Harry Shyket
* Provide code dump - Harry Shyket
* Provide media files dump  - Harry Shyket
* Provide locations where credentials need to be modified - Harry Shyket

## Search - Solr

* Migration steps
  * Needed
    * If not using Acquia hosting, a Solr server with Solr 3.5 or higher is needed.
* Yale Tasks
  * Provide Solr config files. This is also available at <hostname>/admin/config/search/search_api/server/acquia_solr_server/files

## Image Server (Loris)

* Is a 3rd party app: https://github.com/loris-imageserver/loris 
* Current location:https://images.lifeofthebuddha.yale.edu 
* Sample URLs: 
  * https://images.lifeofthebuddha.yale.edu/loris/lotb:A2_5.jp2/full/228,/0/default.jpg
  * https://images.lifeofthebuddha.yale.edu/loris/lotb:A2_5.jp2/info.json 
* Configuration
  * Image storage
    * Current: Amazon S3
    * Can be configured to use other types of storage, including local file system.
  * Note: Currently hard-coded to return “https://…” (vs. http://) service URL in the info.json responses it returns. Should be reverted if the server isn’t set up for https (SSL).
* Handover: We can provide 
  * a dump of the installed Loris code
  * the (currently) two images served by the image server

## Mirador Application

* Location: https://life-of-the-buddha-rails.herokuapp.com 
* Source code: https://github.com/yale-web-technologies/mirador_rails 
* Framework: Ruby on Rails
* Current platform: Heroku
* Database: PostgreSQL (but should be no problem being another relational DB, e.g. MySQL)
  * There are some red herrings (obsolete fields) in configuration data - can be discussed later.
* Manifest: https://s3.amazonaws.com/images.lifeofthebuddha.yale.edu/manifests/LOTB.json 
  * It has to be modified to reflect the new URL of the image server and to be downloadable by this application.
* Authentication: CAS or Google - only need to be authenticated in order to add/edit/delete annotations from the app.

## Mirador
* Language: JavaScript
* Served from “Mirador Application”
* Source: https://github.com/yale-web-technologies/yale-mirador 
* Deployment
  * The current code is committed as part of the Mirador Application so you don’t need to do anything unless you need to modify this code.
  * In case the code has to be modified, you need to build this project first, and then run bin/install-mirador.sh from Mirador Application. Note: update SRC_DIR in that script first.

## Annotation Server
* Location: http://mirador-annotations-lotb.herokuapp.com 
* Source code: https://github.com/yale-web-technologies/mirador-annotations
* Framework: Ruby on Rails
* Database: PostgreSQL
* Search feed
  * Three rake tasks run once everyday to upload data dumps to an S3 storage  (see lib/tasks/feed_for_search.rake)
    * `feed_for_search:bounding_boxes`
    * `feed_for_search:annos_no_resource`
    * `feed_for_search:annos_resource_only`
  * The Drupal portal then imports those dump files to populate its Solr index.


