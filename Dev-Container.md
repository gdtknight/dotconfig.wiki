# Dev Container 2.0 동적 생성기 (`devcontainer-init`)

외부 Python 패키지 의존성 없이 표준 라이브러리만으로 동작하는 Dev Container 구성 생성 엔진. [`zsh/.zshrc`](https://github.com/gdtknight/dotconfig/blob/main/zsh/.zshrc#L187-L236)에 셸 함수와 Zsh 탭 자동완성(`_devcontainer_init_completion`)으로 통합.

---

## 1. 지원 스택 템플릿 (9종)

[`devcontainers/`](https://github.com/gdtknight/dotconfig/tree/main/devcontainers) 경로 제공 목록:

* `42-c-valgrind`
* `devops-cloud`
* `fullstack-db`
* `go-backend`
* `java`
* `node-ts`
* `python-ai`
* `react-native`
* `rust`

---

## 2. 핵심 모듈 구성

| 파일 | 역할 | 동작 세부 사항 |
| :--- | :--- | :--- |
| [`version_fetcher.py`](https://github.com/gdtknight/dotconfig/blob/main/devcontainers/scripts/version_fetcher.py) | 스마트 버전 캐시 | `nodejs.org`, `endoflife.date`, `go.dev` 공식 API를 `1.5초` 타임아웃(`TIMEOUT_SECONDS = 1.5`)으로 조회 후 `~/.cache/dotconfig/devcontainer-versions.json`에 캐싱. 오프라인 환경에서는 즉시 `DEFAULT_FALLBACKS` 사용 |
| [`db_templates.py`](https://github.com/gdtknight/dotconfig/blob/main/devcontainers/scripts/db_templates.py) | Compose 사이드카 승격 | `--db`로 `postgres`, `redis`, `mysql`, `mongo` 중 1개 이상 선택 시 `render_compose_yaml()`이 영속 볼륨 포함 멀티 컨테이너 `docker-compose.yml`로 자동 승격 |
| [`init_devcontainer.py`](https://github.com/gdtknight/dotconfig/blob/main/devcontainers/scripts/init_devcontainer.py) | 듀얼 모드 CLI 엔진 | 대화형 마법사(`-i`) 및 비대화형 스크립트 플래그(`-y`) 동시 지원. 호스트 Neovim의 `devcontainer.nvim`(`<leader>D`) 키맵과 연동 |

### 주요 CLI 플래그

* `-v`, `--version`: SDK/언어 버전 지정 (`22`, `3.12`, `1.23` 등)
* `-p`, `--pkg`: 패키지 매니저 지정 (`pnpm`, `bun`, `yarn`, `npm`, `uv`, `poetry`, `gradle`, `maven`, `cargo`)
* `-d`, `--db`: 로컬 DB 사이드카 (쉼표 구분: `postgres`, `redis`, `mysql`, `mongo`)
* `--port`: 호스트 노출 포트 (`3000,8080` 등)
* `--nvim` / `--no-nvim`: 호스트 Neovim 설정 마운트 여부 제어
* `--docker-socket`: 호스트 Docker 소켓 바인딩 (Docker-outside-of-Docker)
* `--ai`: 컨테이너 내부 AI Agent CLI 사전 설치
* `--no-install`: 컨테이너 기동 시 의존성 자동 설치 생략

---

## 3. 실행 예시

* 대화형 마법사 실행 (실시간 활성 SDK 버전 목록 표시)

  ```bash
  devcontainer-init node-ts
  ```

* 비대화형 구성 (Node 22 + pnpm + PostgreSQL/Redis 사이드카 + 포트 3000, 8080)

  ```bash
  devcontainer-init node-ts --version 22 --pkg pnpm --db postgres,redis --port 3000,8080
  ```

* Python AI 환경 (Python 3.12 + uv + 포트 8888 + 컨테이너 내 AI Agent CLI 포함)

  ```bash
  devcontainer-init python-ai --version 3.12 --pkg uv --port 8888 --ai
  ```
