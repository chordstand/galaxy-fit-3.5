# 갤럭시 핏 3.5 — Galaxy Fit3 커스텀 펌웨어

**갤럭시 핏 3.5**는 Galaxy Fit3에서 알림 답장을 한글로 직접 입력할 수 있게 만든 개인 프로젝트입니다.

순정 Fit3는 빠른 답장 문구를 고르는 방식이라 원하는 문장을 그 자리에서 쓰기 어렵습니다. 그래서 천지인 한글 키보드를 직접 만들고, 매일 쓰면서 아쉬웠던 부분들을 하나씩 붙였습니다. 전 음절 한글 폰트, 스크린샷, 커스텀 앱 슬롯, 애니메이션 단축, 기호 매핑, 그리고 전송을 평소에는 막아 두는 보안 모드까지요.

> ⚠️ 개인 사용 목적의 실험 프로젝트입니다. Samsung 공식 펌웨어가 아니며, Samsung 순정 펌웨어를 재배포하지 않습니다. 올인원 설치 앱(펌웨어 내장)은 [Releases](https://github.com/chordstand/galaxy-fit-3.5/releases)에서 받을 수 있습니다. 설치 과정에서 벽돌이 될 위험이 있고, 그 책임은 설치한 본인에게 있습니다.

## 사진

| 워치페이스 | 한글 입력 | 기호 페이지 |
|---|---|---|
| ![워치페이스](images/01-watchface.jpg) | ![한글 입력 테스트](images/02-korean-input-test.jpg) | ![기호 페이지](images/03-symbol-page.jpg) |

| 직접 보내기 | 설정 |
|---|---|
| ![직접 보내기](images/04-direct-reply.jpg) | ![설정](images/05-settings.jpg) |

## 현재 버전

| 구성 | 버전 | 상태 |
|---|---|---|
| 커스텀 펌웨어 | v1.5.6 | 최신 준비본. 실기기 확인 전 (v1.5.4는 2026-12-22 실기기 확인 완료 보고를 받음, 항목별 결과는 별도 기록 없음) |
| 내맘대로 Fit 3 (폰 앱) | v2.7.19 | 펌웨어 v1.5.6과 폰트 파일 내장, 올인원 설치 앱 |
| 한글 폰트 파일 | kofont-28px-v2 | 전 음절 11,172자, 28px |

이전 실기기 확인 완료 세트였던 펌웨어 v1.4.1 + 내맘대로 Fit 3 v2.7.5에서 폰트 체인과 스크린샷, 커스텀 앱 진입을 손본 것이 v1.5.4이고, v1.5.5는 애니메이션 단계 표기를 바로잡고 전환마다 설정 파일을 열던 것을 캐시로 바꿨고, v1.5.6은 키보드 테스트 앱의 '끔' 글자 깨짐을 고친 것입니다. 폰 앱 v2.7.18는 자산 암호화·난독화, 워치페이스 안전 검사, 벡터 지도 MVP를 포함합니다.

## 주요 기능

### ⌨️ 한글 답장 키보드 (천지인 + 확장)

- **천지인 입력**: 익숙한 3×4 천지인 배열 그대로. 자음 순환(ㄱ→ㅋ→ㄲ), 모음 조합(ㅣㆍㅡ), 겹받침(값, 닭, 앉), 받침 이동(갑사), 자모 단위 삭제까지 지원합니다.
- **확장 4×5 레이아웃**: 자음이 펼쳐진 배열도 고를 수 있습니다. 쌍자음은 같은 자음을 빠르게 다시 눌러 입력합니다.
- **영어 키보드**: QWERTY와 T9(멀티탭) 두 배열을 모두 고를 수 있습니다.
- **전수 검증**: 한글 음절 11,172개 전체를 키 입력 시퀀스로 검증했습니다.
- **직접 보내기**: 빠른 답장 목록 맨 위에 "직접 보내기" 행이 생기고, 입력 후 전송하면 폰으로 답장이 나갑니다.
- **초안 유지**: 답장 쓰다 나가도 같은 알림을 다시 열면 쓰던 내용이 복원됩니다. 다른 알림에는 복원되지 않습니다.
- 약한 진동 기본값, 연타 시간 조절 등 키보드 설정은 밴드 설정 안에 "키보드 설정"으로 들어갑니다.

### 🔤 전 음절 28px 한글 폰트

순정 폰트는 자주 쓰는 음절만 담고 있어 핏·쵸·곱 같은 음절이 깨지거나 작게 보였습니다. 이 문제는 폰트 파일로 해결했습니다.

- **전 음절 11,172자**를 28px로 담은 폰트 파일을 밴드에 두고, 키보드 입력창에서 1차로 사용합니다. 완성 음절과 조합 중인 음절 모두 같은 크기로 보입니다. 한 줄에는 9자가 들어갑니다.
- 폰트 파일이 없거나 깨지면 입력창에 `NO FONT`를 표시하고 부품 합성 글리프로 균일하게 떨어집니다. 음절마다 크기가 섞이는 일은 없습니다.
- 키보드 테스트 앱(kbtest)도 실제 답장 키보드와 같은 폰트 체인을 쓰며, 상태줄에 `NAND OK` / `NO FILE` / `BAD`를 표시해 폰트 파일 상태를 바로 확인할 수 있습니다.
- 단독 자모(ㅊ만 입력한 경우)와 이모지는 아직 25px 부품 글리프라 확정 음절보다 작습니다.

### 📱 커스텀 앱 슬롯

- 밴드 **설정 안에 '커스텀 앱' 행**이 생겼습니다. 누르면 설치된 커스텀 앱(.f3x) 목록이 열리고, 눌러서 실행할 수 있습니다. 뒤로가기로 목록, 한 번 더 뒤로가기로 설정으로 돌아갑니다.
- 이전에는 키보드 테스트 앱을 거쳐 들어가는 우회법이 필요했지만, 이제 설정에서 바로 들어갑니다.

### 🙂 기호 페이지와 기호 매핑

- 자주 쓰는 표현 12칸(ㅋㅋ, ㅎㅎ, ㅠㅠ, ^^, ♥, 😂 등)을 한 번 눌러 입력합니다.
- **폰 앱에서 12칸을 직접 바꿀 수 있습니다.** 매핑을 바꾸면 재플래싱 없이 다음에 키보드를 열 때부터 반영됩니다.
- 밴드에 없는 그림 이모지는 단색 글리프 15종(👍😂😭♥★♪☀☁⚡✈☎✉⚠✓→)을 직접 그려 넣어 네모(tofu)로 깨지지 않게 했습니다.

### 📸 스크린샷

- 순정에는 없는 화면 캡처를 넣었습니다. 홈 버튼 두 번으로 현재 화면을 저장합니다.
- 홈 두 번 동작은 **둘 다 / 캡처만 / 설정만** 중에서 고를 수 있습니다.
- 캡처 저장 중(약 2초)에 들어온 다음 더블프레스도 대기열에 넣어 이어서 저장합니다. 연속으로 눌러도 매번 저장됩니다.
- 저장한 캡처는 밴드에서 미리보고 지울 수 있고, 폰 앱으로 가져와 갤러리에 저장할 수 있습니다.

### ⚡ 애니메이션 단축

- 화면 전환 애니메이션 단축을 **순정 / 절반 / 1/4 / 즉시** 네 단계로 고를 수 있습니다. "순정"은 단축을 끈 상태로, 애니메이션 자체를 끄는 게 아닙니다. 순정 슬라이드가 원래 62ms뿐이라 단계별 실제 시간은 **62 → 31 → 15 → 1ms**입니다(페이드는 150 → 75 → 37 → 1ms). 절반까지는 체감이 작고, 즉시는 한 프레임으로 끝납니다.
- 설정에서 바로 바꾸면 다음 전환부터 반영되고, 재부팅해도 유지됩니다. 전환할 때마다 설정 파일을 다시 열지 않도록 단계는 메모리에 캐시합니다.
- 순정 앱을 하나도 희생하지 않았습니다. 커스텀 앱·키보드 설정·애니메이션·두 번 누르기·전송 허용은 순정 설정 목록 안에 행으로 추가했고, 스크린샷은 앱 목록에 별도 슬롯으로 넣었습니다.

### 🔒 전송 허용 보안 모드

- 파일 전송 통로는 평소에 닫혀 있고, 밴드 설정에서 **"전송 허용"을 직접 눌렀을 때만 5분간** 열립니다. 시간이 지나면 자동으로 닫힙니다.
- 앱 설치·스크린샷 가져오기·기호 매핑·펌웨어 업로드 전에 밴드에서 먼저 켜야 합니다.

## 폰 앱

### 내맘대로 Fit 3 (폰 앱, v2.7.19)

설치·업데이트·사진·기호·워치페이스를 한 앱에 합친 전용 앱입니다. 펌웨어와 폰트 파일을 내장하고 있어, 업데이트는 버튼 하나로 이어집니다.

- **업데이트**: 폰트 전송+읽어확인 → 펌웨어 업로드+읽어확인 → 설치 → 버전 마커 확인 → 밴드 앱 설치까지 자동 진행. 어느 단계든 실패하면 완료라고 표시하지 않고 멈춥니다.
- **진단**: 밴드 폰트 파일의 존재·크기·해시와 펌웨어 버전 마커를 읽어 표시합니다.
- **사진**: 밴드 스크린샷 가져오기, 미리보기, 갤러리 저장
- **기호**: 기호 페이지 12칸 매핑 편집·전송 (밴드에서 깨지는 문자는 입력 단계에서 차단)
- **워치페이스**: 편집기와 현재 워치페이스 백업. 홈 화면 적용은 아직 실기기 확인이 끝나지 않은 실험 기능입니다.

## 다운로드와 설치 (올인원)

펌웨어·폰트·밴드 앱을 내장한 올인원 설치 앱을 [Releases](https://github.com/chordstand/galaxy-fit-3.5/releases)에서 받을 수 있습니다.

- 파일: `myfit3-v2.7.19.apk` (내맘대로 Fit 3 v2.7.19, 펌웨어 v1.5.6 내장)
- SHA-256: `4d303b4b8020bf455810d322d0d00544463546f8d9162fa20f46e1aa6cb86415`
- **실기기 확인 전** 준비본입니다. 제가 쓰는 기기(순정 펌웨어 R390XXU0AZA3 기준)에서만 확인해 왔고, 다른 펌웨어 버전에서는 동작을 보장하지 않습니다.

### 사용법

1. Releases에서 `myfit3-v2.7.19.apk`를 받아 폰에 설치합니다. 이미 앱이 있으면 삭제하지 말고 위에 덮어 설치하세요.
2. 밴드 충전 50% 이상, 폰과 밴드를 가까이 두고 Galaxy Wearable 앱을 완전히 종료합니다.
3. 밴드 설정 맨 아래에서 **'전송 허용 끔'** 행을 누릅니다. '켬'으로 바뀌고 5분만 열리니 바로 다음 단계로 가세요.
4. 내맘대로 Fit 3 앱을 열어 밴드를 선택하고 **업데이트** 메뉴에서 체크 항목을 전부 체크한 뒤 **버튼 하나로 업데이트 시작**을 누릅니다. 폰트·펌웨어 전송과 읽어확인, 설치(밴드 재시작, 몇 분)까지 자동 진행됩니다. 설치 중에는 밴드를 건드리지 마세요.
5. 밴드 화면이 돌아오면 설정 맨 아래 '전송 허용 끔' 행을 다시 누릅니다. 앱이 버전 마커 확인, 폰트 재확인, 밴드 앱 설치까지 이어서 마무리합니다. 앱이 기다리다 멈춰 있으면 **'전송 허용 켰어요 · 폰트 확인+앱 설치 계속'** 버튼을 누르세요.
6. 앱에 완료 문구가 뜨면 답장 키보드, 커스텀 앱 목록, 스크린샷을 밴드에서 확인합니다. 어느 단계든 실패하면 앱이 완료라고 표시하지 않고 멈추니, 그 문구를 확인하고 전송 허용을 다시 켠 뒤 재시도하세요.

첫 설치 때는 공장 초기화가 필요합니다(데이터가 지워집니다). 이미 갤럭시 핏 3.5를 쓰고 있으면 공장 초기화 없이 업데이트로 진행합니다.

## 주의사항

- **벽돌 위험이 있습니다.** 펌웨어를 건드리는 작업이라 잘못되면 밴드가 켜지지 않을 수 있습니다. 복구 경로를 확인하기 전에는 시작하지 마세요.
- **개인 사용 전제입니다.** Samsung 공식 제품이 아니며, 설치는 본인 기기에서 본인 책임으로 하세요.
- **백업 먼저**: 건강 데이터 동기화, 현재 펌웨어 버전 확인, 충전 50% 이상을 권장합니다.
- 키보드 같은 펌웨어 기능은 부분 패치가 안 돼서, 바꿀 때마다 전체 펌웨어(약 18MB)를 다시 올려야 합니다. 그래서 변경은 묶어서 반영합니다.
- 지원 범위는 제가 쓰는 기기와 펌웨어 버전을 기준으로 확인한 것까지입니다. 다른 버전에서는 동작을 보장하지 않습니다.
- 알려진 한계: 단독 자모·이모지는 25px로 확정 음절보다 작고, 인스타그램 알림에서 가끔 한글 자모가 분리돼 보이는 현상(순정에서도 발생)은 아직 해결하지 않았습니다.

## 만든 이유

Fit3는 가볍고 배터리가 오래가서 매일 차기 좋은데, 답장만은 폰을 꺼내야 했습니다. "밴드에서 한글 한 줄만 쓸 수 있으면"에서 시작해서, 결국 키보드·폰트·캡처·설정·보안까지 손보게 됐습니다. 같은 불편을 느끼는 분께 참고가 되면 좋겠습니다.

---

# Galaxy Fit 3.5 — Custom Firmware for Galaxy Fit3

**Galaxy Fit 3.5** is a personal project that adds direct Korean text input to notification replies on the Galaxy Fit3.

Stock Fit3 only lets you pick from canned quick replies, so typing the sentence you actually want is hard. I built a Cheonjiin Korean keyboard for it, then kept adding the things I missed in daily use: a full Hangul font, screenshots, a custom-app slot, animation shortening, symbol mapping, and a security mode that keeps the file-transfer channel closed by default.

> ⚠️ This is an experimental project for personal use. It is not official Samsung firmware, and no stock Samsung firmware is redistributed. The all-in-one installer app (firmware embedded) is available from [Releases](https://github.com/chordstand/galaxy-fit-3.5/releases). Flashing can brick your band, and that risk is yours.

## Current versions

| Component | Version | Status |
|---|---|---|
| Custom firmware | v1.5.6 | Latest build. Not yet checked on a real device (v1.5.4 was reported device-checked complete on 2026-12-22, item-level results not separately recorded) |
| My Fit 3 companion app (내맘대로 Fit 3) | v2.7.19 | Embeds firmware v1.5.6 and the font file; all-in-one installer |
| Hangul font file | kofont-28px-v2 | All 11,172 syllables at 28px |

v1.5.4 built on the previously device-confirmed set (firmware v1.4.1 + companion app v2.7.5), reworking the font chain, screenshots, and custom-app entry; v1.5.5 corrected the animation level labels and cached the level instead of opening the settings file on every transition; v1.5.6 fixes a broken '끔' (off) glyph in the keyboard test app. Companion app v2.7.18 adds asset encryption/obfuscation, watchface safety checks, and a vector-map MVP.

## Features

### ⌨️ Korean reply keyboard (Cheonjiin + expanded)

- **Cheonjiin input**: the familiar 3×4 layout, with consonant cycling (ㄱ→ㅋ→ㄲ), vowel composition (ㅣㆍㅡ), compound finals (값, 닭, 앉), final-consonant carry-over (갑사), and jamo-level deletion.
- **Expanded 4×5 layout**: an alternative with consonants spread out; double consonants by tapping the same key again quickly.
- **English keyboards**: both QWERTY and T9 (multi-tap) layouts.
- **Exhaustively verified**: all 11,172 Hangul syllables checked as key-input sequences.
- **Direct reply**: a "직접 보내기" (send directly) row at the top of the quick-reply list; type and send from the band.
- **Draft retention**: leave mid-reply and reopen the same notification to get your draft back. Drafts never restore into a different notification.
- Keyboard settings (weak haptics by default, repeat timing, and more) live inside the band's Settings as a "키보드 설정" row.

### 🔤 Full-syllable 28px Hangul font

The stock font only covers common syllables, so syllables like 핏, 쵸, and 곱 rendered broken or smaller. This is fixed with a font file.

- A font file with **all 11,172 syllables at 28px** lives on the band and is the primary font in the keyboard input field. Completed and composing syllables render at the same size, 9 characters per line.
- If the font file is missing or corrupt, the input field shows `NO FONT` and falls back uniformly to component-assembled glyphs — sizes never mix within a sentence.
- The keyboard test app (kbtest) uses the exact same font chain as the real reply keyboard and shows `NAND OK` / `NO FILE` / `BAD` in its status line.
- Standalone jamo (e.g. typing ㅊ alone) and emoji still use 25px component glyphs, smaller than confirmed syllables.

### 📱 Custom-app slot

- A **'커스텀 앱' (custom apps) row inside Settings** opens the list of installed custom apps (.f3x). Tap to run, back to the list, back again to Settings.
- No more detour through the keyboard test app to reach custom apps.

### 🙂 Symbol page and symbol mapping

- Twelve one-tap expressions (ㅋㅋ, ㅎㅎ, ㅠㅠ, ^^, ♥, 😂, …).
- **Remap all 12 slots from the phone app.** Changes apply the next time the keyboard opens, no reflashing.
- Fifteen monochrome glyphs (👍😂😭♥★♪☀☁⚡✈☎✉⚠✓→) drawn in for emoji the band lacks, so they don't render as tofu boxes.

### 📸 Screenshots

- Screen capture, which stock firmware doesn't have: double-press the home button to save the current screen.
- Double-press behavior is configurable: **both / capture only / settings only**.
- A double-press that arrives while a capture is still saving (~2s) is queued and captured next, so rapid repeated captures all save.
- Preview and delete captures on the band, or pull them into the phone gallery via the companion app.

### ⚡ Animation shortening

- Screen-transition shortening can be set to **stock / half / quarter / instant**. "Stock" means the shortening is off, not the animation itself. The stock slide is only 62 ms to begin with, so the actual times are **62 → 31 → 15 → 1 ms** (fades: 150 → 75 → 37 → 1 ms). Half is barely noticeable; instant ends in a single frame.
- Changes made in Settings apply from the next transition and are kept across reboots. The level is cached in memory so transitions do not reopen the settings file every time.
- No stock app was sacrificed: custom apps, keyboard settings, animation, double-press mode, and transfer permission are rows added inside the stock Settings list, and screenshots got their own slot in the app list.

### 🔒 Transfer-permission security mode

- The file-transfer channel stays closed by default and opens for **5 minutes only when you tap "전송 허용" (allow transfer) in the band's Settings**. It closes automatically afterwards.
- App installs, screenshot pulls, symbol mapping, and firmware uploads all require enabling it on the band first.

## Phone app

### My Fit 3 (내맘대로 Fit 3, phone app v2.7.19)

One app for install/update, photos, symbols, and watchfaces. It embeds the firmware and font file, so updating is a single-button flow.

- **Update**: font transfer + read-back check → firmware upload + read-back check → install → version-marker verification → band app install, all automatic. If any step fails, it stops instead of claiming completion.
- **Diagnostics**: reads back the band font file's presence, size, and hash, plus the firmware version marker.
- **Photos**: pull band screenshots, preview, save to gallery.
- **Symbols**: edit and send the 12-slot symbol mapping (characters that break on the band are blocked at input).
- **Watchfaces**: an editor and current-watchface backup. Applying to the home screen is still experimental and not fully device-verified.

## Download and installation (all-in-one)

The all-in-one installer app, with firmware, font, and band apps embedded, is available from [Releases](https://github.com/chordstand/galaxy-fit-3.5/releases).

- File: `myfit3-v2.7.19.apk` (My Fit 3 v2.7.19, firmware v1.5.6 embedded)
- SHA-256: `4d303b4b8020bf455810d322d0d00544463546f8d9162fa20f46e1aa6cb86415`
- This build is **not yet checked on a real device**. It has only been developed against my own band (stock firmware R390XXU0AZA3); other firmware versions are not guaranteed to work.

### How to use

1. Download `myfit3-v2.7.19.apk` from Releases and install it on your phone. If the app is already installed, install over it — do not uninstall first.
2. Charge the band above 50%, keep phone and band close, and fully close the Galaxy Wearable app.
3. Tap the **'전송 허용 끔'** (allow transfer: off) row at the bottom of the band's Settings. It switches to on and stays open for 5 minutes, so move to the next step right away.
4. Open My Fit 3, select your band, open the **업데이트** (update) menu, tick every checkbox, and tap **버튼 하나로 업데이트 시작** (start one-button update). Font/firmware transfer, read-back checks, and installation (band restart, a few minutes) run automatically. Do not touch the band while it installs.
5. When the band screen returns, tap the '전송 허용 끔' row at the bottom of Settings again. The app finishes version-marker verification, font re-check, and band-app installation. If the app is waiting, tap **'전송 허용 켰어요 · 폰트 확인+앱 설치 계속'**.
6. When the app shows completion, check the reply keyboard, custom-app list, and screenshots on the band. If any step fails, the app stops instead of claiming completion — read its message, re-enable transfer permission, and retry.

First-time installation requires a factory reset (data is erased). If you already run Galaxy Fit 3.5, update without a factory reset.

## Cautions

- **Bricking risk.** This modifies firmware; a bad flash can leave the band unbootable. Don't start before you know your recovery path.
- **Personal use only.** Not an official Samsung product; install on your own device at your own risk.
- **Back up first**: sync health data, check your current firmware version, and charge above 50%.
- Firmware features like the keyboard can't be patched partially — every change means re-uploading the full firmware (~18MB), so changes are batched.
- Support covers only the device and firmware version I use and have checked. Other versions are not guaranteed to work.
- Known limits: standalone jamo and emoji render at 25px, smaller than confirmed syllables; occasional Hangul jamo separation in Instagram notifications (also present on stock) is not yet fixed.

## Why I built this

The Fit3 is light and its battery lasts, so it's great to wear every day — except replies meant pulling out my phone. It started with "if only I could type one line of Korean on the band" and grew into the keyboard, font, capture, settings, and security work above. I hope it's a useful reference for anyone with the same itch.
