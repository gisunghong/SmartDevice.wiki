# 9주차

# 준비물
* ESP32, ESP32 확장 실드, 초음파센서, 능동부저

# MQTT?
## MQTT의 이해
MQTT는 "Message Queuing Telemetry Transport"의 약자로, 경량의 발행/구독 통신 프로토콜이다. MQTT는 기기들 간의 효율적인 통신을 위해 설계되었으며, IoT(사물 인터넷) 애플리케이션에서 많이 사용되고 있다.
## MQTT의 특징

MQTT의 특징은 크게 5가지로 나눌 수 있다.

1. **경량**(Lightweight): MQTT는 TCP/IP 프로토콜 위에 구현되며, 메시지 헤더가 작아서 네트워크 대역폭을 절약할 수 있다. 
   따라서 IoT 디바이스와 같이 자원이 제한된 환경에서 유용하다.
2. **발행/구독(Publish/Subscribe) 모델**: MQTT는 발행자(Publisher)와 구독자(Subscriber) 간의 통신을 지원한다. 
                                     발행자는 특정 주제(Topic)에 메시지를 발행하고, 해당 주제를 구독한 구독자들은 
                                     해당 메시지를 수신합니다.
3. **편리한 메시지 큐(Queuing)**: 발행된 메시지는 시간에 따라 큐에 쌓이게 된다. 구독자가 온라인 상태가 아닌 경우에도 메시지는 큐에 저장되어, 나중에 구독자가 연결되었을 때 전달된다.
4.  **QoS(Quality of Service) 지원**: MQTT는 세 가지 수준의 품질 서비스를 지원합니다. 메시지가 전달되는 정확성과 성능에 대한 요구에 따라 QoS 레벨을 선택할 수 있습니다.
5. **네트워크 연결 관리**: MQTT는 연결이 끊어지거나 다시 연결되는 경우를 자동으로 처리합니다. 이는 이동성이나 불안정한 네트워크 환경에서 유용합니다.

이러한 특징들을 통해 MQTT는 IoT 디바이스간의 효율적인 통신을 위한 표준 프로토콜로 사용되고 있다.
![5](https://github.com/gisunghong/SmartDevice/assets/105280767/9a0b8eed-eb26-48d2-bf4f-121a5131d53c)
![7](https://github.com/gisunghong/SmartDevice/assets/105280767/ede1bb4a-6f55-4677-a3e7-31a1c1960c25)


# IoT 통신 프로토콜

## IoT 통신 프로토콜의 정의
IoT 프로토콜은 인터넷에 연결된 다양한 디바이스들 간에 효율적으로 통신하기 위한 규약이나 규칙의 집합을 말한다. 이러한 프로토콜은 IoT 시스템의 구성 요소들 간의 상호 작용을 정의하고 조정하여 디바이스 간의 데이터 교환과 관리를 가능하게 한다.


## IoT 유선 통신 프로토콜
###  CoAP 
CoAP는 "Constrained Application Protocol"의 약자로, 제한된 자원을 가진 IoT 디바이스들 간의 효율적인 통신을 위해 설계된 프로토콜이다. CoAP는 HTTP와 유사한 RESTful 아키텍처를 기반으로 하며, UDP를 사용하여 경량화된 통신을 지원한다.

CoAP의 주요 특징들
1. **경량성**: CoAP는 UDP를 기반으로 하며, TCP보다 훨씬 적은 오버헤드를 가지고 있다. 이는 IoT 디바이스와 같이 제한된 자원을 가진 환경에서 효율적인 통신을 가능하게 한다.
2. **RESTful 아키텍처**: CoAP는 HTTP와 유사한 RESTful 디자인을 따르며, 리소스를 식별하고 접근하기 위한 URI(Uniform Resource Identifier)를 사용한다.
3. **메시지 포맷**: CoAP 메시지는 간단하고 유연한 구조를 가지며, 요청과 응답에 대한 상태 코드, 페이로드 데이터 및 옵션 헤더를 포함할 수 있다.
4. **멀티캐스트 지원**: CoAP는 멀티캐스트 그룹에 대한 통신을 지원하여 여러 디바이스에 동시에 메시지를 전달할 수 있다.
5. **신뢰성 및 보안 옵션**: CoAP는 메시지 전송의 신뢰성을 보장하기 위해 대안적인 전송 계층을 제공하며, DTLS(Datagram Transport Layer Security)를 통해 보안 기능을 지원한다.

이러한 특징을 가진 CoAP는 주로 제한된 자원과 대역폭을 가진 IoT 디바이스들 간의 통신에 적합하며, 스마트 홈, 스마트 시티, 산업 자동화 및 스마트 건물과 같은 다양한 IoT 응용 분야에서 사용된다.


## CoAP와 MQTT의 차이

CoAP와 MQTT는 모두 IoT(사물 인터넷) 환경에서 효율적인 통신을 위한 프로토콜이지만, 목적과 특징에 따라 차이가 있습니다. 여기에는 주요한 차이점 몇 가지가 있습니다:

1. **통신 모델**:
MQTT: 발행/구독(Publish/Subscribe) 모델을 사용합니다. 따라서 발행자(Publisher)는 메시지를 특정 주제(Topic)로 발행하고, 해당 주제를 구독한 구독자(Subscriber)가 메시지를 수신합니다.
CoAP: 클라이언트/서버 요청-응답 모델을 사용합니다. 클라이언트는 리소스에 대한 요청을 보내고, 서버는 이를 처리하고 응답합니다.
2. **전송 프로토콜**:
MQTT: TCP/IP 위에서 동작하며, 신뢰성 있는 데이터 전송을 보장합니다.
CoAP: UDP(User Datagram Protocol)를 기반으로 하며, 경량성을 추구하여 TCP보다 적은 오버헤드를 가집니다.
3. **프로토콜의 용도**:
MQTT: 대규모의 디바이스들 간의 실시간 데이터 스트리밍이나 이벤트 기반 통신에 적합합니다. 예를 들어, 센서 데이터를 실시간으로 모니터링하고 분석하는 경우에 유용합니다.
CoAP: 리소스 제한적인 디바이스들 간의 통신에 적합합니다. 주로 디바이스의 상태 조회, 명령 전송 등의 일회성 요청-응답 형태의 통신에 사용됩니다.
4. **보안**:
MQTT: TLS/SSL과 같은 보안 프로토콜을 사용하여 암호화된 통신을 지원합니다.
CoAP: DTLS(Datagram Transport Layer Security)를 통해 보안 기능을 제공합니다.
![6](https://github.com/gisunghong/SmartDevice/assets/105280767/80d5fb76-906f-4633-91b8-eb1c05335b73)

# 초음파 센서 거리 측정(실습)
### 준비물
ESP32, ESP32 확장 실드, 초음파 센서
## 코드
![8](https://github.com/gisunghong/SmartDevice/assets/105280767/01191505-93f9-4cac-a481-f51dfe28cc25)
## 결과
![9](https://github.com/gisunghong/SmartDevice/assets/105280767/e297f0b7-b306-40d6-9cb1-4a9dbf319a25)

# 초음파 센서 데이터 발행
## 코드
![10](https://github.com/gisunghong/SmartDevice/assets/105280767/2e4163ee-9b44-4340-a9bd-e63149b4b1d7)
![11](https://github.com/gisunghong/SmartDevice/assets/105280767/748df702-1882-4908-b71a-1534aa14e844)
![12](https://github.com/gisunghong/SmartDevice/assets/105280767/dedb08c5-9a97-4f1c-8542-2562c07edf02)

## 분석
위의 코드에서 몇가지 분석을 해보자.
1. 
WiFiClient espClient;
PubSubClient client(espClient);
* WiFiClient espClient: WiFi 네트워크 연결을 위한 클라이언트 객체이다.
* PubSubClient client(espClient): MQTT 통신을 위한 클라이언트 객체이며, espClient 객체를 매개변수로 전달한다. 즉, MQTT 통신은 WiFi 네트워크를 통해 이루어진다.

2.
void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

* reconnect() 함수는 MQTT 브로커에 연결될 때까지 반복적으로 시도하는 역할을 한다.
연결 시도 과정은 다음과 같다.
1. client.connected() 함수를 사용하여 현재 연결 상태를 확인합니다. 연결되어 있지 않으면 반복 루프에 진입한다.
2. 랜덤 문자열을 사용하여 클라이언트 ID를 생성한다.
3. client.connect() 함수를 사용하여 생성된 클라이언트 ID로 MQTT 브로커에 연결을 시도한다.
4. 연결에 성공하면 "연결됨" 메시지를 출력한다.
5. 연결에 실패하면 에러 코드와 함께 "실패" 메시지를 출력하고 5초 후 다시 시도한다.

3.
long now = millis();
if (now - lastMsgTime > 1000) { //1초 간격
  lastMsgTime = now;
  // 초음파 센서 값을 읽어옵니다.
  float sensorValue = readUltrasonicSensor();
  char sensorString[8];
  dtostrf(sensorValue, 1, 2, sensorString);
  client.publish("user1/esp32/ultra", sensorString);
}

* 이 코드는 1초 간격으로 초음파 센서 데이터를 MQTT 토픽 "user1/esp32/ultra"에 송신합니다.
* 코드 작동 방식은 다음과 같습니다.
1. millis() 함수를 사용하여 현재 시간을 밀리초 단위로 가져온다.
2. now - lastMsgTime > 1000 조건을 사용하여 1초가 지났는지 확인한다. 1초가 지났다면 다음 단계로 진행한다.
3. lastMsgTime 변수에 현재 시간을 저장합니다. 이 변수는 다음 1초 간격 측정을 위한 기준 시간으로 사용된다.
4. readUltrasonicSensor() 함수를 사용하여 초음파 센서로부터 거리 값을 읽어온다.
5. dtostrf() 함수를 사용하여 거리 값을 문자열(sensorString)로 변환한다. 첫 번째 인수는 변환할 값(거리 값), 두 번째 인수는 정수 부분의 자릿수, 세 번째 인수는 소수 부분의 자릿수, 네 번째 인수는 변환 결과를 저장할 문자열 배열이다.
6. client.publish("user1/esp32/ultra", sensorString) 함수를 사용하여 문자열 형태의 거리 값을 MQTT 토픽 "user1/esp32/ultra"에 송신한다.

# 실험결과
![KakaoTalk_20240514_234612347](https://github.com/gisunghong/SmartDevice/assets/105280767/38977750-6f7a-4d52-98ab-ba1792e09f0c)
이 앱으로 실행하였으며 잘 되었다. 결과는 영상을 남겨놓았지만 지금 영상이 저장되어있는 휴대폰이 고장이 나 서비스센터에 들어가있어 현제 올리지는 못하지만 최대한 빠르게 영상을 올려놓겠습니다.

# 느낀점
초반에 관심이 많이 없었지만 이번에 처음으로 활동을 하면서 흥미를 많이 느낀것 같다. 앞으로도 열심히 해보아야 겠다.