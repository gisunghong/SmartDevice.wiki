# 아두이노 클라우드, NTP서버 활용
# 목차
1. 아두이노 클라우드로 온습도 데이터 모니터링
2. NTP서버를 활용한 디지털시계

# 준비물
ESP32, ESP32 확장 실드, 온습도센서, LED모듈, OLED

# 실습(1)
1. 하드웨어 준비
![1](https://github.com/gisunghong/SmartDevice/assets/105280767/4a3b4839-9a76-47e1-bdcb-475b0cdbdb8f)

2. 아두이노 클라우드 설정
* https://cloud.arduino.cc/에 Sign In 한 후에 오른쪽 상단의 메뉴를 통해 Arduino Cloud 사이트로 이동합니다.
![2](https://github.com/gisunghong/SmartDevice/assets/105280767/d49e31e8-34c1-4315-9e79-6d8dcaafac77)


* Thing tab에서 “CREATE THING” 버튼을 클릭합니다.
![3](https://github.com/gisunghong/SmartDevice/assets/105280767/7d9089e1-5565-44b8-9be5-85527b1e7a88)


* 프로젝트의 이름을 입력합니다. 그리고 “ADD VARIABLE” 버튼을 클릭합니다
![4](https://github.com/gisunghong/SmartDevice/assets/105280767/d4511bf3-04b5-4fee-b018-4ad32621a664)


* LED 상태를 제어하기 위한 led_state 변수 추가합니다.
![5](https://github.com/gisunghong/SmartDevice/assets/105280767/3d5d6d1b-ec43-4288-ac27-eeea1166f15d)


* 온습도 센서를 모니터링하기 위한 temperature변수 추가합니다.
![6](https://github.com/gisunghong/SmartDevice/assets/105280767/cee2d1ac-5d85-40f1-882c-3142485e0e7b)


3. 장치 설정
* “Associated Device” 섹션에서 “Select Device” 버튼을 클릭합니다.
![7](https://github.com/gisunghong/SmartDevice/assets/105280767/80e76bc5-99a7-41b1-91c5-c525bef6c913)


* “SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭합니다
![8](https://github.com/gisunghong/SmartDevice/assets/105280767/0e93824b-07a3-40b6-a0a3-bf4c123322af)
![9](https://github.com/gisunghong/SmartDevice/assets/105280767/311567b0-4c5a-48a2-b892-6c4d3e469fb3)


* ESP32를 선택하고 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택한 후 Device의 이름을 정하고 다음으로 진행합니다.
![10](https://github.com/gisunghong/SmartDevice/assets/105280767/b870423e-f46a-4851-82dd-fac5ebba8dae)
![11](https://github.com/gisunghong/SmartDevice/assets/105280767/d82bbf02-c277-4eba-b896-8227d6cf91f8)



* “Device ID”와 “Security Key”를 받게 됩니다
![12](https://github.com/gisunghong/SmartDevice/assets/105280767/59a8e1e0-bcb8-4736-b842-045c831a795b)


4. 네트워크 설정
* Network” 섹션에서 “Configure”버튼을 클릭합니다.
![13](https://github.com/gisunghong/SmartDevice/assets/105280767/cdffcdb5-706c-4aa5-8972-e55a0293d6df)
* 네트워크 이름, 네트워크 암호 및 “Security Key”를 입력합니다. 완료되면 “저장”을 클릭하십시오.
![14](https://github.com/gisunghong/SmartDevice/assets/105280767/dc0dae7c-0a1c-4d37-a2d4-06356555f9d5)
5. 프로젝트 코드
![15](https://github.com/gisunghong/SmartDevice/assets/105280767/2988e7ed-ecb4-4bca-98f8-724f89c859ca)
# 결과
https://github.com/gisunghong/SmartDevice/assets/105280767/2ba4f337-1faa-444c-b072-9af168dbf6c5
# 실습 (2)
# 준비
![16](https://github.com/gisunghong/SmartDevice/assets/105280767/827a924e-61c6-4497-a1c5-9c51ceffc8d0)
# 과정
1. Adafruit_SSD1306 라이브러리와, Adafruit_GFX 라이브러리 두 가지 라이브러리를 설치하여 줍니다
![17](https://github.com/gisunghong/SmartDevice/assets/105280767/1a92e75a-0518-4bf8-8906-d25edcb17304)
## 코드
![18](https://github.com/gisunghong/SmartDevice/assets/105280767/c4c0e558-38ff-407a-a7ae-160abb6815c7)
# 결과
![KakaoTalk_20240529_145639888](https://github.com/gisunghong/SmartDevice/assets/105280767/5eff394d-a126-4e01-8f3c-4d4bcb515620)
## NTP에 연결하여 시간을 띄우기
## 코드
![19](https://github.com/gisunghong/SmartDevice/assets/105280767/e6f2ab78-7d14-4988-a9f1-cbe7b2db754b)
# 결과
![KakaoTalk_20240529_152218473](https://github.com/gisunghong/SmartDevice/assets/105280767/02316d62-f28c-47b9-a368-4b05a1f002d5)


