# 4주차
# 목차
* 준비물
* 블루투스 통신 방식
* (실습) 클래식 방식 데이터 송수신
* 무선 통신
* (실습)BLE 방식 데이터 송수신
* 후기

# 준비물
ESP32, ESP32 확장 실드, RGB LED, 휴대폰

# 블루투스 통신방식
블루투스 통신은 무선 통신 기술 중 하나로, 짧은 거리에서 전자 기기들이 서로 통신할 수 있게 해준다. 이를 통해 스마트폰, 컴퓨터, 헤드셋, 스피커 등 다양한 기기들이 서로 정보를 주고받을 수 있다. 블루투스는 저전력으로 동작하며 대부분의 전자 기기에서 지원되고 있다.IOT 시스템에서 블루투스는 IoT 장치들 간의 통신, 데이터 전송, 게이트웨이 연결 및 사용자 인터페이스 등 다양한 역할을 수행하여 IoT 시스템의 효율성과 편의성을 증진시켜준다.

# (실습) 클래식 방식 데이터 송수신
1. 파일 → 예제 → BluetoothSerial → SerialToSerialBT 예제를 열어준다.
![1](https://github.com/gisunghong/SmartDevice/assets/105280767/bcb8773d-6226-4099-acdb-f0de9ebe6d62)

2. 예제에서 색칠한 부분에서 이름을 바꾸어 준다. EX)HONG-BT-Slave
![2](https://github.com/gisunghong/SmartDevice/assets/105280767/5d74f9f9-4401-4252-bdc8-f96bfcda49cc)

3. 구글 플레이 스토어에서 Serial Bluetooth terminal를 설치한다.

![3](https://github.com/gisunghong/SmartDevice/assets/105280767/b1847cc4-8c98-40cd-b316-99cdfc93bffe)

4. 스마트폰의 블루투스설정에서 “자신이 설정한 이름”을 찾아 등록해줍니다.
![4](https://github.com/gisunghong/SmartDevice/assets/105280767/3757924c-e47c-4ec1-90bb-268e55bc3e40)

5. 앱에 들어간 후 자신이 설정한 이름의 블루투스와 연결한다.
![5](https://github.com/gisunghong/SmartDevice/assets/105280767/02a25604-7e90-495a-8b0b-a8be097e2f22)

6. 스마트폰과 기기의 속도를 맞춰준 후 대화를 시도해본다.
![KakaoTalk_20240327_145755941](https://github.com/gisunghong/SmartDevice/assets/105280767/8d0a7e9d-f59e-46be-8184-a0cbce93bad6)
![KakaoTalk_20240327_145755941_01](https://github.com/gisunghong/SmartDevice/assets/105280767/04c294ef-61b0-4d40-a417-3c197a938d1b)

### 실수한점
처음에 양쪽 기기의 속도를 맞춰 주지 않다 보니 양쪽 기기에서 대화가 진행되지 않았다. 다시 속도를 맞춰주니 문제가 해결되었다.

# 무선통신
무선통신이란 전자기파를 이용한 통신 방법과 사람의 가청주파수를 넘는(들을 수 없는) [초음파]영역을 이용한 통신 방법으로, 일반 신호(사람 목소리 등)를 고주파와 합성하여 **전파**를 통해 전송하고 수신 측에서 이렇게 받은 고주파 신호를 처리하여 다시 원래의 신호로 바꾸는 방법을 말한다.넓은 의미의 무선 통신은 적외선을 이용하는 텔레비전 리모콘과 같이 수 미터 이내에서 작동하는 것에서부터 위성 통신과 같이 수천 킬로미터 떨어진 곳에서 이루어지는 것까지 다양하다. 전파를 이용하는 "Radio Communication"은 일반적으로 "무선통신"이라 불리지만 그 외에 적외선,가시광선 등 (레이저, LED 등)을 이용한 광무선통신, 음파 또는 초음파를 이용한 음향통신도 광의의 무선통신에 속한다.

## 블루투스간의 통신(그림)
![1](https://github.com/gisunghong/SmartDevice/assets/105280767/2e133a53-d701-4312-8306-d01b3e64edc7)

# 실습1
## 코드
![2](https://github.com/gisunghong/SmartDevice/assets/105280767/2fdb1d7e-a860-45b7-b25e-695828089f7c)
![3](https://github.com/gisunghong/SmartDevice/assets/105280767/85386aae-a667-4699-82bb-c64f0af407eb)

## 결과
https://github.com/gisunghong/SmartDevice/assets/105280767/885aff1a-7d16-4dfa-89e5-7b707c2da375

# 실습2
1. 코드
![4](https://github.com/gisunghong/SmartDevice/assets/105280767/adf1d786-8cfe-4b3e-8c5c-8f45b1960116)
2. 실행결과를 "nRF Connect for Mobile”APP을 설치하여 확인해 본다.
![KakaoTalk_20240327_163109974](https://github.com/gisunghong/SmartDevice/assets/105280767/d7f7751e-d687-4ad7-ac01-a78c7db95340)

# 후기
오늘은 조금 재미있는 내용들을 많이 배워 좋다. 처음으로 블루투스의 원리에 대하여 자세하게 배웠으며, 우리가 사용하는 통신에 어떠한 장비들이 사용되고 있는지, 또 왜 그 장비들을 사용하고 있는지 까지 잘 알수 있었다. 위에 3개중 2개의 실습은 성공적으로 끝난거 같으나, 마지막 실습은 저것이 맞는것인지 잘 모르겠다. 계속해서 인터넷에 찾아보면서 내가 한 실험이 맞는 것인지 찾아 보아야겠다.


