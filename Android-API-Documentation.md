***

- **host:**
  - i.instagram.com

- **schemes:**
  - https

- **basePath:**
  - /api/v1/

- **produces:**
  - application/json

***

## qe/sync/

< Returns csrf and mid cookies. >

- path:
  - qe/sync/

- method: 
  - POST

- request-headers:
  - x-ig-connection-type: WIFI
  - x-ig-capabilities: 3QI=
  - accept-language: nl-NL
  - content-type: application/x-www-form-urlencoded; charset=UTF-8
  - user-agent: Instagram 9.2.5 Android (21/5.0.2; 480dpi; 1080x1920; HTC/htc; HTC One; m7; m7; nl_NL)
  - accept-encoding: gzip, deflate

- request-cookies:
  - None

- request-parameters:
  - None

- request-data:
  - signed_body: \<hash\>.{"id":"\<_uuid\>","experiments":"\<expirements\>"}
  - ig_sig_key_version: 4


## accounts/create/

< Creates account. >

- path:
  - accounts/create/

- method: 
  - POST

- request-headers:
  - x-ig-connection-type: WIFI
  - x-ig-capabilities: 3QI=
  - accept-language: nl-NL
  - content-type: application/x-www-form-urlencoded; charset=UTF-8
  - user-agent: Instagram 9.2.5 Android (21/5.0.2; 480dpi; 1080x1920; HTC/htc; HTC One; m7; m7; nl_NL)
  - accept-encoding: gzip, deflate

- request-cookies:
  - mid: \<mid token\>
  - csrftoken: \<csrftoken\>

- request-parameters:
  - None

- request-data:
  - signed_body: \<hash\>.{"allow_contacts_sync": "true","phone_id":"\<uuid\>","_csrftoken":"\<csrftoken\>","username":"\<username\>","first_name":"\<full name\>","guid":"\<uuid\>","device_id":"android-\<16 char hex\>","email":"\<email\>","force_sign_up_code":"","waterfall_id":"\<uuid\>","qs_stamp":"","password":"\<password\>"}
  - ig_sig_key_version: 4
