# Git 브랜치 전략 및 릴리스 절차

`main` 브랜치 직접 푸시와 `dev` → `main` 직행 PR을 차단하고, `Issue → 작업 브랜치 → dev → release/vX.Y.Z → main → dev 자동 Back-merge + Draft Release` 흐름으로 변경 이력과 배포를 관리하는 멀티 브랜치 파이프라인 명세.

---

## 1. 브랜치 구조 및 보호 규칙

```mermaid
flowchart LR
    Issue["GitHub Issue 등록"] --> Feat["feat/N-desc · fix/N-desc"]
    Feat -->|"PR + verify CI"| Dev["dev (일상 통합 브랜치)"]
    Dev -->|"release-cut.yml (workflow_dispatch)"| RelBranch["release/vX.Y.Z (릴리스 안정화)"]
    RelBranch -->|"선택: vX.Y.Z-rc.1"| PreRel["RC Pre-release 발행"]
    RelBranch -->|"문서/Wiki 동기화 + Ready for review + Merge Commit"| Main["main (보호된 릴리스 브랜치)"]
    Main -->|"vX.Y.Z Annotated Tag"| DraftRel["Draft Release (release.yml + .github/release.yml)"]
    Main -->|"backmerge.yml 자동 PR + Merge Commit"| Dev
```

| 브랜치 | 역할 | 보호 및 머지 정책 |
| :--- | :--- | :--- |
| **`main`** | 안정 릴리스 브랜치 | • Classic Branch Protection (`enforce_admins: true`, force-push/삭제 금지)<br>• `verify` 상태 체크 통과 필수<br>• `ci.yml` 정책상 `release/*` 또는 `hotfix/*` 출발 PR만 허용 (`dev` 직행 차단) |
| **`release/*`** | 릴리스 안정화 브랜치 | • Repository Ruleset (`non_fast_forward`: force-push 금지) 적용<br>• 문서·Wiki 동기화, RC 테스트, 최종 버그 픽스 격리 수행<br>• Push 및 PR 이벤트마다 `verify` CI 실행 |
| **`dev`** | 일상 통합 브랜치 | • 기능·수정·문서 PR 및 릴리스 후 `main` Back-merge PR 머지 대상<br>• Push 및 PR마다 `verify` CI 실행 |
| **`feat/*`, `fix/*`, `refactor/*`, `docs/*`** | 이슈 단위 작업 브랜치 | • `dev`에서 분기, 완료 후 `Closes #<N>`과 함께 `dev`로 PR 머지 |
| **`hotfix/*`** | 긴급 운영 수정 브랜치 | • `main`에서 분기해 `main`으로 PR 머지 후 `backmerge.yml`로 `dev` 역동기화 |

---

## 2. 자동화 워크플로우 구성

| 파일 | 트리거 | 핵심 역할 |
| :--- | :--- | :--- |
| [`.github/workflows/ci.yml`](https://github.com/gdtknight/dotconfig/blob/main/.github/workflows/ci.yml) | `pull_request` (`main`, `dev`, `release/*`, `hotfix/*`, `ready_for_review` 포함) / `push` (`dev`, `release/*`, `hotfix/*`) | `main` PR 소스(`release/*\|hotfix/*`) 제한, `.github` YAML 검증, `bash -n`, `py_compile`, `AGENTS.md` 심볼릭 링크, `README*.md` 단일 명령 검사, `--dry-run all` 실행 |
| [`.github/workflows/release-cut.yml`](https://github.com/gdtknight/dotconfig/blob/main/.github/workflows/release-cut.yml) | `workflow_dispatch` (`version`, `create_rc_tag`) | `dev`에서 `release/vX.Y.Z` 분기, 선택적 `vX.Y.Z-rc.1` Pre-release 발행, `main` 대상 Draft Release PR 자동 생성 |
| [`.github/workflows/release.yml`](https://github.com/gdtknight/dotconfig/blob/main/.github/workflows/release.yml) | `push` (`tags: v*`) | `v*-rc.*`/`alpha`/`beta` 태그는 Pre-release 즉시 발행, `vX.Y.Z` 정식 태그는 `origin/main` 조상 검증 후 Draft Release(`--draft`) 생성 |
| [`.github/workflows/backmerge.yml`](https://github.com/gdtknight/dotconfig/blob/main/.github/workflows/backmerge.yml) | `push` (`branches: [main]`) | `dev`가 `main`보다 뒤처진 경우 `main` → `dev` Back-merge PR(`release`, `ignore-for-release` 라벨) 자동 생성 |
| [`.github/release.yml`](https://github.com/gdtknight/dotconfig/blob/main/.github/release.yml) | `--generate-notes` 실행 시 자동 참조 | `ignore-for-release`·`release` 라벨 PR 제외 및 `Breaking Changes`, `New Features`, `Bug Fixes`, `Refactoring & Maintenance`, `Documentation`, `Other Changes` 자동 분류 |

---

## 3. 일상 작업 흐름 (Issue / PR → `dev`)

1. **Issue 생성**: `.github/ISSUE_TEMPLATE/`(`feature.md`, `bug.md`) 기준으로 이슈 등록
2. **작업 브랜치 분기**: `dev` 최신화 후 이슈 번호 포함 브랜치 생성 (`feat/12-desc`, `fix/15-desc` 등)
3. **로컬 검증**:

   ```bash
   NONINTERACTIVE=1 ./install.sh --dry-run all
   ```

4. **`dev` 대상 PR 생성 및 머지**: 기본 PR 템플릿(`.github/PULL_REQUEST_TEMPLATE.md`) 사용, `Closes #<N>` 명시, `verify` CI 통과 확인 후 머지
   * `.github/release.yml` 분류 정확도를 위해 일반 기능·수정·문서 PR에는 `release` 라벨 제외 권장
5. **연관 이슈 종료 처리**: 저장소 기본 브랜치가 `main`이므로 `dev` 머지 시 `Closes #<N>` 자동 종료 미동작 → 머지 직후 명시 종료 필요

   ```bash
   gh issue close <이슈번호> --reason completed
   ```

---

## 4. 릴리스 및 문서 동기화 절차 (`dev` → `release/vX.Y.Z` → `main` → `dev`)

1. **릴리스 이슈 및 브랜치 컷**:
   * `.github/ISSUE_TEMPLATE/release.md`로 릴리스 이슈 생성 및 Milestone `vX.Y.Z` 할당
   * GitHub Actions **Release Cut**(`.github/workflows/release-cut.yml`) 실행으로 `release/vX.Y.Z` 분기 (+ 필요 시 `vX.Y.Z-rc.1` Pre-release 생성) 및 `main` 대상 Draft Release PR 자동 생성
2. **안정화 및 문서 일괄 최신화 (`release/vX.Y.Z`)**:
   * [`README.md`](https://github.com/gdtknight/dotconfig/blob/main/README.md) · [`README.en.md`](https://github.com/gdtknight/dotconfig/blob/main/README.en.md): 변경된 모듈·명령 반영 (블록당 단일 명령 `bash` 규칙 유지)
   * GitHub Wiki (`gdtknight/dotconfig.wiki.git`): 관련 기술 페이지 업데이트 및 푸시
   * [`docs/ARCHITECTURE.ko.md`](https://github.com/gdtknight/dotconfig/blob/main/docs/ARCHITECTURE.ko.md) · [`docs/ARCHITECTURE.md`](https://github.com/gdtknight/dotconfig/blob/main/docs/ARCHITECTURE.md): 구조 변경 반영 여부 확인
3. **Release PR 검수 및 `main` 머지**:
   * Draft PR을 **Ready for review**로 전환해 `verify` CI 자동 실행 및 통과 확인
   * `.github/release.yml`이 개별 PR 이력을 집계할 수 있도록 반드시 **Create a merge commit**으로 `main` 머지 (Squash 금지)
4. **Annotated 태그 푸시 & Draft Release Publish**:
   * `main` 최신 커밋에 Annotated 태그 생성·푸시 → `release.yml`이 분류된 **Draft Release** 자동 생성

     ```bash
     git tag -a vX.Y.Z -m "Release vX.Y.Z" && git push origin vX.Y.Z
     ```

   * GitHub Releases에서 릴리스 노트 검수 후 **Publish release** 클릭 및 Milestone `vX.Y.Z` 종료
5. **자동 Back-merge PR 머지 (`main` → `dev`)**:
   * `backmerge.yml`이 자동 생성한 `main` → `dev` PR을 **Create a merge commit**으로 머지 (Squash 금지: `main`이 `dev`의 조상으로 기록되어야 다음 릴리스 시 중복 역머지 방지)
