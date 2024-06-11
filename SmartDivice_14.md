# 카카오톡으로 토양센서값 전송하기

# 준비물
ESP32, ESP32 확장 실드, 토양 습도 센서

# 실습과정
## 회로 연결
![1](https://github.com/gisunghong/SmartDevice/assets/105280767/9007e455-82f3-4621-8bb5-5598bc3f372a)
## 토양 센서값 읽기
![2](https://github.com/gisunghong/SmartDevice/assets/105280767/2360e2c0-553a-4e90-9e48-d110d85a4f07)
시리얼 모니터를 통해 센서 값이 출력된다.
토양에 있는 두 개의 탐침이 전류를 통과시키고 저항 변화가 측정된다.
토양 수분이 높으면 저항이 낮아지고 센서값은 크게 나타나고, 그 반대의 경우도 마찬가지다.

## 카카오톡 앱 설정
1. 카카오톡 개발자 사이트 가입 (https://developers.kakao
![3](https://github.com/gisunghong/SmartDevice/assets/105280767/aa697531-003d-434a-b83e-cb246077ac96)
.com)

2. 앱 등록 및 정보설정하기
1) 애플리케이션 추가하기
2) REST API 키 복사해 두기
![4](https://github.com/gisunghong/SmartDevice/assets/105280767/e43e09a3-3142-4f36-a6a8-c7ac7b46e894)
3) Web 플랫폼 등록
![5](https://github.com/gisunghong/SmartDevice/assets/105280767/755d8ce6-1327-4b0b-ace7-13702a173c02)
4) 사이트 도메인 등록
![6](https://github.com/gisunghong/SmartDevice/assets/105280767/6bfb04d3-0a4b-4589-803e-74413c2893ca)
5) 카카오톡 로그인 활성화
6) Redirect URL에 “https://www.example.com/oauth”를 저장
![7](https://github.com/gisunghong/SmartDevice/assets/105280767/3d76aab1-a449-419e-8b70-7626031bf23b)
7) “동의항목” 메뉴 -> “카카오톡 메시지 전송” 항목 설정, “선택 동의”로 선택 저장
![8](https://github.com/gisunghong/SmartDevice/assets/105280767/d589d798-a429-4881-8490-72263602d907)

3. Access 토큰 발급 받기
1) Redirect URI로 인가 코드(Authorization code) 전달받기
2) 브라우저 주소창에서 code= 이후의 값을 복사해 둡니다.
![9](https://github.com/gisunghong/SmartDevice/assets/105280767/1b774bd0-ce12-4356-8d6c-735a5a7d82f2)
3) Refresh 토큰 및 Access 토큰 받기

***

방법1. curl 명령
윈도우즈 cmd창을 열어 명령 프롬프트에 아래 명령어를 입력해 줍니다.
curl -v -X POST "https://kauth.kakao.com/oauth/token" -H "Content-Type: application/x-www-form-urlencoded"
-d "grant_type=authorization_code" -d "client_id=${REST_API_KEY}" --data-urlencode
"redirect_uri=${REDIRECT_URI}" -d "code=${AUTHORIZE_CODE}"

***

방법2. 파이선 코드를 실행한다.

import requests
import json
url = 'https://kauth.kakao.com/oauth/token'
client_id = 'REST API KEY'
redirect_uri = 'https://www.example.com/oauth'
code = 'AUTHORIZATION CODE'
data = {
'grant_type':'authorization_code',
'client_id':client_id,
'redirect_uri':redirect_uri,
'code': code,
}
response = requests.post(url, data=data)
tokens = response.json()
print(tokens)

* 토큰의 종류
![10](https://github.com/gisunghong/SmartDevice/assets/105280767/0a26f0d5-3c61-477f-9708-04c2feb2bf57)

4) 카카오톡 로그인 요청하기

## 코드
![11](https://github.com/gisunghong/SmartDevice/assets/105280767/bed30ca0-74bb-42dc-8d96-1b08520e8af0)
![12](https://github.com/gisunghong/SmartDevice/assets/105280767/ac8b1808-c91e-4b70-8cf6-7758fef235df)
![13](https://github.com/gisunghong/SmartDevice/assets/105280767/ed8c4fd5-f9c8-45fb-bf25-c84a6740cf11)
![14](https://github.com/gisunghong/SmartDevice/assets/105280767/905a95cc-3aa0-4016-a60e-50d15517f7b3)


# 결과 
![image](https://github.com/gisunghong/SmartDevice/assets/105280767/77293a55-69ae-4b4e-9f33-472b378e65b6)

