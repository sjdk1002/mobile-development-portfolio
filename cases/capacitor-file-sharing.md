# 웹에서 만든 파일을 휴대폰의 다른 앱으로 보내기

**H2CARE Biz**　 React, TypeScript, Capacitor, Swift, Java

충전소 직원이 웹 화면에서 만든 파일을 다른 앱으로 보낼 수 있도록 Capacitor 플러그인을 개발했습니다. React는 파일명, MIME 타입과 파일 데이터를 전달하고 각 운영체제가 파일과 공유 권한을 관리하도록 나눴습니다.

![React에서 Capacitor를 거쳐 iOS와 Android 공유 창을 여는 순서](../assets/capacitor-file-sharing.svg)

## 운영체제별로 달랐던 부분

| iOS | Android |
| --- | --- |
| Swift에서 파일을 생성하고 `UIActivityViewController`로 공유 시트를 표시했습니다. | Java에서 파일을 생성하고 `FileProvider`로 다른 앱에 전달할 URI를 만들었습니다. |
| iPad에서는 팝오버를 띄울 기준 위치를 지정했습니다. | `ACTION_SEND`에 MIME 타입을 설정하고 대상 앱에 URI 읽기 권한을 부여했습니다. |

두 플랫폼 모두 입력이 잘못됐거나 파일을 준비하지 못하면 호출한 웹 화면에 오류를 반환합니다. 앱 빌드에서는 iOS 의존성을 CocoaPods에서 Swift Package Manager로 옮기고 Vite 빌드 결과를 네이티브 프로젝트와 동기화했습니다.

## 공개 예제에서 확인할 부분

iOS의 입력 검증과 공유 시트 연결을 독립 예제로 구현했습니다. 파일명과 데이터 검증은 단위 테스트를 제공하고, 실제 기기의 iPad 표시 위치와 공유 후 앱 복귀는 수동 확인 항목으로 남겨 뒀습니다.

[입력 검증](../examples/swift/Sources/CaseStudyCore/SharePayload.swift)　 [공유 시트](../examples/swift/Sources/UIKitExamples/SystemFileShare.swift)　 [파일 입력 테스트](../examples/swift/Tests/CaseStudyCoreTests/SharePayloadTests.swift)

[운영자 앱 화면](../apps/h2care-biz.md)　 [관련 사례 — 키보드 여백](android-keyboard.md)　 [전체 포트폴리오](../README.md)
