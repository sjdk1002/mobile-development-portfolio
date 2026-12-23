# Swift와 React 코드 예제

카찹과 하이케어에서 다룬 문제를 **2026년 10월에 샘플 데이터로 다시 구현**했습니다. 회사 소스와 고객 데이터는 포함하지 않았습니다. 예제 구현과 테스트 작성에 Codex를 사용했습니다.

**[Swift 실행 방법](swift/README.md)**　 **[React 실행 방법](react/README.md)**　 [GitHub Actions 실행 기록](https://github.com/sjdk1002/mobile-development-portfolio/actions/workflows/verify-examples.yml)

## 어떤 코드부터 볼까요?

| 제품에서 다룬 문제 | 공개 예제 | 확인할 동작 |
| --- | --- | --- |
| [채팅 중복](../cases/chat-and-notification.md) | [ChatTimeline](swift/Sources/CaseStudyCore/ChatTimeline.swift) | [첫 조회와 실시간 메시지가 겹칠 때](swift/Tests/CaseStudyCoreTests/ChatTimelineTests.swift) |
| [푸시 진입](../cases/chat-and-notification.md#앱이-시작되는-동안-채팅-알림을-누르는-경우) | [PendingChatRouter](swift/Sources/CaseStudyCore/PendingChatRouter.swift) | [홈 화면이 준비되기 전 알림이 왔을 때](swift/Tests/CaseStudyCoreTests/LifecycleAndRouterTests.swift) |
| [화면 종료](../cases/ios-lifecycle.md) | [CleanupScope](swift/Sources/CaseStudyCore/CleanupScope.swift), [UIKit 연결](swift/Sources/UIKitExamples/MapChatViewController.swift) | [정리 요청이 여러 번 들어올 때](swift/Tests/CaseStudyCoreTests/LifecycleAndRouterTests.swift) |
| [iOS 파일 공유](../cases/capacitor-file-sharing.md) | [SharePayload](swift/Sources/CaseStudyCore/SharePayload.swift), [공유 시트](swift/Sources/UIKitExamples/SystemFileShare.swift) | [파일명과 입력값이 잘못됐을 때](swift/Tests/CaseStudyCoreTests/SharePayloadTests.swift) |
| [공유 요청 취소](../cases/react-request-state.md) | [RequestPool](react/src/RequestPool.ts) | [마지막 화면이 닫힐 때](react/test/RequestPool.test.ts) |
| [React 화면 전환](../cases/react-request-state.md) | [useSharedResource](react/src/useSharedResource.ts) | [이전 응답이 늦게 도착할 때](react/test/useSharedResource.test.ts) |

## 공개 예제에서 추가한 동작

- **Swift**에서 조회 중 받은 메시지를 모아 두고, 이전 조회 결과가 새 목록을 덮지 않도록 토큰을 확인합니다.
- **React**에서 취소된 요청이 늦게 끝나도 현재 캐시를 보호합니다. 강제 갱신이 일어나면 다른 화면도 새 요청의 결과를 받습니다.

테스트와 빌드 기록은 위 독립 예제에 해당합니다. 제품에서 맡은 범위는 [대표 작업](../README.md#대표-작업)에 나눠 정리했습니다.

[앱 화면](../apps/README.md)　 [전체 포트폴리오](../README.md)
