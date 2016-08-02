Welcome to the Instagram-Web-API wiki!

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

< Logout. >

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
