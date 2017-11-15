
## Architecture Diagram

![lotb-arch](https://user-images.githubusercontent.com/86015/32856200-1c3094ae-ca12-11e7-9764-59d17a6961bd.png)

## Components

### Drupal Portal

http://lifeofthebuddha.yale.edu

* Hosted in [Acquia](https://www.acquia.com/) cloud. 
* Connected to Acquia Solr service.
* Contains link to the Mirador Server (either through main screen or search results).

### Mirador Server

http://mirador.lotb.yale.edu 
* Hosted in Heroku
* Hosts the Yale-Mirador viewer client (JavaScript).
* Source repository: https://github.com/yale-web-technologies/mirador_rails

### Yale Mirador
* JavaScript client code for the project.
* Depends on Mirador-y.
* Source repository: https://github.com/yale-web-technologies/yale-mirador

### Mirador-y
* A fork of [IIIF Mirador](https://github.com/ProjectMirador/mirador) that contains minimal custom modifications. Merging with the latest Mirador regularly.
* Source repository: https://github.com/yale-web-technologies/mirador-y

### Annotation Server
* Hosted in Heroku
* Source repository: https://github.com/yale-web-technologies/mirador-annotations

### Image Server
* Hosted in Amazon EC2 cloud
* It's a [Loris](https://github.com/loris-imageserver/loris) server configured to store image files on Amazon S3.

## Useful Links
* IIIF: http://iiif.io
* Awesome IIIF: https://github.com/IIIF/awesome-iiif
* Mirador: http://projectmirador.org/