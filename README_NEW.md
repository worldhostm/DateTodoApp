# 날짜 TodoList 앱

React Native로 개발된 간단한 TodoList 앱입니다. 각 할일에 날짜를 설정할 수 있습니다.

## 주요 기능

- ✅ 할일 추가/삭제/완료 체크
- 📅 각 할일에 날짜 설정 가능
- 💾 데이터 로컬 저장 (AsyncStorage)
- 📱 날짜순 정렬
- 🎨 직관적인 UI

## 실행 방법

### 개발 환경 설정

1. Node.js 18 이상 설치
2. React Native 개발 환경 설정
3. Android Studio 또는 Xcode 설치

### 앱 실행

```bash
# 의존성 설치
npm install

# Metro 서버 시작
npm start

# Android 실행
npm run android

# iOS 실행 (macOS만 가능)
npm run ios
```

### 빌드

```bash
# Android APK 빌드 (디버그)
npm run build:android-debug

# Android APK 빌드 (릴리즈)
npm run build:android
```

## 프로젝트 구조

- `App.tsx` - 메인 앱 컴포넌트
- `android/` - Android 네이티브 코드
- `ios/` - iOS 네이티브 코드

## 사용된 라이브러리

- `@react-native-async-storage/async-storage` - 로컬 데이터 저장
- `react-native-date-picker` - 날짜 선택 UI

## 스크린샷

앱은 다음과 같은 기능을 제공합니다:

1. 할일 입력
2. 날짜 선택 (달력 UI)
3. 할일 목록 (날짜순 정렬)
4. 완료 체크/언체크
5. 할일 삭제

## 배포

Google Play Store 또는 Apple App Store에 배포하려면:

1. 릴리즈 키스토어 생성
2. 앱 서명 설정
3. 스토어 등록 및 심사 제출

## 개발 가이드

### Metro 개발 서버 시작

```bash
npm start
```

### 개발 중 앱 새로고침

- **Android**: Ctrl + M (Windows/Linux) 또는 Cmd ⌘ + M (macOS)에서 "Reload" 선택
- **iOS**: iOS 시뮬레이터에서 R 키 누르기

## 문제 해결

문제가 발생하면 [React Native 문제 해결 가이드](https://reactnative.dev/docs/troubleshooting)를 참조하세요.