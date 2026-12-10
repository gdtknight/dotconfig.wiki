# Git 멀티 계정 · 터미널 · Tmux · Herdr TUI · 공용 폰트

[`install.sh`](https://github.com/gdtknight/dotconfig/blob/main/install.sh)의 전역 기반 → 셸 → Tmux → Herdr TUI → 터미널 설정 구조와 다중 계정 Git/SSH 격리 설계 명세.

---

## 1. Git 멀티 계정 및 SSH 격리 (`includeIf`)

한 머신에서 개인·회사·학교 계정을 병용할 때 저장소 리모트 URL 수정 없이 디렉터리 경로 기준으로 계정과 서명 키를 분리.

```text
~/Projects/
├── <account1>/      # ~/.gitconfig-<account1> 적용 (id_ed25519_<account1> + SSH 서명)
└── <account2>/      # ~/.gitconfig-<account2> 적용 (id_ed25519_<account2> + SSH 서명)
```

* **전역 기본 링크 (`link_git_base`)**: [`git/.gitconfig`](https://github.com/gdtknight/dotconfig/blob/main/git/.gitconfig) (`histogram` diff, `rebase.autoStash`, `gpg.format = ssh`, `commit.gpgsign = true`)와 `.gitignore`를 `all` 2단계에서 무인 연결
* **대화형 계정 마법사 (`setup_git_accounts`)**: `all` 8단계(GUI 단계 직전)에서 실행. `umask 077`로 저장소 밖 `~/.config/dotconfig/git-accounts.env` 생성 후 비실행 `load_git_accounts_env()` 파서로 안전 로딩(`export ` 접두어 지원) 및 `git config --file`로 `~/.gitconfig-<user>`·`~/.gitconfig.local` 기록
* **SSH 스코프 격리**: `sshCommand`를 `~/.gitconfig-<user>` 내부에만 한정해 일반 `~/.ssh/config` 호스트 규칙 보존
* **체크섬 Fail-Closed 검증**: `install.sh` GitHub 릴리스 바이너리 검증(`verify_github_release_archive`)은 기본적으로 `DOTCONFIG_REQUIRE_CHECKSUM=1` Fail-Closed 동작(우회 필요 시 명시적 `=0` 지정)
* **단독 실행**: 언제든 `./install.sh git`으로 기본 링크 + 계정 마법사를 함께 재실행 가능

---

## 2. GUI 단계 공용 폰트 (`install_fonts`)

GUI 단계(`run_gui_phase`) 진입 시 macOS·Linux 공통으로 `D2Coding`, `ComicShannsMono` Nerd Fonts 설치 보장.

* **macOS**: [`Brewfile`](https://github.com/gdtknight/dotconfig/blob/main/Brewfile) Cask 설치 후 `xattr -dr com.apple.quarantine` 해제 및 Swift `CTFontManagerRegisterFontsForURL`로 CoreText 즉시 등록
* **Linux**: 안전한 임시 디렉터리(`mktemp -d`)에 GitHub Releases `.zip` 다운로드 → `~/.local/share/fonts` 압축 해제 → `fc-cache -f` 갱신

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

## 4. Herdr TUI 독립 모듈 (`link_herdr`)

AI 코딩 에이전트용 터미널 멀티플렉서인 Herdr TUI(`herdr`, Desktop App `herdr-app`과 구분)를 `tmux` 직후 5단계(CLI 계층)에서 구성.

* 미설치 시 공식 TUI 스크립트(`https://herdr.dev/install.sh`)로 `~/.local/bin/herdr` 설치 (macOS·Ubuntu `sudo`·Rootless Linux 단일 경로, `herdr update` 호환)
* [`herdr/config.toml`](https://github.com/gdtknight/dotconfig/blob/main/herdr/config.toml) → `~/.config/herdr/config.toml` **파일 단위 심볼릭 링크** 연결 (`~/.config/herdr/` 내 소켓·로그·`session.json`·스냅샷 로컬 격리)
* 주요 설정: Catppuccin 테마, `tmux` 동일 `ctrl+a` 키바인딩, CJK IME 커서 보정
* 단독 실행 명령:

  ```bash
  ./install.sh herdr
  ```

---

## 5. 터미널 설정 및 미선택 링크 자동 정리 (`link_terminal`)

[`Brewfile`](https://github.com/gdtknight/dotconfig/blob/main/Brewfile)에서 터미널 Cask를 분리하고 GUI 단계에서 WezTerm 설치·링크 또는 건너뛰기를 선택.

### 선택 우선순위
1. CLI 플래그(`--terminal wezterm|none`) 또는 환경 변수(`DOTCONFIG_TERMINAL`)
2. 저장된 설정 파일 `~/.config/dotconfig/terminal.env` 재사용 (`-f` / `--force` 지정 시 재질문)
3. 대화형 터미널 프롬프트 (`1) WezTerm [기본값]`, `2) 건너뛰기`)
4. 비대화형(`NONINTERACTIVE=1` / TTY 없음) 시 기본값 `wezterm` 적용

### WezTerm 주요 구성 (`wezterm/wezterm.lua`)
* 폰트 폴백: `ComicShannsMono Nerd Font` + 한글 고정폭 `D2CodingLigature Nerd Font`
* IME 및 Alt 조합키(`send_composed_key_when_*_alt_is_pressed = false`), AI CLI 멀티라인 입력(`Shift+Enter` → `\x1b\r`, `Alt+Enter` 비활성화) 지원

### 선택별 동작 및 안전 정리

| 선택 | macOS Cask 설치 | 생성 링크 | 자동 정리 대상 (`unlink_repo_target`) |
| :--- | :--- | :--- | :--- |
| **`wezterm`** *(기본)* | `brew install --cask wezterm` | `~/.wezterm.lua` *(Linux config 포함)* | 없음 |
| **`none`** | 설치 안 함 | 없음 | 저장소를 가리키는 `~/.wezterm.lua`, `~/.config/wezterm/wezterm.lua` 제거 |

> `unlink_repo_target()`은 심볼릭 링크 대상이 현재 저장소 원본(`${REPO_DIR}/...`)과 정확히 일치할 때만 제거하며, 사용자 일반 파일·외부 링크·기설치 `.app` 번들은 삭제하지 않음.

* 저장된 선택 무시하고 터미널 재선택·전환:

  ```bash
  ./install.sh terminal -f
  ```

* 특정 터미널 비대화형 지정:

  ```bash
  ./install.sh --terminal wezterm terminal
  ```
