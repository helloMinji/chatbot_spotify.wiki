## DynamoDB
- noSQL
- 구조를 정의하지 않고도 데이터 저장이 가능: 유연성
- 필드의 지속적인 추가도 가능
- AWS에서 생성 (생성방법: 블로그 주소)

![image](https://user-images.githubusercontent.com/41939828/109697612-c8ab8f80-7bd1-11eb-9e97-dfe27ec7d412.JPG)

## Connect DB
- 필요한 패키지 불러오기
``` python
import boto3
```
파이썬에서 dynamodb를 쓰기 위한 sdk(패키지).          
aws configure를 통해 이미 세팅한 것을 불러와서 바로 연결시켜준다.
> db connect
``` python
def main():
	
    try:
	dynamodb = boto3.resource('dynamodb', region_name='ap-northeast-2',
  		   endpoint_url='http://dynamodb.ap-northeast-2.amazonaws.com')
```
> when db connect failed
``` python
    except:
	logging.error('could not connect to dynamodb')
	sys.exit(1)
```
> 실행 확인 및 main 함수 실행
``` python		
    print('Success')

if __name__=='__main__':
	main()
```