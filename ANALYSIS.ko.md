# Flectar Mail 소스 분석 (한국어)

- 원본: https://github.com/flectar/mail
- 스냅샷 커밋: `f30efacf6ea0a92ded64f05a7272860801dac9dc` (2026-12-17 03:30:46 +0100)
- 미러: https://github.com/dogebi/mail
- 소개 페이지: https://dogebi.github.io/mail/
- 라이선스: AGPL-3.0-only (원본 `LICENSE` 유지)

> 이 저장소는 원본 코드를 수정하지 않은 스냅샷 미러입니다. 추가된 것은 이 분석 문서, `site/` 소개 페이지, GitHub Pages 배포 워크플로뿐입니다.

## 1. 한 줄 요약

Flectar Mail은 Electron/WebView 없이 **Rust + Slint + Blitz**로 작성된 네이티브 메일·캘린더·연락처 클라이언트입니다. 메일 HTML은 Blitz(Rust HTML/CSS 렌더러)로 직접 렌더링하며 이메일 스크립트를 실행하지 않습니다. 원본 README 기준 유휴 사설 메모리는 약 18.2–18.3 MiB(PSS 102.9 MiB)입니다.

## 2. Rust인가?

예. 측정 기준(`src/`, `crates/`, `ui/`):

| 계층 | 언어 | 파일 수 | 줄 수 |
| --- | --- | ---: | ---: |
| 앱·코어·렌더러·패치 크레이트 | Rust (`.rs`) | 1,173 | 713,922 |
| UI 선언 | Slint (`.slint`) | 282 | 63,956 |
| 번역 | gettext `.po` | 15개 언어 | — |

- `Cargo.toml`: `rust-version = "1.95"`, edition 2024, 버전 `0.1.0-beta.1`, 라이선스 `AGPL-3.0-only`.
- UI는 Slint 1.19(`slint-project.json`: `ui/app.slint`, `ui/looks/flectar`).
- HTML/CSS 렌더링은 Dioxus 팀의 **Blitz**를 포크 패치해서 사용.
- 테스트 속성(`#[test]`/`#[tokio::test]`) 4,803개.
- Electron, WebView2, Chromium, Gecko 런타임 없음.

## 3. 저장소 구조

```
src/                         화면별 Rust 컨트롤러·런타임 (~6.4MB)
  account_controller.rs, compose_controller.rs, calendar.rs,
  contacts.rs, attachment_controller.rs, data_controller.rs,
  browser.rs, ai_features.rs, app_runtime.rs, ...
crates/
  flectar-mail-core/         로컬 우선 메일 엔진 (IMAP/POP3/SMTP/JMAP/CalDAV/CardDAV)
  flectar-spell/             맞춤법 검사
  macos-sandbox/             macOS 샌드박스 통합
  renderer-probe/            렌더러 진단
  blitz-dom/, blitz-paint/   Blitz 패치
  i-slint-*/                 Slint 백엔드·렌더러 패치 (winit, software, android)
  winit/, vello/, fontique/, jmap-client/,
  web_atoms/, smithay-clipboard/, spellbook/   패치 벤더 크레이트
ui/                          Slint UI (282 파일, 64k줄)
lang/                        15개 언어 번역 (ko 포함)
resources/screenshots/       앱 스크린샷·데모 데이터
docs/                        기능·성능·설치·디자인 시스템 문서
scripts/, packaging/, platform/  빌드·패키징·플랫폼 포트
patches/                     각 벤더 패치의 이유와 설명
```

워크스페이스 멤버(`Cargo.toml`): `crates/flectar-mail-core`, `crates/flectar-spell`, `crates/macos-sandbox`, `crates/renderer-probe`. 나머지 `crates/*`는 `[patch.crates-io]`로 연결된 포크입니다.

### 주요 패치 이유 (원본 주석 요약)
- `i-slint-core`: 감속 모션 설정 시 플릭이 즉시 멈추는 문제
- `i-slint-renderer-software`: 확대 이미지 가장자리 잘림
- `fontique`: 가변 폰트 이탤릭 기울기 방향
- `vello`: GPU에서 Calibri 글자 누락
- `jmap-client`: 앱 프록시/TLS 설정 미적용
- `web_atoms`: 시작 시 230KiB 메모리 절약
- `i-slint-backend-winit`/`smithay-clipboard`: Wayland 드래그앤드롭
- `winit`: macOS 키 누름 악센트 메뉴

## 4. 아키텍처

1. **UI (`ui/`, Slint)** — 데스크톱 풀/미니멀 워크스페이스, 태블릿·모바일 레이아웃, 무테두리 창, 테마/팔레트, 아이콘.
2. **컨트롤러 (`src/`, Rust)** — 화면 상태와 동작(계정, 작성, 캘린더, 연락처, 첨부, 데이터, 메일 표시, AI 기능 등).
3. **코어 (`crates/flectar-mail-core`)** — IMAP·POP3·SMTP·JMAP·CalDAV·CardDAV·WebDAV, 로컬 DB, 스레드/검색/오프라인, 가져오기, OpenPGP(GnuPG), 자동응답, 규칙, 스누즈, 번역 등.
4. **렌더링** — Blitz가 메일 HTML/CSS를 Rust에서 레이아웃·페인트. Slint 소프트웨어 렌더러 또는 GPU(Vello) 경로. 이메일 JS 미실행, 원격 이미지 기본 차단.
5. **플랫폼/패키징** — Windows, macOS, Linux, Android, iOS(사이드로드), HarmonyOS 커뮤니티 포트. AppImage/deb/rpm/Flatpak/MSIX/APK.

## 5. 기능 (README·docs 기준)

- 대화 스레드, 브라우저식 탭, 프로필·계정 색상, 전체/미니멀 레이아웃, 라이트/다크·컬러 팔레트, 무테두리 창
- 캘린더(CalDAV)·연락처(CardDAV)·파일(JMAP/WebDAV), 첨부 검색, 오프라인 미리보기
- 서명, OpenPGP/MIME 서명·암호화(데스크톱 GnuPG), 자동응답, 규칙, 차단, 중요도, 읽음 확인, 리마인더, 스누즈, 예약 전송, 실행 취소 전송, 구독 취소
- 가져오기: Thunderbird, K-9 Mail, mbox, `.eml`, Outlook `.msg`, maildir, Apple Mail, ZIP
- 저장공간 사용량, 스냅샷, 계정 백업, POP3 서버 규칙
- 맞춤법 검사, 번역, AI 기능, HTML 렌더링(CPU/GPU)
- 계정: Gmail, Outlook/Microsoft 365, 표준 IMAP/POP3/SMTP/JMAP

## 6. 성능 (원본 README 자체 측정)

Linux, IMAP 계정 1개(860메시지), 받은편지함 열고 HTML 뉴스레터 표시, 실행 60초 후, CPU 렌더러, 2회 실행 범위:

| 앱 | 사설 메모리 MiB | PSS MiB | 렌더러 |
| --- | ---: | ---: | --- |
| Flectar Mail | 18.2–18.3 | 102.9 | Blitz |
| Geary 46 | 126.1–126.2 | 309.6–311.4 | WebKitGTK |
| Evolution 3.56 | 191.0–192.2 | 395.0–395.9 | WebKitGTK |
| Thunderbird 159 | 244.1–248.1 | 424.4–427.1 | Gecko |
| Betterbird 153 | 243.9–247.8 | 411.9–419.7 | Gecko |
| Mailspring 1.26 | 311.4–314.9 | 551.1–551.7 | Chromium |
| Aerion 0.3.6 | 421.9–437.3 | 660.4–678.0 | WebKitGTK |

Windows(계정 7개, 미읽음 약 69,000): 작업 관리자 기준 창 열림 37.8 MiB, 트레이 닫힘 4.2 MiB. 재현 방법은 `docs/performance.md`.

## 7. 빌드·실행

Rust 1.95 이상 필요. 실제 검증 환경: rustc/cargo 1.96.0, Ubuntu(WSL2), cargo 빌드.

```bash
git clone https://github.com/dogebi/mail.git
cd mail
cargo build --bin flectar-mail
cargo run --bin flectar-mail
```

- Linux는 Secret Service 키링과 데스크톱 포털 필요(`docs/install.md`).
- 헤드리스 환경에서는 `Xvfb` 등 X 서버 필요.
- 빌드 타깃은 9p(/mnt/d)가 아닌 리눅스 파일시스템을 권장(`CARGO_TARGET_DIR`).

### 실제 실행 검증 결과

검증일: 2026-12-17, 환경: WSL2 Ubuntu, rustc/cargo 1.96.0, Mem 40GB.

- `cargo build --bin flectar-mail` **성공**. 전체 의존성 포함 약 28분, 메인 크레이트 `flectar-mail`만 6분 22초 소요. 피크 RSS 약 12.5GB.
  - 주의: Hermes 워커 cgroup 메모리 한도 4GB에서 rustc가 OOM(exit 137)으로 종료됨 → `systemd-run --user`로 한도 밖에서 빌드. 컨테이너/CI에서는 최소 8GB 이상 필요(권장 16GB).
- `CARGO_TARGET_DIR`는 리눅스 파일시스템(`~/.cache/flectar-target`) 사용. 빌드 산출물 디버그 바이너리 약 1.7GB.
- 실행: `Xvfb :99 -screen 0 1440x900x24`, `DISPLAY=:99 SLINT_BACKEND=winit-software`로 기동 성공.
  - 렌더러 로그: `FLECTAR_RENDERER {"active":"cpu","blitz":"vello-cpu","event":"selected","slint":"software","gpu_supported":true,"preferred":"cpu"}`.
  - 첫 화면: Flectar Mail 웰컴 — "Connect an account to get started." / Gmail·Outlook·다른 공급자 연결 / Enter code·Show QR code·Recovery code / Import accounts and mail / 하단 "Local data ready."
  - 디버그 빌드 실행 시 RSS 약 430MB(디버그 정보 포함).
- **미검증**: 실제 계정 로그인, Gmail/Outlook OAuth, IMAP 동기화, 키링/Secret Service·데스크톱 포털 연동, OpenPGP, 캘린더/연락처 동기화, 모바일/Windows/macOS 빌드. 자격 증명과 각 플랫폼 SDK가 필요하다.
- 실행 화면 캡처: `site/assets/run-welcome.webp` (Xvfb 화면 그대로).

## 8. 라이선스·재배포 주의

- AGPL-3.0-only. 원본 `LICENSE`, `LICENSING.md`, `THIRD_PARTY_NOTICES.md`, `TRADEMARKS.md`, `LICENSES/` 포함.
- `flectar-mail` 이름·아이콘은 원작자 상표. 이 미러/페이지는 비공식 분석·소개 목적.
- AGPL에 따라 수정 배포 시 소스 제공 및 동일 라이선스 의무.
- 스크린샷은 원본 저장소 리소스를 WebP로 최적화해 분석 페이지에 사용.
