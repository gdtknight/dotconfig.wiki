# Git 멀티 계정 · 터미널 · Tmux · 공용 폰트

[`install.sh`](https://github.com/gdtknight/dotconfig/blob/main/install.sh)의 전역 기반 → 셸 → Tmux → 터미널 선택 구조와 다중 계정 Git/SSH 격리 설계 명세.

---

## 1. Git 멀티 계정 및 SSH 격리 (`includeIf`)

한 머신에서 개인·회사·학교 계정을 병용할 때 저장소 리모트 URL 수정 없이 디렉터리 경로 기준으로 계정과 서명 키를 분리.

```text
~/Projects/
├── <account1>/      # ~/.gitconfig-<account1> 적용 (id_ed25519_<account1> + SSH 서명)
└── <account2>/      # ~/.gitconfig-<account2> 적용 (id_ed25519_<account2> + SSH 서명)
```

* **전역 기본 링크 (`link_git_base`)**: [`git/.gitconfig`](https://github.com/gdtknight/dotconfig/blob/main/git/.gitconfig) (`histogram` diff, `rebase.autoStash`, `gpg.format = ssh`, `commit.gpgsign = true`)와 `.gitignore`를 `all` 2단계에서 무인 연결
* **대화형 계정 마법사 (`setup_git_accounts`)**: `all` 맨 마지막 9단계에서 실행. 개인 계정 정보와 키 경로를 저장소 밖 `~/.config/dotconfig/git-accounts.env` 및 `~/.gitconfig.local`에만 생성
* **SSH 스코프 격리**: `sshCommand`를 `~/.gitconfig-<user>` 내부에만 한정해 일반 `~/.ssh/config` 호스트 규칙 보존
* **단독 실행**: 언제든 `./install.sh git`으로 기본 링크 + 계정 마법사를 함께 재실행 가능

---

## 2. 1단계 공용 폰트 (`install_fonts`)

`all` 실행 시 1단계 `packages` 직후 macOS·Linux 공통으로 `D2Coding`, `ComicShannsMono` Nerd Fonts 설치 보장.

* **macOS**: [`Brewfile`](https://github.com/gdtknight/dotconfig/blob/main/Brewfile) Cask 설치 후 `xattr -dr com.apple.quarantine` 해제 및 Swift `CTFontManagerRegisterFontsForURL`로 CoreText 즉시 등록
* **Linux**: GitHub Releases `.zip` 다운로드 → `~/.local/share/fonts` 압축 해제 → `fc-cache -f` 갱신

---

## 3. Tmux 독립 모듈 (`link_tmux`)

GUI 터미널 선택과 분리해 `zsh` 직후 4단계에서 먼저 구성 (GUI 없는 Linux/SSH 원격 노드에서도 독립 동작).

* [`tmux/tmux.conf`](https://github.com/gdtknight/dotconfig/blob/main/tmux/tmux.conf) → `~/.tmux.conf` 링크
* TPM(`~/.tmux/plugins/tpm`) 자동 클론 및 `install_plugins`로 플러그인 9종 동기화 (`tmux-sensible`, `vim-tmux-navigator`, `tmux-pain-control`, `tmux-logging`, `tmux-yank`, `tmux2k`, `tmux-pomodoro-plus`, `tmux-resurrect`, `tmux-continuum`)
* 단독 실행 명령:

  ```bash
  ./install.sh tmux
  ```

---

## 4. 터미널 선택 및 미선택 링크 자동 정리 (`link_terminal`)

[`Brewfile`](https://github.com/gdtknight/dotconfig/blob/main/Brewfile)에서 터미널 Cask를 분리하고 5단계에서 사용자 선택 1종만 설치·링크.

### 선택 우선순위
1. CLI 플래그(`--terminal alacritty|wezterm|none`) 또는 환경 변수(`DOTCONFIG_TERMINAL`)
2. 저장된 설정 파일 `~/.config/dotconfig/terminal.env` 재사용 (`-f` / `--force` 지정 시 재질문)
3. 대화형 터미널 프롬프트 (`1) Alacritty [기본값]`, `2) WezTerm`, `3) 건너뛰기`)
4. 비대화형(`NONINTERACTIVE=1` / TTY 없음) 시 기본값 `alacritty` 적용

### 선택별 동작 및 안전 정리

| 선택 | macOS Cask 설치 | 생성 링크 | 자동 정리 대상 (`unlink_repo_target`) |
| :--- | :--- | :--- | :--- |
| **`alacritty`** *(기본)* | `brew install --cask alacritty` | `~/.config/alacritty` | 저장소를 가리키는 `~/.wezterm.lua`, `~/.config/wezterm/wezterm.lua` |
| **`wezterm`** | `brew install --cask wezterm` | `~/.wezterm.lua` *(Linux config 포함)* | 저장소를 가리키는 `~/.config/alacritty` |
| **`none`** | 설치 안 함 | 없음 | 저장소를 가리키는 Alacritty / WezTerm 링크 모두 제거 |

> `unlink_repo_target()`은 심볼릭 링크 대상이 현재 저장소 원본(`${REPO_DIR}/...`)과 정확히 일치할 때만 제거하며, 사용자 일반 파일·외부 링크·기설치 `.app` 번들은 삭제하지 않음.

* 저장된 선택 무시하고 터미널 재선택·전환:

  ```bash
  ./install.sh terminal -f
  ```

* 특정 터미널 비대화형 지정:

  ```bash
  ./install.sh --terminal wezterm terminal
  ```
