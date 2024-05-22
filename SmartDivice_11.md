# 11주차
# 준비물
ESP32, ESP32 확장실드, 빛센서

# firebase란?
Firebase는 Google이 인수한 애플리케이션 개발 플랫폼으로, 모바일 및 웹 애플리케이션 개발을 위한 다양한 도구와 서비스를 제공한. Firebase는 초기에는 실시간 데이터베이스로 시작했지만, 현재는 애플리케이션 개발의 모든 측면을 지원하는 종합 플랫폼으로 발전했다.

# Firebase의 주요 기능
1. Firebase Realtime Database: 클라우드 호스팅 NoSQL 데이터베이스로, 데이터 동기화가 실시간으로 이루어지며, 여러 클라이언트에서 데이터를 실시간으로 업데이트할 수 있습니다.

2. Cloud Firestore: 더욱 유연하고 확장 가능한 NoSQL 데이터베이스로, Firebase Realtime Database와 유사하지만 더 많은 기능과 확장성을 제공합니다. 강력한 쿼리 기능, 트랜잭션, 오프라인 지원 등이 포함됩니다.

3. Firebase Authentication: 이메일 및 비밀번호, 소셜 로그인(Google, Facebook, Twitter 등), 전화번호 인증 등의 다양한 방법으로 사용자를 인증할 수 있는 도구입니다.

4. Firebase Cloud Messaging (FCM): 푸시 알림을 발송할 수 있는 서비스로, Android, iOS, 웹 애플리케이션 모두 지원합니다.

5. Firebase Analytics: 사용자의 행동을 추적하고 분석할 수 있는 무료 분석 서비스입니다. 이를 통해 사용자 참여도를 이해하고, 앱의 성능을 최적화할 수 있습니다.

6. Firebase Hosting: 빠르고 안전한 웹 호스팅 서비스를 제공하며, 정적 및 동적 콘텐츠를 쉽게 배포할 수 있습니다.

7. Firebase Cloud Functions: 백엔드 코드를 Google 클라우드에서 실행할 수 있는 서버리스 프레임워크로, 이벤트 구동형 서버리스 코드를 작성할 수 있습니다.

8. Firebase Performance Monitoring: 애플리케이션의 성능을 모니터링하고 문제를 진단할 수 있는 도구로, 사용자 경험을 개선할 수 있습니다.

9. Firebase Crashlytics: 실시간으로 앱의 충돌 보고서를 제공하여, 문제를 신속하게 해결할 수 있게 돕습니다.

10. Firebase Test Lab: 클라우드 기반의 기기 테스트 인프라로, 다양한 기기에서 애플리케이션을 테스트할 수 있습니다.

# IoT시스템에서 데이터베이스를 사용할 시 장점
1. 데이터저장: 데이터베이스를 사용하여 장치에서 생성된 데이터를 저장하고, 데이터를 장기적으로 보존하고 분석, 추세식별 및 장치성능모니터링에 활용한다.
2. 데이터공유: 데이터베이스를 사용하여 장치간에 데이터를 공유하여 장치 간 상호작용 및 정보를공유한다.
3. 데이터분석: 생성된데이터를 분석을 통해 추세를 파악하고 분석결과를 바탕으로 장치성능을 개선한다.
4. 데이터보안: 데이터베이스는 무단액세스, 사용, 공개, 중단, 수정 또는 파괴로부터 데이터를 보호한다.
5. 데이터백업: 데이터손실로부터 데이터를 보호하고, 중요한 정보를 복구 할 수 있는 안정성을 제공한다.

# 실습과정(LED)
1. 프로그래밍전에 먼저 Firebase프로젝트를 만들어야한다. 따라서 Firebase 콘솔(https://console.firebase.google.com)에구글아이디로 로그인한다.
![1](https://github.com/gisunghong/SmartDevice/assets/105280767/f668a6cd-3e73-4f73-82f5-a7d087a26442)
2. 로그인첫화면에서"프로젝트만들기"를선택한다.
![2](https://github.com/gisunghong/SmartDevice/assets/105280767/a7f713e3-39ca-4142-bfda-07b159853942)
3. 프로젝트이름을입력한후, 안내에따라계속진행한다.
![3](https://github.com/gisunghong/SmartDevice/assets/105280767/ccddd811-b01d-4d2e-9d7f-c1c3cdb21689)
4. "빌드>Realtime Database" 섹션으로이동후, "데이터베이스만들기"를클릭한다.
![4](https://github.com/gisunghong/SmartDevice/assets/105280767/9bc9169d-f82a-4e52-9317-a7cf73b9e72a)
![8](https://github.com/gisunghong/SmartDevice/assets/105280767/b22a80bc-4f91-424e-8ef7-b6577b3f5e13)
![5](https://github.com/gisunghong/SmartDevice/assets/105280767/e5159540-d19b-49fb-8428-2a552f796c6d)
5. 데이터베이스서버의위치를설정하고테스트모드로사용설정한다.
![6](https://github.com/gisunghong/SmartDevice/assets/105280767/63ceab8e-6616-403d-bc0f-240ff9eda387)
![7](https://github.com/gisunghong/SmartDevice/assets/105280767/8b4cc844-192d-4315-bdf8-02b05f682930)
6.  데이터베이스의URL을확인하고복사한 후, Database의읽기, 쓰기규칙을설정한다.
![9](https://github.com/gisunghong/SmartDevice/assets/105280767/53d4603d-9463-4864-b7ca-66fd751a177c)
7.  Firebase 콘솔의“빌드→ Authentication” 섹션으로이동하여시작하기를클릭한후, 익명방식을 선택하고 사용설정을 On하여 준다.
![10](https://github.com/gisunghong/SmartDevice/assets/105280767/0950713b-9bba-49fe-bb8a-329e6742e7cf)
8.“프로젝트설정”으로이동합니다.일단탭에서웹API키를확인하고복사해둔후, 아두이노에서  “Firebase ESP32 Client by Mobizt”를검색하고설치합니다.
![11](https://github.com/gisunghong/SmartDevice/assets/105280767/b2f50dca-6293-4de3-8c4b-4d2a419e6577)
## 코드
![12](https://github.com/gisunghong/SmartDevice/assets/105280767/6b58c44b-0725-487a-9e8f-6832e2238985)
![13](https://github.com/gisunghong/SmartDevice/assets/105280767/50b281bc-68a6-43c3-b059-a7756965a9da)
![14](https://github.com/gisunghong/SmartDevice/assets/105280767/de16e311-3e14-4685-a3f7-c44d8424588f)
결과
1을 누르면 파란 불빛이 들어오기 0을 누르면 꺼진다.

# 2번째 실습(빛 감지 선서값 읽기)
![15](https://github.com/gisunghong/SmartDevice/assets/105280767/1b60f297-b275-4176-84ff-39de1f79b7a0)
코드
![16](https://github.com/gisunghong/SmartDevice/assets/105280767/7760743f-2ab6-4df1-9ead-2a8d8f990819)
결과
https://github.com/gisunghong/SmartDevice/assets/105280767/37277ae3-b67f-493c-b556-bff9ac361aaf













