# AI 에이전트 하네스 (3사 통합 동기화 & 생명주기 훅)

Claude Code, Google Antigravity(Gemini CLI), OpenAI Codex의 전역 지침, 서브에이전트, 공용 스킬, MCP 서버, 생명주기 훅을 단일 소스([`agents/shared/`](https://github.com/gdtknight/dotconfig/tree/main/agents/shared))로 통합 관리하는 구조 명세.

---

## 1. 3사 통합 동기화 (`./install.sh agents`)

* **Claude Code (`~/.claude/`)**: `CLAUDE.md`, `settings.json`, `rules`, `agents`(13종), `skills`(`graphify`, `llm-wiki`), `hooks`
* **Gemini / Antigravity (`~/.gemini/`)**: `GEMINI.md`, `settings.json`, `agents`, `config/{rules,config.json,hooks.json,hooks,mcp_config.json}`, `config/skills/`(서브에이전트 13종 `SKILL.md` + `graphify`, `llm-wiki`)
* **Codex (`~/.codex/`)**: `AGENTS.md`, `config.toml`, `rules`, `agents`(13종 TOML 래퍼), `hooks`, `skills/`(서브에이전트 13종 `SKILL.md` + `graphify`, `llm-wiki`)
* **자동 유지보수**: 깨진(dangling) 스킬 심볼릭 링크 자동 정리 후 미설치 CLI(`agy`, `claude`, `codex`) 순서대로 설치

---

## 2. 생명주기 훅 ([`hook.py`](https://github.com/gdtknight/dotconfig/blob/main/agents/shared/hooks/hook.py))

3사 훅 JSON 페이로드(`toolCall` vs `tool_name` / `tool_input`)를 `extract_tool_info()`로 정규화해 동일 파이프라인으로 처리.

| 훅 이벤트 | 역할 및 동작 |
| :--- | :--- |
| **`PreToolUse`** | • **파괴적 명령 선별 차단**: `shlex` 토큰 분리 및 래퍼(`sudo`, `env -S`, `nohup`, `sh -c`) 재귀 언래핑 후 `is_dangerous_rm`, `is_dangerous_chmod`로 `/`, `~`, `$HOME`, 시스템 핵심 디렉터리 삭제 및 재귀 `777`·`a+rwx` 차단 (`/tmp/...`, `~/.cache/...` 하위 정리는 허용)<br>• **Git/디스크 위험 명령 차단**: `git push --force`/`-f`/`-fu`(단 `--force-with-lease` 허용), `git reset --hard`, `git clean -f`, `git checkout . / -f`, `mkfs`, `dd` 차단 (`-C` 글로벌 옵션 포함)<br>• **시크릿·토큰 보호 & Fail-Closed**: `.env`, `git-accounts.env`, `id_ed25519*`/`id_rsa*`, `.netrc`/`.npmrc`, 인증 파일 및 심볼릭 링크·파일 쓰기 본문 시크릿(`gh[opusr]_`, `github_pat_`, `sk-ant-`, `sk-proj-`, `sk-`, `AIzaSy`, `AKIA`, `xox*`) 차단; 비정상 JSON 입력 포함 차단 시 `exit 2` 반환 |
| **`PostToolUse`** | • **단발성 컨테이너 자동 포매팅**: 파일 쓰기/수정 직후 `dotconfig-formatter:latest`를 `docker run --rm --network=none --cap-drop=ALL --security-opt=no-new-privileges --user`로 실행(`file_dir:/workspace` 단일 디렉터리 마운트, `8s` 타임아웃)<br>• **제외 규칙 & 폴백**: `.excalidraw.md`, `.excalidraw`는 `%%...%%` 블록 보호를 위해 Prettier 제외; Docker 비가용 시 로컬 포매터 바이너리(`4s` 타임아웃)로 폴백; CLI 훅 타임아웃 `15s`(`15000ms`) 정합 유지 |
| **`Stop`** | • **원래 창 포커스 알림**: macOS에서 `terminal-notifier`(`-activate`)와 AppleScript로 호출 앱(`Antigravity IDE`, `WezTerm`, `Alacritty`, `iTerm2`, `Terminal`)을 판별해 알림 클릭 시 작업 중이던 창 활성화 |

### 포매터 컨테이너 (`dotconfig-formatter:latest`)

[`docker/formatter/Dockerfile`](https://github.com/gdtknight/dotconfig/blob/main/docker/formatter/Dockerfile) (`debian:bookworm-slim`, 비루트 `formatter` 사용자, 패키지 버전 및 바이너리 SHA-256 검증 고정) 기반 이미지 빌드 명령:

```bash
./install.sh formatter
```

| 대상 언어 / 확장자 | 포매터 |
| :--- | :--- |
| `.js`, `.jsx`, `.ts`, `.tsx`, `.json`, `.md`, `.css`, `.scss` | `prettier --write` |
| `.py` | `ruff format` *(로컬 폴백 시 `black` 지원)* |
| `.java` | `google-java-format --replace` (v1.24.0) |
| `.c`, `.cpp`, `.cc`, `.h`, `.hpp` | `clang-format -i` |
| `.lua` | `stylua` |

---

## 3. 전문 서브에이전트 13종 & 모델 티어링

[`agents/shared/agents/`](https://github.com/gdtknight/dotconfig/tree/main/agents/shared/agents) 원본과 [`agents/codex/agents/`](https://github.com/gdtknight/dotconfig/tree/main/agents/codex/agents) TOML 래퍼 1:1 매핑.

| 분류 | 서브에이전트 | Claude | Codex Reasoning | Antigravity |
| :--- | :--- | :---: | :---: | :---: |
| **리뷰·품질** | `@code-reviewer`, `@security-reviewer`, `@quality-reviewer` | `opus` | `high` | `pro` |
| **디버그·개선** | `@debug-agent`, `@refactor-agent`, `@test-agent` | `opus` | `high` | `pro` |
| **문서 작성** | `@guide-writer`, `@human-writer` | `opus` | `high` | `pro` |
| **단위/통합 테스트** | `@unit-test-agent`, `@integration-test-agent` | `sonnet` | `medium` | `flash` |
| **Git·주석** | `@commit-agent`, `@github-agent`, `@docs-agent` | `sonnet` | `medium` | `flash` |

---

## 4. 공용 스킬 & MCP 서버 동기화

* **다중 파일 공용 스킬**: [`graphify`](https://github.com/gdtknight/dotconfig/tree/main/agents/shared/skills/graphify), [`llm-wiki`](https://github.com/gdtknight/dotconfig/tree/main/agents/shared/skills/llm-wiki) 디렉터리를 3사 `skills/` 경로로 자동 링크
* **MCP 동기화 ([`sync_mcp.py`](https://github.com/gdtknight/dotconfig/blob/main/agents/shared/sync_mcp.py))**: [`agents/shared/mcp.json`](https://github.com/gdtknight/dotconfig/blob/main/agents/shared/mcp.json) 선언을 아래 3사 포맷으로 동시 변환
  * Claude Code: `~/.claude.json`의 `mcpServers` 키 병합 (기존 인증/세션 상태 보존)
  * Gemini / Antigravity: `agents/gemini/mcp_config.json` (`serverUrl` 변환)
  * Codex: `agents/codex/config.toml` (`[mcp_servers.*]` TOML 블록)
