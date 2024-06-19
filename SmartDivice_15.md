# JSON 인코딩과 디코딩
# JSON이란?
## JSON 소개
JSON(JavaScript Object Notation)은 데이터를 저장하고 전송하기 위한 경량의 데이터 형식이다. 주로 웹 어플리케이션에서 데이터를 전송하거나 서버와 클라이언트 간에 데이터를 교환하는 데 사용된다. JSON은 텍스트 기반의 데이터 형식으로, 사람과 기계 모두 이해하기 쉽다는 장점을 가지고 있다.

## JSON의 주요 특징
1. 가독성: 텍스트 기반의 형식이며, 데이터를 트리 구조로 표현한다. 이로인하여 데이터 구조를 쉽게 파악할 수 있다.
2. 간결성: 데이터의 전송에 있어서 불필요한 부가정보 없이 필요한 데이터만을 포함한다.
3. 독립성: 프로그래밍 언어나 플랫폼에 독립적이다. 다양한 프로그래밍 언어에서 JSON 데이터를 처리할 수 있다.
4. 확장성: 복잡한 데이터 구조를 쉽게 표현 할 수 있으며, 배열과 객체를 중첩하여 사용할 수 있다.

# 실습(1)
**1. 먼저 Access token을 요청하는 코드를 Json Library를 활용하도록 수정하기 위해 Arduinojson by Benoit Blanchon를 찾아 설치한다.**
![1](https://github.com/gisunghong/SmartDevice/assets/105280767/9fec7fa2-709c-4591-bcb1-550f64419993)
**2. https://arduinojson.org/v6/assistant/#/ 이동하여 Processor와 Mode, Input type설정하기**
![2](https://github.com/gisunghong/SmartDevice/assets/105280767/ca839dcc-ae64-4cff-9f93-876e535182a7)
**3. 샘플 Json데이터 입력하기**
![3](https://github.com/gisunghong/SmartDevice/assets/105280767/f0399ae7-8db0-45f1-aff7-c7ddda2dfefa)
**4. 권장 버퍼 크기 확인하기**
![4](https://github.com/gisunghong/SmartDevice/assets/105280767/272139f8-029b-4dad-bb3e-a9bf3aa9eb50)

## 코드
![5](https://github.com/gisunghong/SmartDevice/assets/105280767/2e9591ef-fec4-430c-a121-b123bd0bf735)
![6](https://github.com/gisunghong/SmartDevice/assets/105280767/41d6ea53-dc65-45d3-b855-5206b8d32bd8)

## 실행결과
![7](https://github.com/gisunghong/SmartDevice/assets/105280767/c952917d-5f2f-45d1-ab04-6903a30b4218)


# 실습(2)

**1. 필요한 버퍼 크기 계산하기**
![8](https://github.com/gisunghong/SmartDevice/assets/105280767/44cb7e8e-fd1c-4962-a183-54b8ba2fdcbe)
**2. 코드**

![9](https://github.com/gisunghong/SmartDevice/assets/105280767/11df11f6-1bf6-4d5e-9dee-b220d48f24ba)
![10](https://github.com/gisunghong/SmartDevice/assets/105280767/034f68da-e8f4-4f6d-bab4-99b813e93e74)

## 결과
![11](https://github.com/gisunghong/SmartDevice/assets/105280767/d08b33d2-ca56-4082-8ba8-a8bf77a04c69)

## 카카오톡과 연결하기

**코드**

![12](https://github.com/gisunghong/SmartDevice/assets/105280767/adbd2ca2-6851-46de-8779-aa6375490da5)
![13](https://github.com/gisunghong/SmartDevice/assets/105280767/822f610d-dbcc-42ec-bcaa-88d4bd96caa0)
![14](https://github.com/gisunghong/SmartDevice/assets/105280767/5be3fbb1-5f09-48ed-a957-17af96dd8942)

## 결과
계속 시도해보았지만 어디선가 결과가 잘못되어 나타났다. 오류를 찾게 되면 그때 다시 수정해서 올리겠다.


