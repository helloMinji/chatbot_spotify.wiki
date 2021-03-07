- 필요한 패키지 불러오기
``` python
import sys
import requests
import base64
import json
import logging
```

- spotify API 연결을 위한 key (spotify API site dashboard에서 확인 가능)
``` python
client_id = "@@@"
client_secret = "@@@"
```
![blank](https://user-images.githubusercontent.com/41939828/109697612-c8ab8f80-7bd1-11eb-9e97-dfe27ec7d412.JPG)

## Get Access token
- 상세한 설명은 https://developer.spotify.com/documentation/general/guides/authorization-guide/#client-credentials-flow 참고
- api 사용을 위한 access token이 3600초마다 만료되기 때문에 함수 정의

![6 3_1](https://user-images.githubusercontent.com/41939828/109698205-82a2fb80-7bd2-11eb-97cb-73810e54b8b1.JPG)

> endpoint
``` python
def get_headers(client_id, client_secret):

    endpoint = "https://accounts.spotify.com/api/token"
```
> id와 secret key를 base64로 encoding
``` python
    encoded = base64.b64encode("{}:{}".format(client_id, client_secret).encode('utf-8')).decode('ascii')
```
> format
``` python
    headers = {
        "Authorization": "Basic {}".format(encoded)
    }
```
>  POST 요청 시 요구되는 body parameter
``` python 
    payload = {
        "grant_type": "client_credentials"
    }
```
> 요청  &  json.loads로 dict 변환 후 key에 맞는 value값 return -> access token
``` python
    r = requests.post(endpoint, data=payload, headers=headers)
    # r은 dict 형태의 "str"
    access_token = json.loads(r.text)['access_token']
```
![6 3_2](https://user-images.githubusercontent.com/41939828/109698299-9e0e0680-7bd2-11eb-985b-ed2dd90bac8c.JPG)
> format  &  return
``` python
    headers = {
        "Authorization": "Bearer {}".format(access_token)
    }

    return headers
```