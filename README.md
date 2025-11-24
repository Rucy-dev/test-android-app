# Test Android App

간단한 테스트용 안드로이드 애플리케이션입니다.

## 기능

- 버튼 클릭 카운터
- 간단한 UI 인터랙션

## 개발 환경

- Language: Kotlin
- Min SDK: 24 (Android 7.0)
- Target SDK: 34 (Android 14)
- Build System: Gradle with Kotlin DSL

## 프로젝트 구조

```
test-android-app/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/testapp/
│   │       │   └── MainActivity.kt
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml
│   │       │   └── values/
│   │       │       ├── strings.xml
│   │       │       └── colors.xml
│   │       └── AndroidManifest.xml
│   └── build.gradle.kts
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/
    └── wrapper/
        └── gradle-wrapper.properties
```

## 빌드 방법

1. Android Studio에서 프로젝트 열기
2. Gradle 동기화 완료 대기
3. 실행 버튼 클릭 또는 `./gradlew assembleDebug` 명령어 실행

## 라이선스

이 프로젝트는 테스트 목적으로 제작되었습니다.
