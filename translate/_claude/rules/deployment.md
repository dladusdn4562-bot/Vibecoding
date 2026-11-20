# 웹페이지 배포 규칙

## 1. 배포 안내 및 승인 요청
- 코드 작성과 검증(`npm run lint`, `npm run build`)이 끝나면 메인 채팅창에 배포 안내 메시지를 띄우고 사용자에게 승인을 요청한다.
- 안내 메시지에는 다음 항목을 포함한다.
  - 생성할 GitHub 레포지터리 이름 (기본값: 프로젝트 이름을 kebab-case로 변환, 예: `portfolio-site`)
  - 공개 범위: `public`
  - 배포에 포함할 파일 범위와 배포용 작업 폴더 경로 (기본값: 앱 코드인 `src/`, `public/`, `index.html`, `package.json`, `package-lock.json`, `vite.config.js` 등만 포함하고 `.claude/`, `references/`, `translate/`, `CLAUDE.md`는 제외)
  - 예상 배포 URL: `https://<GitHub 계정>.github.io/<레포지터리 이름>/`
- 사용자는 승인 단계에서 레포지터리 이름과 포함 범위를 변경할 수 있다.
- 승인 전에는 레포지터리 생성, 커밋, 푸시, 배포를 실행하지 않는다.

## 2. 레포지터리 생성 및 GitHub Pages 배포
- 사용자가 승인하면 프로젝트마다 레포지터리를 개별로 생성한다. (`gh repo create <레포지터리 이름> --public`)
- 기존 레포지터리의 remote를 변경하거나 다른 프로젝트 레포지터리에 덮어쓰지 않는다.
- 같은 이름의 레포지터리가 이미 있으면 진행을 멈추고 사용자에게 확인한다.
- 푸시 전에 `.env`, 키, 토큰 등 비밀정보가 포함되지 않았는지 확인하고 `.gitignore`에 `node_modules/`, `dist/`, `.env*`가 있는지 확인한다.
- Vite 설정에 `base: '/<레포지터리 이름>/'`를 지정한다.
- React Router를 사용하면 `basename`을 `import.meta.env.BASE_URL`로 지정하고, 새로고침 시 404가 나지 않도록 `index.html`을 `404.html`로 복사하는 등의 대응을 한다.
- 배포는 GitHub Actions 워크플로(`.github/workflows/deploy.yml`)로 진행한다. 빌드 결과(`dist/`)를 `actions/upload-pages-artifact`와 `actions/deploy-pages`로 배포한다.
- 레포지터리의 Pages 소스를 GitHub Actions로 설정한다. (`gh api`로 설정)

## 3. 배포 완료 및 링크 제공
- 워크플로 실행 결과를 확인하고(`gh run watch` 등), 배포 URL에 실제로 접속할 수 있는지 확인한다.
- 배포가 완료되면 사용자가 직접 열어볼 수 있도록 배포 링크와 레포지터리 링크를 함께 제공한다.
- 배포에 실패하면 완료로 보고하지 않고 실패 원인과 해결 방안을 보고한다.
