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

- path:
  - accounts/web_create_ajax/

- method: 
  - POST

- request-headers:
    `origin: https://www.instagram.com`
    `x-instagram-ajax: 1`
    `user-agent: ...`
    `content-type: application/x-www-form-urlencoded`
    `accept: \*/\*`
    `x-requested-with: XMLHttpRequest`
    `x-csrftoken: ...`
    `referer: https://www.instagram.com/`
    `accept-encoding: gzip, deflate, br`
    `accept-language: nl-NL,nl;q=0.8,en-US;q=0.6,en;q=0.4`

- request-cookies:
  - mid: ...
  - csrftoken: ...
  - ig_pr: 1
  - ig_vw: 1920

- request-contents:
  - email: ...
  - password: ...
  - username: ...
  - first_name: ...