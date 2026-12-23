# Swift / UIKit 예제

[예제 목록](../README.md)　 [실행 방법](#확인-방법)　 [전체 포트폴리오](../../README.md)

Swift Package로 구성했습니다. 외부 SDK나 서버 계정 없이 핵심 로직을 테스트할 수 있습니다.

## 코드 읽는 순서

1. [CleanupScope](Sources/CaseStudyCore/CleanupScope.swift) — 닫는 경로가 여러 개여도 정리를 한 번만 실행합니다.
2. [MapChatViewController](Sources/UIKitExamples/MapChatViewController.swift) — 화면 닫기 전 정리, 일시적인 화면 가림과 취소된 뒤로 가기 구분, 약한 참조를 보여줍니다.
3. [ChatTimeline](Sources/CaseStudyCore/ChatTimeline.swift) — 초기 조회와 실시간 이벤트를 ID로 합칩니다. 조회 중 이벤트를 보관하고 이전 조회 결과는 토큰으로 걸러냅니다.
4. [PendingChatRouter](Sources/CaseStudyCore/PendingChatRouter.swift) — 앱 초기 진입이 끝날 때까지 마지막 채널 ID를 보관합니다.
5. [SharePayload](Sources/CaseStudyCore/SharePayload.swift)와 [SystemFileShare](Sources/UIKitExamples/SystemFileShare.swift) — 입력 확인, 임시 파일, iPad 공유 위치와 완료·취소 후 파일 정리를 연결합니다.

`MapResources`와 `ChatEvents`는 예제용 경계입니다. 지도나 채팅 SDK의 내부 구현을 제공하지 않습니다.
`ChatTimeline`은 한 채널의 목록이며 여러 실행 문맥에서 직접 동시에 수정하는 용도로 만들지 않았습니다.

## 확인 방법

macOS에서 Swift 5.9 이상으로 핵심 로직을 테스트합니다.

```sh
cd examples/swift
swift test
```

UIKit 부분은 Xcode에서 `Package.swift`를 열고 iOS Simulator 대상으로 빌드하거나 다음 명령을 사용합니다.

```sh
xcodebuild -scheme UIKitExamples -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build
```

핵심 단위 테스트와 UIKit 빌드를 CI에서 나눠 확인합니다. 실제 기기의 공유 시트·iPad 표시와 화면 제스처는 수동 검증 항목입니다.
앱 실행 파일이나 실기기 검증 완료 결과를 제공하는 예제는 아닙니다.

## 단위 테스트

- [메시지 병합](Tests/CaseStudyCoreTests/ChatTimelineTests.swift)에서 조회 실패, 늦은 응답, 중복 ID를 다룹니다.
- [화면과 알림](Tests/CaseStudyCoreTests/LifecycleAndRouterTests.swift)에서 정리 함수의 중복 실행과 알림을 열 수 있는 시점을 확인합니다.
- [파일 공유](Tests/CaseStudyCoreTests/SharePayloadTests.swift)에서 유효하지 않은 파일명과 데이터를 거릅니다.
