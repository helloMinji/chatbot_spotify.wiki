
- artist id값 필요!   
: Search ARI request 값에서 id 가져오기

- paging object
  - href: request한 url
  - item: request data list ⭐ 
  - limit
  - next: 다음 정보를 위한 url ⭐ 
  - offset: 시작점
  - total: 전체 앨범 수

![blank](https://user-images.githubusercontent.com/41939828/109697612-c8ab8f80-7bd1-11eb-9e97-dfe27ec7d412.JPG)

## Spotify Albums API

``` python
    r = requests.get("https://api.spotify.com/v1/artists/3Nrfpe0tUJi4K4DXYWgMUX/albums", headers=headers)
    # 3Nrfpe0tUJi4K4DXYWgMUX : id값

    raw = json.loads(r.text)

    total = raw['total']
    offset = raw['offset']
    limit = raw['limit']
    next = raw['next']

    albums = []
    albums.extend(raw['items'])    # 현재까지 가져온 item을 albums 리스트에 추가
```
    
limit default가 20이므로, 그보다 많은 데이터를 가져오기 위해서는 아래의 과정이 필요하다.    
    
``` python
## 100개 추출하는 경우

    count = 0
    while count < 100 or not next:

        r = requests.get(raw['next'], headers=headers)   # 위와 다른 r. 새로운 요청을 했기 때문에 offset부터 새로 추출!
        raw = json.loads(r.text)
        next = raw['next']
        print(next)

        albums.extend(raw['items'])
        count = len(albums)

    print(len(albums))
```