# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 툴체인: FVM 필수

이 머신에는 전역 `flutter`가 **설치돼 있지 않다**(`which flutter` → not found). 모든 Flutter/Dart 명령은 반드시 `fvm`을 앞에 붙여 실행한다.

- `.fvmrc` / `.fvm/version` → Flutter **3.44.4** 고정 (`.fvm/flutter_sdk` → `~/fvm/versions/3.44.4` 심볼릭 링크)
- Dart SDK 제약: `^3.12.2` (`pubspec.yaml`), lock 기준 `>=3.12.2 <4.0.0`
- `.fvm/`은 `.gitignore`에 포함돼 있으나 `.fvmrc`는 커밋 대상이다.

## 자주 쓰는 명령

```bash
fvm flutter pub get                    # 의존성 설치
fvm flutter run                        # 앱 실행 (진입점 lib/main.dart)
fvm flutter analyze                    # 정적 분석 (analysis_options.yaml 적용)
fvm dart format .                      # 포맷 (trailing_commas: preserve 규칙 적용)
fvm flutter test                       # 전체 테스트
fvm flutter test test/widget_test.dart # 단일 파일
fvm flutter test --plain-name 'Counter increments smoke test'  # 단일 테스트 이름 지정
fvm flutter build apk                  # Android 빌드
fvm flutter build ios                  # iOS 빌드
```

## 현재 상태 (중요)

`fvm flutter test`는 **현재 실패한다**. `test/widget_test.dart`는 `flutter create` 기본 카운터 앱을 검증하는 스모크 테스트(`find.text('0')`, `find.byIcon(Icons.add)` 탭)인데, `lib/main.dart`에서 카운터 `Text`와 `FloatingActionButton`이 이미 이미지 피커 UI로 교체됐기 때문이다. 테스트를 건드리는 작업이라면 이 실패가 기존(pre-existing) 것임을 전제로 판단할 것.

`lib/main.dart`의 `_counter` 필드와 `_incrementCounter()`도 UI에서 참조가 사라진 잔재다.

## 아키텍처

파일 하나짜리 앱이다. `lib/main.dart`가 전부이며 별도 레이어/상태관리 패키지가 없다.

- `MyApp` (StatelessWidget) → `MaterialApp` → `MyHomePage` (StatefulWidget)
- `_MyHomePageState`가 `File? image` 하나를 `setState`로 관리한다. `image == null`이면 `Icon(Icons.image_outlined, size: 150)`, 아니면 `Image.file(image!)`를 렌더한다.
- "Choose/Capture" `ElevatedButton`의 `onPressed`는 **아직 빈 콜백**이다. 즉 갤러리/카메라 선택 로직이 미구현 상태이고, 이 앱이 앞으로 채워야 할 핵심 지점이다.
- `pubspec.yaml` 의존성은 `flutter`, `cupertino_icons`, `image_picker ^1.2.3`이다. `image_picker`는 아직 `lib/main.dart`에서 import되지 않았다.

### 패키지 이름 주의

로컬 패키지 이름은 `flutter_image_picker_app`이다 (`pubspec.yaml`의 `name`). 디렉터리 이름과 GitHub 레포지터리 이름도 모두 `flutter_image_picker_app`으로 통일돼 있다. 내부 import는 `package:flutter_image_picker_app/...` 형태다.

원래 이름이 `image_picker`였는데, pub은 패키지가 자기 자신에 의존하는 것을 금지하므로 `pub add image_picker`가 `Because image_picker depends on image_picker, version solving failed.`로 실패했다. 그래서 로컬 이름을 바꾼 것이다. **되돌리지 말 것.**

### 이미지 선택 기능을 붙일 때 함께 손봐야 하는 곳

- **iOS**: `ios/Runner/Info.plist`에 `NSPhotoLibraryUsageDescription` / `NSCameraUsageDescription`이 **없다**. 카메라·갤러리 접근 시 추가 필요.
- **Android**: `android/app/src/main/AndroidManifest.xml`에 카메라·미디어 관련 permission이 없다. `minSdk`/`compileSdk`/`targetSdk`는 모두 `flutter.*` 기본값을 따르며 `android/app/build.gradle.kts`에 하드코딩돼 있지 않다.
- 지원 플랫폼은 **android / ios 뿐**이다 (`.metadata`의 migration platforms 기준). web/desktop 디렉터리는 생성돼 있지 않으므로 `dart:io`의 `File` 사용이 안전하다.

## 코드 스타일

- **Dart 3.12 dot shorthand 문법을 사용 중이다.** `colorScheme: .fromSeed(...)`, `mainAxisAlignment: .center`처럼 타입명을 생략한 형태가 이미 코드에 있다. 기존 코드를 수정할 때 이 스타일을 임의로 풀어쓰지 말 것.
- `analysis_options.yaml`: `package:flutter_lints/flutter.yaml` (flutter_lints ^6.0.0) 포함, 커스텀 rule은 없음.
- `formatter: trailing_commas: preserve` — 포맷터가 trailing comma 유무를 보존한다. 작성자가 넣거나 뺀 trailing comma를 포맷 과정에서 뒤집지 않는다.

## Android 식별자

`applicationId` / `namespace` = `kr.co.bullets.image_picker`, Java·Kotlin JVM target 17. release 빌드는 아직 **debug 키로 서명**된다 (`signingConfig = signingConfigs.getByName("debug")`).
