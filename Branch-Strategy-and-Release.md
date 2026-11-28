# Git 브랜치 전략 및 릴리스 절차

`main` 브랜치 직접 푸시를 차단하고 `Issue → 작업 브랜치 → dev PR → Release PR(dev → main) + 문서 동기화 → Tag/Release` 흐름으로 변경 이력과 배포를 관리하는 워크플로우 명세.

---

## 1. 브랜치 구조 및 보호 규칙

```mermaid
flowchart LR
    Issue["GitHub Issue 등록"] --> Feat["feat/N-desc · fix/N-desc"]
    Feat -->|"PR + verify CI"| Dev["dev (통합 브랜치)"]
    Dev -->|"문서/Wiki 동기화 + Release PR"| Main["main (보호된 릴리스 브랜치)"]
    Main -->|"vX.Y.Z 태그 푸시"| Rel["GitHub Release 자동 발행"]
```

| 브랜치 | 역할 | 보호 및 머지 정책 |
| :--- | :--- | :--- |
| **`main`** | 안정 릴리스 브랜치 | • Branch Protection 활성화 (`enforce_admins: true`, force push/삭제 금지)<br>• `verify` 상태 체크 통과 필수<br>• CI 규칙상 `dev`, `release/*`, `hotfix/*` 출발 PR만 허용 |
| **`dev`** | 일상 통합 브랜치 | • 기능·수정·문서 PR 머지 대상<br>• Push 및 PR마다 `.github/workflows/ci.yml` (`verify`) 실행 |
| **`feat/*`, `fix/*`, `refactor/*`, `docs/*`** | 이슈 단위 작업 브랜치 | • `dev`에서 분기, 완료 후 `Closes #<N>`과 함께 `dev`로 PR 머지 |

---

## 2. 일상 작업 흐름 (Issue / PR → `dev`)

1. **Issue 생성**: `.github/ISSUE_TEMPLATE/`(`feature.md`, `bug.md`) 기준으로 이슈 등록
2. **작업 브랜치 분기**: `dev` 최신화 후 이슈 번호 포함 브랜치 생성 (`feat/12-desc`, `fix/15-desc` 등)
3. **로컬 검증**:

   ```bash
   NONINTERACTIVE=1 ./install.sh --dry-run all
   ```

4. **`dev` 대상 PR 생성 및 머지**: 기본 PR 템플릿(`.github/PULL_REQUEST_TEMPLATE.md`) 사용, `Closes #<N>` 명시, `verify` CI 통과 확인 후 머지
5. **연관 이슈 종료 처리**: 저장소 기본 브랜치가 `main`이므로 `dev` 머지 시 `Closes #<N>` 자동 종료가 실행되지 않으므로 머지 후 명시 종료 필요

   ```bash
   gh issue close <이슈번호> --reason completed
   ```

---

## 3. 릴리스 및 문서 동기화 절차 (`dev` → `main` + Tag/Release)

1. **릴리스 이슈 생성**: `.github/ISSUE_TEMPLATE/release.md`로 `vX.Y.Z` 릴리스 범위 정리
2. **문서 일괄 최신화 (필수)**:
   * [`README.md`](https://github.com/gdtknight/dotconfig/blob/main/README.md) · [`README.en.md`](https://github.com/gdtknight/dotconfig/blob/main/README.en.md): 변경된 모듈·명령 반영 (블록당 단일 명령 `bash` 규칙 유지)
   * GitHub Wiki (`gdtknight/dotconfig.wiki.git`): 관련 기술 페이지 업데이트 및 푸시
   * [`docs/ARCHITECTURE.ko.md`](https://github.com/gdtknight/dotconfig/blob/main/docs/ARCHITECTURE.ko.md) · [`docs/ARCHITECTURE.md`](https://github.com/gdtknight/dotconfig/blob/main/docs/ARCHITECTURE.md): 구조 변경 반영 여부 확인
3. **Release PR (`dev` → `main`) 생성 및 머지**:
   * `.github/PULL_REQUEST_TEMPLATE/release.md` 체크리스트 점검
   * `verify` CI (브랜치 정책, `bash -n`, `py_compile`, README 단일 명령 검사, `--dry-run`) 통과 후 `main` 머지
4. **버전 태그 푸시 & 자동 릴리스**:
   * `main` 최신 커밋 기준으로 태그(`vX.Y.Z`) 생성·푸시 시 [`.github/workflows/release.yml`](https://github.com/gdtknight/dotconfig/blob/main/.github/workflows/release.yml)이 `origin/main` 조상 여부 검증 후 GitHub Release 자동 생성
   * 태그 푸시 명령 예시:

     ```bash
     git tag v1.1.0 && git push origin v1.1.0
     ```
