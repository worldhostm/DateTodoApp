# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

날짜와 함께 할일을 추가할 수 있는 React Native TodoList 앱입니다. TypeScript를 사용하며 AsyncStorage로 로컬에 데이터를 저장합니다.

## 개발 명령어

```bash
# Metro 번들러 시작
npm start

# Android 에뮬레이터/디바이스에서 실행
npm run android

# iOS 시뮬레이터에서 실행 (macOS만 가능)
npm run ios

# 테스트 실행
npm test

# 코드 린트
npm lint

# Android APK 빌드 (디버그)
npm run build:android-debug

# Android APK 빌드 (릴리즈)
npm run build:android
```

## 아키텍처

- **단일 컴포넌트 앱**: 모든 앱 로직이 `App.tsx`에 포함된 단일 React Native 컴포넌트로 구성
- **로컬 저장소**: `@react-native-async-storage/async-storage`를 사용하여 디바이스에 할일 데이터를 로컬 저장
- **날짜 관리**: `react-native-date-picker`를 사용한 날짜 선택 UI
- **상태 관리**: React hooks (useState, useEffect) 사용 - 별도의 상태 관리 라이브러리 없음

## 주요 의존성

- `@react-native-async-storage/async-storage` - 로컬 데이터 저장
- `react-native-date-picker` - 날짜 선택 컴포넌트
- `react-native-vector-icons` - 아이콘 라이브러리

## 테스트

- React Native preset이 적용된 Jest 사용
- 테스트 설정 파일: `jest.setup.js`
- 테스트 파일 위치: `__tests__/` 디렉토리
- React Native 모듈용 transform ignore 패턴 설정

## iOS 개발

iOS 개발 시 CocoaPods 의존성 설치:
```bash
bundle install
bundle exec pod install
```

## 데이터 구조

앱에서 관리하는 Todo 인터페이스:
```typescript
interface Todo {
  id: string;
  text: string;
  date: Date;
  completed: boolean;
}
```

할일들은 날짜순으로 정렬되며 'todos' 키로 AsyncStorage에 JSON 형태로 저장됩니다.