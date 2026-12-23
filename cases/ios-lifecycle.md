# 카풀 화면을 닫기 전에 지도와 채팅 연결 정리하기

**카찹 iOS**　 Swift, UIKit, 지도 SDK, 채팅 SDK

카풀 화면의 지도 마커와 채팅 delegate를 객체가 해제되는 `deinit`에서 정리하고 있었습니다. 외부 SDK가 참조를 계속 보관하면 정리 시점 자체가 늦어질 수 있어 화면을 닫는 경로로 옮겼습니다.

## 화면마다 다른 종료 시점

| 화면 | 바꾼 동작 |
| --- | --- |
| 카풀 | 별도 함수에서 지도 마커와 채팅 delegate를 제거한 뒤 `dismiss`를 호출했습니다. |
| 장소 검색 | `viewWillDisappear`에서 마커와 지도의 연결을 끊고 터치 핸들러를 해제했습니다. |

![화면 종료 시점과 SDK 자원 정리 순서](../assets/ios-lifecycle.svg)

## 화면이 잠깐 가려지는 경우

다른 화면을 잠시 띄웠거나 뒤로 가기 동작을 중간에 취소했다면 원래 화면이 다시 필요합니다. 공개 예제에서는 이런 상황과 실제 종료를 구분하고, 정리 요청이 겹쳐도 한 번만 실행하도록 구현했습니다.

[정리 함수](../examples/swift/Sources/CaseStudyCore/CleanupScope.swift)　 [UIKit 화면 연결](../examples/swift/Sources/UIKitExamples/MapChatViewController.swift)　 [중복 호출 테스트](../examples/swift/Tests/CaseStudyCoreTests/LifecycleAndRouterTests.swift)

실제 SDK를 연결한 상태에서 반복 진입 후 객체가 해제되는지, 복귀 시 필요한 이벤트가 다시 연결되는지는 기기에서 확인할 항목입니다.

[카찹 화면](../apps/carchap-ios.md)　 [관련 사례 — 채팅과 푸시](chat-and-notification.md)　 [전체 포트폴리오](../README.md)
