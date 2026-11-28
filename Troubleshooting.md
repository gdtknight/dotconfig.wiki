# 트러블슈팅 및 환경 자동 보정

macOS, SSH 원격 서버, 42 클러스터 Linux 환경에서 발생한 문제를 설치 스크립트 및 설정 수준에서 자동 보정한 내역.

---

## 해결 내역 요약

| 겪은 문제 | 적용한 해결 | 구현 위치 |
| :--- | :--- | :--- |
| **Docker v29+ 환경에서 Antigravity IDE Dev Containers 기동 멈춤** | 내장 `devContainersSpecCLI.js`의 이벤트 상태 조건(`"start"===(i.status\|\|i.Status)`)에 `\|\|i.Action`이 빠져 컨테이너 준비를 인식 못 하는 문제를 `patch_antigravity_dev_containers()`가 설치 시 자동 패치 | [`install.sh`](https://github.com/gdtknight/dotconfig/blob/main/install.sh#L522-L538) |
| **AI 채팅 입력창에서 WhichKey 스페이스바 단축키 오동작** | Vim Normal 모드의 `space -> whichkey.show` 트리거가 AI 채팅 입력·터미널에서도 가로채기를 일으켜 `!antigravity.chatFocused && !inChat && !chatFocus && !chatInputHasFocus` 컨텍스트 가드로 격리 | [`keybindings.json`](https://github.com/gdtknight/dotconfig/blob/main/ide/antigravity-ide/keybindings.json#L105-L125) |
| **클러스터 NFS 홈 쿼터 제한 및 Rootless 환경** | `~/goinfre` 감지 시 `setup_goinfre_symlink()`가 `.vscode/extensions`, `.antigravity-ide/extensions` 및 Linux `~/.linuxbrew`, `~/.cache/Homebrew`를 내부 심볼릭 링크 손상 없이 격리하고, `Brewfile` macOS GUI 앱을 `if OS.mac?`로 분리 | [`install.sh`](https://github.com/gdtknight/dotconfig/blob/main/install.sh#L427-L470) · [`Brewfile`](https://github.com/gdtknight/dotconfig/blob/main/Brewfile) |
| **SSH 원격 접속 시 `EDITOR` 덮어쓰기 & Zsh 경로 꼬임** | `zsh/.zshrc`에서 Oh My Zsh 로딩 *이전*에 Homebrew `shellenv`를 초기화하고, `$SSH_CONNECTION`과 무관하게 설치된 `nvim`을 `EDITOR`로 우선 지정하며 `_dotconfig_repo_dir()`로 저장소 위치 동적 역추적 | [`zsh/.zshrc`](https://github.com/gdtknight/dotconfig/blob/main/zsh/.zshrc) |
| **Obsidian Vault 동적 인식 & 일반 마크다운 편집 폴백** | `obsidian.nvim` 설정이 iCloud Obsidian 폴더 내 모든 Vault를 알파벳순으로 자동 등록하고, Vault 바깥 마크다운 파일은 CWD 기준 `no-vault` 폴백 동작 | [`obsidian.nvim.lua`](https://github.com/gdtknight/dotconfig/blob/main/nvim/lua/plugins/obsidian.nvim.lua#L1-L42) |

---

## 참고 점검 명령

* 전체 변경 내역 사전 점검 (파일 시스템 미수정):

  ```bash
  ./install.sh --dry-run all
  ```

* 터미널 선택값 재설정:

  ```bash
  ./install.sh terminal -f
  ```

* 백업 저장소 경로 확인 (`~/.dotconfig_backups` 하위에 타임스탬프별 보존):

  ```bash
  ls -la ~/.dotconfig_backups
  ```
