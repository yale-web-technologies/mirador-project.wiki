# Hosting the Yale extension to Mirador

Currently we are hosting our Mirador forked instance on a Ruby on Rails app. In the near future we may switch to Drupal for hosting the JavaScript application, or we may be using Drupal and Ruby on Rails in parallel.

## Passing Parameters to JavaScript

### Cookies

| Name | Value | Description |
| --- | --- | --- |
| loggedIn | "true", "false" | Whether the user is logged in or not |
| isEditor | "true", "false" | Whether the user has privilege to create/update/delete annotations |


### API

### HTML Attributes

## Loading a Manifest

The room ID and the manifest ID should be passed to bring up a Mirador instance.

```
http://mirador.example.org/mirador?manifest=1&room_id=1
```

## Environment Variables

| Name | Description |
| --- | --- |
| GOOGLE_APP_ID | App ID for Google login |
| GOOGLE_APP_SECRET | App secret for Google login |
| USE_ANALYTICS | `yes` if Google Analytics tracking code is to be embedded in each page |
 
## Database Settings
| Table | Column | Description |
| --- | --- | --- |
| admin_rooms | machine_name | URL path |
| admin_rooms | weight | Numeric value for ordering |
| admin_rooms | tag_hierarchy | JSON definition of hierarchy of tags for generating a tree of annotations |

