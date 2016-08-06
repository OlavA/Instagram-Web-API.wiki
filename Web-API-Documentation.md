***

- **host:**
  - www.instagram.com

- **schemes:**
  - https

- **basePath:**
  - /

- **produces:**
  - application/json
  - text/html

***

## accounts/web_create_ajax/

< Creates account on successful response. >

- path:
  - accounts/web_create_ajax/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920

- request-parameters:
  - None

- request-data:
  - email: ...
  - password: ...
  - username: ...
  - first_name: ...


### responses:

- successful response:
  - status code: 200
  - content-type: application/json
  - message: `{"status": "ok", "account_created": true}`

- error response (example):
  - status code: 200
  - content-type: application/json
  - message: `{"status": "ok", "errors": {"username": ["Sorry, that username is taken."], "first_name": ["Ensure this value has at most 30 characters (it has 55)."], "password": ["Create a password at least 6 characters long."], "email": ["Another account is using ... ."]}, "account_created": false}`, `{"status": "ok", "errors": {"ip": ["The IP address you are using has been flagged as an open proxy. If you believe this to be incorrect, please visit http://help.instagram.com/"]}, "account_created": false}` 

## accounts/web_create_ajax/attempt/

< Checks if request data is valid for account creation. >

- path:
  - accounts/web_create_ajax/attempt/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920

- request-parameters:
  - None

- request-data:
  - email: ...
  - password: ...
  - username: ...
  - first_name: ...


## accounts/web_change_profile_picture/

< Uploads and sets profile picture. Uploaded using multipart form-data. >

- path:
  - accounts/web_change_profile_picture/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: multipart/form-data; boundary=\<form boundary\>
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - profile_pic: \<file_name, file\>


## accounts/activity/

< Retrieves activity feed as shown on dashboard. >

- path:
  - accounts/activity/

- method: 
  - GET

- request-headers:
  - user-agent: ...
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, sdch, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - __a: 1

- request-data:
  - None


## accounts/edit/

< Retrieves current profile details. >

- path:
  - accounts/edit/

- method: 
  - GET

- request-headers:
  - user-agent: ...
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, sdch, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - __a: 1

- request-data:
  - None


## accounts/edit/

< Updates profile details. >

- path:
  - accounts/edit/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - first_name: ...
  - email: ...
  - username: ...
  - phone_number: ...
  - gender: 1 | 2 | 3
  - biography: ...
  - external_url: ...
  - chaining_enabled: on | off


## accounts/logout/

< Logout. >

- path:
  - accounts/logout/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - upgrade-insecure-requests: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - csrfmiddlewaretoken: \<csrftoken\>


## accounts/login/ajax/

< Login. >

- path:
  - accounts/login/ajax/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - username: ...
  - password: ...


## web/friendships/{uid}/follow/

< Follow user by uid. >

- path:
  - web/friendships/{uid}/follow/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - None


## web/friendships/{uid}/unfollow/

< Unfollow user by uid. >

- path:
  - web/friendships/{uid}/unfollow/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - None


## web/likes/{media-id}/like/

< Like media by media-id. >

- path:
  - web/likes/{media-id}/like/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - None


## web/likes/{media-id}/unlike/

< Unlike media by media-id. >

- path:
  - web/likes/{media-id}/unlike/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - None


## web/comments/{media-id}/add/

< Comment on media by media-id. >

- path:
  - web/comments/{media-id}/add/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - comment_text: nice


## web/comments/{media-id}/delete/{comment-id}/

< Delete comment by comment id. >

- path:
  - web/comments/{media-id}/delete/{comment-id}/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - None


## web/topsearch/

< Standard search function using {query} and context. >

- path:
  - web/topsearch/

- method: 
  - GET

- request-headers:
  - user-agent: ...
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, sdch, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - context: blended | hashtags | users | places
  - query: {query}
  - rank_token: ???

- request-data:
  - None


## query/
< Query to fetch nodes / data such as media, followers, following etc. >

- path:
  - query/

- method: 
  - POST

- request-headers:
  - origin: https://www.instagram.com
  - x-instagram-ajax: 1
  - user-agent: ...
  - content-type: application/x-www-form-urlencoded
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - x-csrftoken: ...
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - q: query <- detailed explenation.
  - ref: explore::sul | users::show | media::show | feed::show | tags::show


## {username}/

< Get user / profile data in json format. >

- path:
  - {username}/

- method: 
  - GET

- request-headers:
  - user-agent: ...
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, sdch, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - __a: 1

- request-data:
  - None


## p/{shortcode}/

< Get media data in json format. >

- path:
  - p/{shortcode}/

- method: 
  - GET

- request-headers:
  - user-agent: ...
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, sdch, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - __a: 1

- request-data:
  - None


## explore/tags/{query}/

< Get explore-page data for {query} in json format. >

- path:
  - explore/tags/{query}/

- method: 
  - GET

- request-headers:
  - user-agent: ...
  - accept: \*/\*
  - x-requested-with: XMLHttpRequest
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, sdch, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - __a: 1

- request-data:
  - None


## challenge/

< Retrieves phone verification page. >

- path:
  - challenge/

- method: 
  - GET

- request-headers:
  - user-agent: ...
  - accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
  - upgrade-insecure-requests: 1
  - referer: https://www.instagram.com/
  - accept-encoding: gzip, deflate, sdch, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - None


## challenge/

< Submit phone or response code depending on verification step. >

- path:
  - challenge/

- method: 
  - POST

- request-headers:
  - user-agent: ...
  - accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
  - upgrade-insecure-requests: 1
  - content-type: application/x-www-form-urlencoded
  - referer: https://www.instagram.com/challenge/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - csrfmiddlewaretoken: ...
  - phone_number: ... | response_code: ...


## challenge/reset/

< Reset phone number in phone verification. >

- path:
  - challenge/reset/

- method: 
  - POST

- request-headers:
  - user-agent: ...
  - accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
  - upgrade-insecure-requests: 1
  - content-type: application/x-www-form-urlencoded
  - referer: https://www.instagram.com/challenge/
  - accept-encoding: gzip, deflate, br
  - accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920
  - s_network: 
  - ds_user_id: ...
  - session_id: ...

- request-parameters:
  - None

- request-data:
  - csrfmiddlewaretoken: ...

***

## Error Responses

- Status code: 403
  - context: Rate limit. 
  - content-type: text/html
  - example: `Too many requests. Try again later.`

- Status code: 400
  - context: Soft block.
  - content-type: text/html
  - example: `It looks like you were misusing this feature by going too fast. You’ve been temporarily blocked from using it.`

- Status code: 400
  - context: Feature block on specific media.
  - content-type: text/html
  - example: `Too many ...` | `Unable to ...`

- Status code: 400
  - context: Checkpoint triggered.
  - content-type: application/json
  - example: `{"status": "fail", "lock": false, "message": "checkpoint_required", "checkpoint_url": "https://www.instagram.com/challenge/"}`