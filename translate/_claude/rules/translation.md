# 번역 규칙 (Translation Rule)

- 프로젝트 루트에 `translate/` 폴더를 두고, 모든 `.md` 파일의 한국어 번역본을 원본과 같은 상대 경로·파일명으로 저장한다. (예: `README.md` → `translate/README.md`)
- `CLAUDE.md` 파일의 번역본은 `_claude.md`로 저장해, Claude Code가 번역본을 지침으로 읽지 않도록 한다. 하위 폴더에서도 동일하게 적용한다. (예: `CLAUDE.md` → `translate/_claude.md`, `src/CLAUDE.md` → `translate/src/_claude.md`)
- `references/` 안의 레퍼런스 분석본도 번역 대상에 포함한다. (예: `references/<프로젝트이름>/references.md` → `translate/references/<프로젝트이름>/references.md`)
- 원본 경로의 `.claude/` 폴더는 `translate/` 안에서 `_claude/`로 바꿔 저장해, Claude Code가 번역본을 설정·지침으로 중복해서 읽지 않도록 한다. (예: `.claude/rules/foo.md` → `translate/_claude/rules/foo.md`)
- `node_modules/`, `.git/`, `dist/`, `translate/` 자신은 번역 대상에서 제외한다.
- 원본 `.md`를 생성·수정하면 해당 번역본도 함께 갱신한다. 원문이 이미 한국어인 부분은 그대로 유지한다.
