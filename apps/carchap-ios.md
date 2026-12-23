# 카찹 iOS

**Swift, UIKit**

카찹을 공동창업해 지도 검색과 카풀 매칭, 채팅, 인증과 결제를 개발했습니다. 출시 후에는 화면 종료 시점에 SDK 연결을 정리하고 채팅 중복과 알림 진입 문제를 수정했습니다.

[채팅 중복과 알림](../cases/chat-and-notification.md)　 [지도와 채팅 SDK 정리](../cases/ios-lifecycle.md)

## 공개 앱 화면

| 출도착지·날짜로 검색 | 채팅으로 일정 조율 | 주변 이동수단 지도 |
| --- | --- | --- |
| <a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/c9/0f/28/c90f2842-291e-96d6-0977-ffcb84a852e8/53fecfdc-cfa3-4064-9f07-a3d3ce08ee8a_iOS_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba__U110f_U1173_U11ab_U1109_U1161_U110b_U1175_U110c_U11732.jpg/600x1300bb-60.jpg"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/c9/0f/28/c90f2842-291e-96d6-0977-ffcb84a852e8/53fecfdc-cfa3-4064-9f07-a3d3ce08ee8a_iOS_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba__U110f_U1173_U11ab_U1109_U1161_U110b_U1175_U110c_U11732.jpg/600x1300bb-60.jpg" width="230" alt="카찹 iOS 출도착지·날짜로 검색 · App Store 공개 화면"></a> | <a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/9b/05/be/9b05be35-1d9c-2c82-00eb-39c4471dd812/904020e1-e1d3-473e-b57e-3820ef0ff8b8_iOS_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba__U110f_U1173_U11ab_U1109_U1161_U110b_U1175_U110c_U11736.jpg/600x1300bb-60.jpg"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/9b/05/be/9b05be35-1d9c-2c82-00eb-39c4471dd812/904020e1-e1d3-473e-b57e-3820ef0ff8b8_iOS_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba__U110f_U1173_U11ab_U1109_U1161_U110b_U1175_U110c_U11736.jpg/600x1300bb-60.jpg" width="230" alt="카찹 iOS 채팅으로 일정 조율 · App Store 공개 화면"></a> | <a href="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/ff/b8/bf/ffb8bf00-f06e-a980-da5c-123f45a3064b/afbb4791-1ef6-487c-9e3e-fed5a7e094a2_iOS_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba__U110f_U1173_U11ab_U1109_U1161_U110b_U1175_U110c_U11737.jpg/600x1300bb-60.jpg"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/ff/b8/bf/ffb8bf00-f06e-a980-da5c-123f45a3064b/afbb4791-1ef6-487c-9e3e-fed5a7e094a2_iOS_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba__U110f_U1173_U11ab_U1109_U1161_U110b_U1175_U110c_U11737.jpg/600x1300bb-60.jpg" width="230" alt="카찹 iOS 주변 이동수단 지도 · App Store 공개 화면"></a> |

[공식 App Store](https://apps.apple.com/kr/app/id1506198003)의 공개 이미지입니다. 아래 설명은 제가 작업한 구현을 기준으로 작성했습니다.

## 사용 흐름

1. 출발지·도착지·날짜를 입력해 카풀이나 택시팟을 검색합니다.
2. 목록과 상세 화면에서 이동 경로, 시간과 조건을 확인합니다.
3. 채팅으로 일정을 조율하고, 필요한 경우 알림을 통해 대화로 다시 들어옵니다.
4. 지도에서는 주변 공유 킥보드·자전거 등 이동수단을 탐색합니다.

## 화면 뒤에서 처리한 일

| 화면·상황 | 처리한 내용 | 자세한 사례 |
| --- | --- | --- |
| 지도·카풀 화면 종료 | 화면이 닫히는 경로에 맞춰 마커, 이벤트 핸들러와 SDK delegate 참조를 정리했습니다. | [iOS 화면 생명주기](../cases/ios-lifecycle.md) |
| 채팅 첫 조회와 실시간 수신 | 초기 조회 상태와 메시지 ID를 확인해 같은 메시지를 목록에 중복 추가하지 않도록 수정했습니다. | [채팅 중복 수신](../cases/chat-and-notification.md#초기-조회와-실시간-수신이-겹치는-경우) |
| 앱 시작 중 채팅 알림 선택 | 이동할 채널 ID를 보관하고 홈의 서비스 라우팅에서 채팅 화면으로 연결했습니다. | [알림 진입](../cases/chat-and-notification.md#앱이-시작되는-동안-채팅-알림을-누르는-경우) |

[Swift 예제와 테스트](../examples/swift/README.md)

[앱 화면 모아보기](README.md)　 [전체 포트폴리오](../README.md)
