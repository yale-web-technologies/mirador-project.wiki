# Hosting the Yale extension to Mirador

Currently we are hosting our Mirador forked instance on a Ruby on Rails app. In the near future we may switch to Drupal for hosting the JavaScript application, or we may be using Drupal and Ruby on Rails in parallel.

## Passig Parameters to Server

### Via URL

| Query Param | Description |
| --- | --- |
| room_id | Room ID (db id) |
| manifest | Manifest ID (db id) |

Example:
```
/mirador?manifest=1&room_id=1
```

## Passing Parameters to JavaScript

### Via Cookies

| Name | Value | Description |
| --- | --- | --- |
| loggedIn | "true", "false" | Whether the user is logged in or not |
| isEditor | "true", "false" | Whether the user has privilege to create/update/delete annotations |

### Via API

To retrieve server settings with an Ajax call (the URL is currently hardcoded):

```
/api/settings/room_id=2
```
Data returned: tag hierarchy (from db), Firebase settings (from db and ENV)

### Via HTML Attributes

| Element | Attribute | Description |
| --- | --- | --- |
| div#{{id}} | room_id | Database ID of the room |
| div#{{id}} | manifest_url | URL of the manifest |
| div#{{id}} | endpoint_url | URL of annotation endpoint |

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

## Packaging
