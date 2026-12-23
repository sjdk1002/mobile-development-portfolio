# 처음 들어간 채팅방에서 메시지가 두 번 보일 때

**카찹 iOS**　 Swift, UIKit, 채팅 SDK, 푸시 알림

실시간 메시지와 이전 대화 목록이 도착하는 순서는 일정하지 않습니다. 같은 메시지를 두 번 그리지 않도록 식별자를 확인하고, 앱 시작 중 받은 알림은 화면을 열 수 있을 때까지 보관했습니다.

## 초기 조회와 실시간 수신이 겹치는 경우

카풀 채팅방을 열자마자 상대가 보낸 메시지가 실시간 이벤트로 들어왔습니다. 뒤이어 도착한 이전 대화 목록에도 같은 메시지가 들어 있을 수 있습니다. 초기 조회가 끝났는지 확인하고, 수신한 메시지의 ID를 기존 목록과 비교해 중복 추가를 막았습니다.

![초기 조회 상태와 메시지 ID를 확인하는 순서](../assets/chat-deduplication.svg)

## 앱이 시작되는 동안 채팅 알림을 누르는 경우

앱이 꺼져 있을 때 알림을 누르면 채팅방 정보가 홈 화면보다 먼저 도착합니다. 이때 채널 ID를 보관하고 홈 화면이 준비되면 해당 대화로 이동하도록 연결했습니다.

![채널 ID를 보관한 뒤 준비된 홈 화면에서 채팅방으로 이동](../assets/notification-routing.svg)

## 공개 예제에서 확인할 부분

공개 예제에는 처음 조회하는 동안 받은 메시지를 모아 두는 처리와 오래된 조회 결과를 걸러내는 토큰을 추가했습니다. 실제 제품의 변경과 [공개 예제의 범위](../examples/README.md)를 구분했습니다.

| 상황 | 구현 | 테스트 |
| --- | --- | --- |
| 초기 조회와 실시간 수신이 겹치거나 조회가 실패함 | [메시지 병합](../examples/swift/Sources/CaseStudyCore/ChatTimeline.swift) | [중복과 실패](../examples/swift/Tests/CaseStudyCoreTests/ChatTimelineTests.swift) |
| 홈 화면보다 알림이 먼저 도착함 | [채널 ID 보관](../examples/swift/Sources/CaseStudyCore/PendingChatRouter.swift) | [알림 소비 시점](../examples/swift/Tests/CaseStudyCoreTests/LifecycleAndRouterTests.swift) |

[카찹 화면](../apps/carchap-ios.md)　 [다음 사례 — 화면 종료](ios-lifecycle.md)　 [전체 포트폴리오](../README.md)
