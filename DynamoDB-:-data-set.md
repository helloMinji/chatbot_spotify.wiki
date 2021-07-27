## Insert

(Insert할 데이터를 가져오기 위해 spotify API 사용 위한 코드 추가)
``` python
# spotify api 사용 위한 import 추가
import requests
import base64
import json
import logging
import pymysql
```
``` python
# spotify api 사용 위한 정보 추가
client_id = ""
client_secret = ""


host = ""
port = 
username = ""
database = ""
password = ""
```
``` python
# mysql Connect
	try:
	    conn = pymysql.connect(host=host, user=username, passwd=password, db=database, port=port, use_unicode=True, charset='utf8')
	    cursor = conn.cursor()
	except:
	    logging.error("could not connect to RDS")
	    sys.exit(1)
```
``` python
headers = get_headers(client_id, client_secret)
```
``` python
def get_headers(client_id, client_secret):
        endpoint = "https://accounts.spotify.com/api/token"
        encoded = base64.b64encode("{}:{}".format(client_id, client_secret).encode('utf-8')).decode('ascii')

        headers = {
            "Authorization": "Basic {}".format(encoded)
        }

        payload = {
            "grant_type": "client_credentials"
        }

        r = requests.post(endpoint, data=payload, headers=headers)

        access_token = json.loads(r.text)['access_token']

        headers = {
            "Authorization": "Bearer {}".format(access_token)
        }

        return headers
```

![blank2](https://user-images.githubusercontent.com/41939828/110075844-d24a1880-7dc6-11eb-9156-c90fbe7219b7.png)

#### 1. Table define: dynamodb에서 사용할 table 지정
``` python
	table = dynamodb.Table('top_tracks')

	# 데이터 하나만 가져오기
	cursor.execute('SELECT id FROM artists LIMIT 1')
```

#### 2. API로 데이터 불러오기
``` python
	for (artist_id, ) in cursor.fetchall():

		URL = "https://api.spotify.com/v1/artists/{}/top-tracks".format(artist_id) # endpoint
		params = {
			'country': 'US'
		}

		r = requests.get(URL, params=params, headers=headers)

		raw = json.loads(r.text)
```

#### 3. Insert
``` python
		for track in raw['tracks']:
```
> key 생성 (artist_id: 위의 for문에서)
``` python
			data = {
				'artist_id': artist_id
			}
```
> key에 불러온 트랙정보를 붙인다: data가 key + track이 된다
``` python
			data.update(track)
```
> **⭐Insert** (single item)
``` python
			table.put_item(
				Item=data
			)
```
> **⭐Insert** (using batch)
``` python
			with table.batch_writer() as batch:
				batch.put_item(
			 	Item=
			)
``` 

![blank](https://user-images.githubusercontent.com/41939828/109697612-c8ab8f80-7bd1-11eb-9e97-dfe27ec7d412.JPG)

