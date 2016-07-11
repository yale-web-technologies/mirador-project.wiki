# Faculty Projects
* [Ten Thousand Rooms](http://tenthousandrooms.yale.edu/)
* [The Life of the Buddha](http://campuspress.yale.edu/lifeofthebuddha/)

# Key Concepts and Issues
## Annotation Windows
The Mirador core has a layout called `workspace` which can host multiple windows but the window is wired to host a canvas and is not resizable nor reposition-able. We attempted initally to create a new type of window for annotations inside the existing workspace but for the moment it seemed too risky so we then took the approach of embedding the Mirador instance of our own layout manager and create other types of windows outside the Mirador core. We are using a third-party library ([Golden Layout](https://www.golden-layout.com/)) to manage the windows.

## Annotation Layers
## Annotation of Annotation
## Annotation Targeting Multiple Canvases
## Annotation Ordering
## Annotation Hierarchy

# Embedding Mirador
We have taken the approach of embedding Mirador core as an HTML `div` element (as opposed to `iframe`). A demo site is set up at http://mirador-demo.iiif.yale.edu.

## Accessing the Core
Issues in accessing the core from the embedding environment can be inferred from the `MiradorProxy` code at https://github.com/yale-web-technologies/mirador_rails/blob/master/app/assets/javascripts/mirador_embed/mirador-proxy.js as we keep the interfacing code in this file.

## Style Override

## Non-Core Concerns
Embedding issues specific to "Yale" extensions are documented at [Hosting Mirador](https://github.com/yale-web-technologies/mirador-project/wiki/Hosting-Mirador).

# Modification of the Core

