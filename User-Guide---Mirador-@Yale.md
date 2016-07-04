# Overview
This document aims to document mainly the "Yale extension" part of the [IIIF Mirador](https://github.com/IIIF/mirador) framework. For the core functionality, we will try to point to their user guide as it becomes available.

# Manipulating Windows
When the Mirador page loads, there's one default window for images (or pages/canvases).

<img width="320" alt="mirador_one_window_640" src="https://cloud.githubusercontent.com/assets/86015/16527099/cf93c58c-3f82-11e6-9d95-f517aa4b7a32.png">

You can add one or more "annotation window"s By selecting `Window` -> `Add annotation window`.

<img width="320" alt="add_annotation_window" src="https://cloud.githubusercontent.com/assets/86015/16527769/bd7e6cae-3f86-11e6-970c-51dcf706796f.png">

Then you have multiple windows on the web page. You can resize them by dragging the borders or re-position them by dragging around the tabs.

<img width="640" alt="windows_layout" src="https://cloud.githubusercontent.com/assets/86015/16528634/1025e4dc-3f8c-11e6-8b18-7417ee52a6b3.gif">

# Annotation Window

## Annotating an annotation

<img width="320" alt="annotate_anno_640" src="https://cloud.githubusercontent.com/assets/86015/16569896/345b85f2-420a-11e6-8220-ade3693a577b.png">

To create an annotation on another annotation (as opposed to an annotation on a canvas fragment), select `Action` -> `Annotate` and an annotation editor will pop up.

# Constraints
The slot menu lets you create multiple "core" windows and load different images in them but the Yale extension (as of July 2016) assumes there will be only one "image window". So the use of the slot menu is generally not encouraged, except for the single purpose of visually comparing two images.

<img width="220" alt="slot menu" src="https://cloud.githubusercontent.com/assets/86015/16454271/05a9b0b0-3dde-11e6-829b-fd79b3a306f0.png">