# Dotconfig Wiki

macOS 및 Ubuntu(Rootless) 개발 환경 설정과 3사 AI 코딩 에이전트 하네스의 상세 설계·운영 문서 모음.

---

## 문서 목록

| 페이지 | 설명 |
| :--- | :--- |
| [아키텍처 (Architecture)](Architecture) | C4 계층도, 런타임 시퀀스, 계층형 설치 순서(`all`), 플랫폼별 심볼릭 링크 매핑, ADR-01~04 |
| [Architecture (English)](Architecture-EN) | C4 context, runtime workflows, module breakdown, symlink mapping, ADR-01 to ADR-04 (English) |
| [AI 에이전트 하네스](AI-Agent-Harness) | `agents/shared/` SSoT 구조, `hook.py` 보안 가드·단발성 Docker 포매터·알림, 13개 서브에이전트, MCP 동기화 |
| [Git 멀티 계정 · 터미널 · Tmux](Git-Multi-Account-and-Terminal) | `includeIf` Git/SSH 격리, GUI 공용 폰트, `tmux`·`herdr` 독립 모듈, WezTerm 기본 설정·자동 정리 |
| [Git 브랜치 전략 및 릴리스](Branch-Strategy-and-Release) | `main` 보호, Issue/PR → `dev` 통합, `dev` → `main` Release PR + README/Wiki 동기화 및 태그 자동 릴리스 |
| [트러블슈팅 & 환경 자동 보정](Troubleshooting) | Docker v29+ `i.Action` 패치, WhichKey 채팅 격리, `~/goinfre` 쿼터 보호, SSH `EDITOR`, Obsidian 폴백 |

---

## 관련 저장소 문서

* [메인 저장소 (`gdtknight/dotconfig`)](https://github.com/gdtknight/dotconfig)
* [README (한국어)](https://github.com/gdtknight/dotconfig/blob/main/README.md)
* [README (English)](https://github.com/gdtknight/dotconfig/blob/main/README.en.md)
* [저장소 에이전트 규칙 (`CLAUDE.ko.md`)](https://github.com/gdtknight/dotconfig/blob/main/CLAUDE.ko.md)
