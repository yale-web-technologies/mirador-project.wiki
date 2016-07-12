# Hosting the Yale extension to Mirador

Currently we are hosting our Mirador forked instance on a Ruby on Rails app. In the near future we may switch to Drupal for hosting the JavaScript application, or we may be using Drupal and Ruby on Rails in parallel.

## How Server Gets Parameters

### Via URL

| Query Param | Description |
| --- | --- |
| room_id | Room ID (db id) |
| manifest | Manifest ID (db id) |

Example:
```
/mirador?manifest=1&room_id=1
```

### From Environment Variables

| Name | Value | Description |
| --- | --- | --- |
| GOOGLE_APP_ID | | App ID for Google login |
| GOOGLE_APP_SECRET | | App secret for Google login |
| USE_ANALYTICS | "yes", "no" | Whether Google Analytics tracking code is to be embedded in each page |
| FIREBASE_API_KEY | | |
| FIREBASE_AUTH_DOMAIN | | |
| FIREBASE_DATABASE_URL | | |
| FIREBASE_STORAGE_BUCKET | | |

### From Database
| Table | Column | Description |
| --- | --- | --- |
| admin_settings | site_name | Site Name (e.g. Ten Thousand Rooms) |
| admin_settings | landing_path | Initial path to load (for "single room" apps) |
| admin_settings | endpoint_url | URL of annotation endpoint. If "firebase", use Firebase instead, for demo site |
| admin_settings | maintenance_mode | true, false |
| admin_settings | maintenance_message | |
| admin_settings | disable_authentication | Allow everyone to modify annotations (for demo site) |
| admin_rooms | machine_name | URL path |
| admin_rooms | title | |
| admin_rooms | weight | Numeric value for ordering |
| admin_rooms | tag_hierarchy | JSON definition of hierarchy of tags for generating a tree of annotations |
| admin_manifests | room_id | |
| admin_manifests | title | |
| admin_manifests | url | |
| admin_manifests | weight | |
| admin_user_roles | netid | |
| admin_user_roles | email | |
| admin_user_roles | first_name | |
| admin_user_roles | last_name | |
| admin_user_roles | role | |

## How JavaScript Gets Parameters from Server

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

## Packaging
