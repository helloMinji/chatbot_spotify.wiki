- 필요한 패키지 불러오기
``` python
import pymysql
```

- DB 연결을 위한 세팅 : AWS - RDS에서 해당 값 확인
![10 1](https://user-images.githubusercontent.com/41939828/109708360-a8360200-7bde-11eb-809f-f3f11dc3439b.JPG)
```
host = 
port = 
username = # AWS RDS 생성 시 설정한 값
database = # AWS RDS 생성 시 설정한 값 (db명)
password = # AWS RDS 생성 시 설정한 값
``` 

![image](https://user-images.githubusercontent.com/41939828/109697612-c8ab8f80-7bd1-11eb-9e97-dfe27ec7d412.JPG)

## Connect DB
``` python
def main():

    try:
```
> db connect
``` python
        conn = pymysql.connect(host, user=username, passwd=password, db=database, port=port, use_unicode=True, charset='utf8')
```
:bulb: **host → host=host**
: 오류가 생겨서 이렇게 변경하니 성공!     

> 연결된 db와의 상호작용을 위해 cursor setting
``` python
        cursor = conn.cursor()
```
> when db connect failed
``` python
    except:
        logging.error("could not connect to rds")
        sys.exit(1)
```
> cursor가 있어야 query문 실행이 가능한 것!
``` python
    cursor.execute("SHOW TABLES")
    print(cursor.fetchall())

    print("success")

    ### 기존 코드 ( header ~~~ )
```
### cursor method
- execute : 실행   
- fetchall : 모든 데이터를 한꺼번에 가져올 때
- fetchone : 한 번 호출에 하나의 행만 가져올 때
- fetchmany(n) : n개만큼의 데이터를 가져올 때