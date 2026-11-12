# 코드 구조 규칙

## 기준 환경
- React 19 + Vite 8 (JavaScript, ESM), npm, MUI 9 + Emotion, React Router 7, oxlint
- 검증: `npm run lint`, `npm run build`

## 폴더 구조 (필요할 때만 생성)
```
src/
├── main.jsx      진입점, Provider
├── App.jsx       라우트 정의
├── theme.js      공통 MUI 테마
├── pages/        라우트 단위 화면
├── components/   재사용 컴포넌트
├── hooks/        커스텀 Hook (useXxx.js)
└── assets/       이미지 등 정적 자원
```

## 변경 원칙
- 기존 프로젝트의 JavaScript 선택을 존중한다.
- 기존 의존성과 폴더 구조를 불필요하게 변경하지 않는다.
- 수정 범위를 최소화하고 기존 기능을 유지한다.
- 불필요한 의존성, 임의의 디렉터리, 임시 파일을 추가하지 않는다.

## 작성 규칙
- 기존 코드 스타일과 명명 규칙을 우선 따른다.
- 컴포넌트는 역할이 명확하게 작성하고 중복 코드를 줄인다.
- 컴포넌트는 함수형으로 쓰고, 파일 하나에 주요 컴포넌트 하나를 둔다. 파일명은 PascalCase.jsx로 한다.
- 커스텀 Hook 파일명은 useXxx.js로 한다.
- 세미콜론 없이 작은따옴표를 쓰는 기존 코드 스타일을 따른다.
- MUI는 `@mui/material/Button`처럼 컴포넌트별 경로로 import한다.
- Provider(StrictMode, ThemeProvider, CssBaseline)는 main.jsx에만 두고 중복으로 감싸지 않는다.
- 시맨틱 태그, 키보드 조작, 이미지 alt, 반응형 레이아웃을 지킨다.
