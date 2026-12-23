# 강한호의 모바일 앱과 웹 개발 포트폴리오

카찹을 공동창업해 초기 앱 개발부터 출시 후 운영까지 맡았습니다. **Swift와 UIKit**으로 카풀과 채팅을, **React와 TypeScript**로 충전소의 예약 관리 도구를 만들었습니다. 수소차 충전 알림은 Flutter 설정 화면부터 Spring Boot의 발송 조건까지 구현했습니다.

**[앱 화면](#개발한-앱-화면)**　 **[대표 작업](#대표-작업)**　 **[코드와 테스트](#공개용-코드)**　 [GitHub 프로필](https://github.com/sjdk1002)

## 개발한 앱 화면

| [카찹 iOS](apps/carchap-ios.md) | [하이케어 Biz](apps/h2care-biz.md) | [하이케어 운전자 앱](apps/h2care.md) |
| :---: | :---: | :---: |
| <a href="apps/carchap-ios.md"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/c9/0f/28/c90f2842-291e-96d6-0977-ffcb84a852e8/53fecfdc-cfa3-4064-9f07-a3d3ce08ee8a_iOS_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba__U110f_U1173_U11ab_U1109_U1161_U110b_U1175_U110c_U11732.jpg/600x1300bb-60.jpg" width="170" alt="카찹 iOS 화면 보기 — 출도착지·날짜로 검색"></a> | <a href="apps/h2care-biz.md"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/bb/29/4d/bb294dcf-2ced-3748-90ef-072a50216eab/_U1107_U1175_U110c_U1173__U110b_U1162_U11b8_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba_05.png/600x1300bb-60.jpg" width="170" alt="H2CARE Biz 화면 보기 — 예약 스케줄 관리"></a> | <a href="apps/h2care.md"><img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/ca/69/2b/ca692bad-3ff5-64b5-052f-efdbf9f348c3/_U1112_U1161_U110b_U1175_U110f_U1166_U110b_U1165__U110b_U1162_U11b8_U1109_U1173_U110f_U1173_U1105_U1175_U11ab_U1109_U1163_U11ba_06.png/600x1300bb-60.jpg" width="170" alt="H2CARE 사용자 앱 화면 보기 — 날짜·시간을 골라 예약"></a> |
| 동승자 검색과 채팅 | 충전소 운영과 예약 관리 | 충전소 검색과 예약 |
| Swift, UIKit | React, Capacitor | Flutter, Riverpod |

[앱별 화면 9장과 출처](apps/README.md)에서 공식 App Store 이미지와 제가 구현한 기능을 함께 볼 수 있습니다.

**서비스 규모**　[카찹 누적 다운로드 20만 회 이상](https://www.beyondpost.co.kr/view.php?ud=2023120615464934286cf2d78c68_30) (2023년 12월 보도)　 [하이케어 수소차주 4만 명](https://play.google.com/store/apps/details?hl=ko&id=com.carchap.h2care) (공식 앱 소개)

## 대표 작업

| 분야 | 사례 | 바꾼 점 |
| --- | --- | --- |
| iOS | [채팅 중복과 푸시 진입](cases/chat-and-notification.md) | 첫 조회와 실시간 수신이 겹칠 때 같은 메시지를 한 번만 표시했습니다. |
| iOS | [지도와 채팅 SDK 정리](cases/ios-lifecycle.md) | 카풀 화면을 닫기 직전에 마커와 채팅 이벤트 연결을 해제했습니다. |
| 웹과 앱 | [예약 검색창 가림 해결](cases/android-keyboard.md) | Android 10 에뮬레이터에서 키보드가 열린 화면 높이를 **346px에서 584px**로 늘렸습니다. |
| 웹과 앱 | [기기 파일 공유](cases/capacitor-file-sharing.md) | 웹에서 만든 파일을 iOS 공유 시트와 Android 공유 메뉴로 보냈습니다. |
| React | [요청 공유와 취소](cases/react-request-state.md) | 한 화면을 닫아도 다른 화면에서 기다리는 요청은 유지했습니다. |
| 웹과 서버 | [충전소 가격과 통계](cases/station-operations.md) | 다른 담당자가 수정한 가격을 보호하고 대기 차량 0대와 수집 실패를 구분했습니다. |
| 앱과 서버 | [차량별 충전 알림](cases/charging-reminders.md) | 주행가능거리에 맞춰 예약 가능한 충전소를 안내했습니다. |

## 공개용 코드

제품에서 겪은 문제를 샘플 데이터로 다시 구현했습니다. [제품과 예제의 차이](examples/README.md)와 [검증 기록](https://github.com/sjdk1002/mobile-development-portfolio/actions/workflows/verify-examples.yml)을 공개했습니다.

| 주제 | 구현 | 테스트 |
| --- | --- | --- |
| Swift 채팅 | [메시지 병합](examples/swift/Sources/CaseStudyCore/ChatTimeline.swift), [알림 대기](examples/swift/Sources/CaseStudyCore/PendingChatRouter.swift) | [중복 수신과 조회 실패](examples/swift/Tests/CaseStudyCoreTests/ChatTimelineTests.swift) |
| UIKit 화면 종료 | [자원 정리](examples/swift/Sources/CaseStudyCore/CleanupScope.swift), [화면 연결](examples/swift/Sources/UIKitExamples/MapChatViewController.swift) | [중복 정리와 알림 진입](examples/swift/Tests/CaseStudyCoreTests/LifecycleAndRouterTests.swift) |
| iOS 파일 공유 | [입력 확인](examples/swift/Sources/CaseStudyCore/SharePayload.swift), [공유 시트](examples/swift/Sources/UIKitExamples/SystemFileShare.swift) | [잘못된 파일명과 데이터](examples/swift/Tests/CaseStudyCoreTests/SharePayloadTests.swift) |
| TypeScript | [공유 요청과 캐시](examples/react/src/RequestPool.ts) | [취소와 늦은 응답](examples/react/test/RequestPool.test.ts) |
| React | [여러 화면에서 쓰는 훅](examples/react/src/useSharedResource.ts) | [화면 전환과 강제 갱신](examples/react/test/useSharedResource.test.ts) |

[Swift 실행 방법](examples/swift/README.md)　 [React 실행 방법](examples/react/README.md)　 [맨 위로](#강한호의-모바일-앱과-웹-개발-포트폴리오)
