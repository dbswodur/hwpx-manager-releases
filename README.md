<div align="center">

# HWPX Manager

**한글(`.hwpx`) 보고서의 사진을 한눈에 점검하고 안전하게 정리하는 데스크톱 앱**  
**Check, fix, and package every photo in your Hangul (`.hwpx`) reports with confidence**  
**Revisa, corrige y prepara todas las fotos de tus informes Hangul (`.hwpx`) sin complicaciones**

[![Version v1.0.84](https://img.shields.io/badge/Version-v1.0.84-2563EB?style=flat-square)](https://github.com/dbswodur/hwpx-manager-releases/releases/tag/v1.0.84)
[![Released 2026-12-07](https://img.shields.io/badge/Released-2026--12--07-4B5563?style=flat-square)](https://github.com/dbswodur/hwpx-manager-releases/releases/tag/v1.0.84)
[![macOS arm64 ~28.8 MB](https://img.shields.io/badge/macOS%20arm64-~28.8%20MB-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPX-Manager-1.0.84.dmg)
[![Windows x64 ~24.5 MB](https://img.shields.io/badge/Windows%20x64-~24.5%20MB-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-Setup-1.0.84.exe)
[![Free up to 3 images](https://img.shields.io/badge/Free-Up%20to%203%20images-16A34A?style=flat-square)](https://hwpx-landing.vercel.app)

[![Official Site · Pro (Polar)](https://img.shields.io/badge/Official%20Site%20%C2%B7%20Pro%20(Polar)-hwpx--landing.vercel.app-2563EB?style=for-the-badge)](https://hwpx-landing.vercel.app)

[한국어](#한국어) · [English](#english) · [Español](#español)

</div>

---

## 한국어

### HWPX Manager란?

보고서를 제출하기 직전에 사진이 빠졌거나 깨져 당황한 적이 있으신가요? **HWPX Manager (`v1.0.84`)**는 한글(`.hwpx`) 문서 안에 들어 있거나 외부 폴더에 연결된 모든 사진을 한 화면에 모아 보여 주고, 안전하게 고치고 정리할 수 있는 데스크톱 도구입니다.

복잡한 설정 없이 문서 파일을 끌어다 놓기만 하면 어떤 사진이 안전하게 들어 있고, 어떤 사진이 빠졌는지 바로 알 수 있습니다. **폴더에서 사진 파일을 옮기거나 바꾸면 목록이 알아서 자동으로 최신화**되므로, 직접 새로고침하지 않아도 항상 최신 상태를 보면서 작업할 수 있습니다.

> **공식 사이트 및 Pro 구매:** 제품 안내와 Pro 업그레이드(Polar 안전 결제)는 **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)** 에서 이용하실 수 있습니다.

---

### 다운로드 (`v1.0.84`)

![버전 v1.0.84](https://img.shields.io/badge/Version-v1.0.84-2563EB?style=flat-square)
![배포일 2026-12-07](https://img.shields.io/badge/Date-2026--12--07-4B5563?style=flat-square)
![macOS 용량 ~28.8 MB](https://img.shields.io/badge/macOS-~28.8%20MB-000000?style=flat-square&logo=apple&logoColor=white)
![Windows 용량 ~24.5 MB](https://img.shields.io/badge/Windows-~24.5%20MB-0078D6?style=flat-square&logo=windows&logoColor=white)

| 플랫폼 | 파일명 | 크기 | 최신 링크 (`latest`) | 버전 고정 링크 (`v1.0.84`) |
| :--- | :--- | :---: | :---: | :---: |
| **macOS** (Apple Silicon `arm64`) | `HWPX-Manager-1.0.84.dmg` | **≈28.8 MB**<br><sub>30,208,201 bytes</sub> | [![macOS 다운로드](https://img.shields.io/badge/Download-.dmg-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPX-Manager-1.0.84.dmg) | [v1.0.84 직접 받기](https://github.com/dbswodur/hwpx-manager-releases/releases/download/v1.0.84/HWPX-Manager-1.0.84.dmg) |
| **Windows 10/11** (`x64` Setup) | `HWPXManager-Setup-1.0.84.exe` | **≈24.5 MB**<br><sub>25,723,788 bytes</sub> | [![Windows 다운로드](https://img.shields.io/badge/Download-Setup%20.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-Setup-1.0.84.exe) | [v1.0.84 직접 받기](https://github.com/dbswodur/hwpx-manager-releases/releases/download/v1.0.84/HWPXManager-Setup-1.0.84.exe) |

- **배포일:** `2026-12-07`
- **체크섬 안내:** `v1.0.84`에는 별도의 `SHA256SUMS.txt` 파일이 포함되어 있지 않습니다(`build-80`에만 제공). 아래 **무결성 확인(SHA-256)** 섹션에 공식 해시값을 인라인으로 직접 기재해 두었으니 언제든 대조해 보실 수 있습니다.

---

### 보고서 빠른 시작 (4단계)

1. **`.hwpx` 파일 끌어다 놓기** — 작업 중인 한글 보고서를 앱 창에 그대로 드래그하면 문서 안의 사진 목록이 즉시 열립니다.
2. **빨간색으로 표시된 누락 사진 확인하기** — 빠졌거나 연결이 끊긴 사진이 빨간색으로 한눈에 드러납니다.
3. **파일 이름을 유지한 채 재지정·교체하기** — 폴더가 옮겨진 사진은 새 위치를 지정하고, 수정된 사진은 원래 파일 이름을 그대로 유지하면서 깔끔하게 교체합니다.
4. **용도에 맞게 `_share` 또는 `_link`로 저장하기** — 외부 전달·제출용은 모든 사진을 문서 안에 묶는 **`_share`**로, 가볍게 작업을 이어갈 때는 외부 폴더로 정리되는 **`_link`**로 저장합니다.

---

### 주요 기능

- **한눈에 보이는 사진 상태와 안전한 편집**: 문서 안의 이미지를 **`포함됨`**, **`연결됨`**, **`없음`**, **`손상됨`** 4가지 상태로 바로 구분해 보여 줍니다. 미리 보기, 교체, 이름 바꾸기, 경로 변경, 새 경로 지정은 물론 임시 저장·저장·취소·되돌리기를 지원해 실수 없이 작업할 수 있습니다.
- **자동 폴더 동기화**: 폴더에서 사진 파일을 옮기거나 이름을 바꾸거나 수정하면 **5초마다 목록이 알아서 자동으로 최신화**됩니다.
- **제출용(`_share`)과 경량 작업용(`_link`) 분리 저장**:
  - **`_share.hwpx` (전달·제출용)**: 모든 사진을 문서 안에 포함해 어느 PC에서 열어도 이미지가 깨지지 않으며, 용량이 기준의 80%를 넘으면 미리 알려 줍니다.
  - **`_link.hwpx` + `_link_images/` (가벼운 작업용)**: 사진을 전용 폴더로 깔끔하게 빼내어 연결하므로 대용량 보고서도 빠르고 가볍게 편집할 수 있습니다.
- **JPG/PNG 변환기 (Pro)**: 용량이 큰 PNG를 JPG로 줄이거나, 필요한 이미지를 JPG/PNG 간에 앱 안에서 바로 변환할 수 있습니다.
- **즉시 미리 보기**: 목록에서 사진을 바로 확인할 수 있습니다(Windows에서는 WMF 그림도 바로 미리 보기를 지원하며, macOS에서는 안내 표시로 안전하게 보여 줍니다).
- **빠른 필터와 `001/021` 진행 카운터**: 상태·태그·확장자별로 원하는 사진만 바로 골라 보고 버튼 한 번으로 필터를 초기화할 수 있으며, `001/021` 카운터로 큰 문서에서도 현재 위치를 쉽게 파악합니다.
- **풀 나이트 모드**: 야간이나 장시간 보고서 작업에도 눈이 편안한 다크 화면을 제공합니다.
- **30일 오프라인 사용 (Pro)**: 라이선스 활성화 후 인터넷이 없는 환경에서도 최대 30일간 Pro 기능을 그대로 사용할 수 있습니다.

---

### Free vs Pro

| 항목 | Free | Pro |
| :--- | :---: | :---: |
| `.hwpx` 파일당 관리 가능 이미지 | **최대 3장**<br><sub>실제 보고서 작업 흐름 체험</sub> | **무제한** |
| 상태 진단(`포함됨`/`연결됨`/`없음`/`손상됨`), 교체·재지정, `_share`/`_link` 저장, 자동 목록 갱신, 필터, 나이트 모드 | 포함 | 포함 |
| JPG/PNG 변환기 | — | **포함** |
| 인터넷 없이 최대 30일 사용 (오프라인 유예) | — | **포함** |
| 가격 | 무료 | **일시불 약 €35 / 약 $40**<br><sub>Polar 안전 결제 · 결제 기준 45,000 KRW</sub> |
| 라이선스 및 환불 | — | **영구 라이선스 · 14일 환불 보장** |

> **Pro 업그레이드:** **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)** 에서 **Polar**를 통해 한 번의 결제로 영구 라이선스를 안전하게 구매하실 수 있습니다.

---

### 변경 이력 (Changelog)

| 버전 | 배포일 | 주요 변경 사항 | 크기 |
| :--- | :---: | :--- | :---: |
| **`v1.0.84`** | `2026-12-07` | 사진별 폴더 열기 버튼(연결됨·없음 사진 전용), 원본/새 이미지 라벨이 있는 전/후 비교 화면, 창 공간을 활용하는 전체 이미지 보기, 카드 내 경로 표시, 경로 그대로 복사 및 창 간 복사·붙여넣기, 다른 창에서 열린 파일 안내, Windows 설치 마법사(Setup) 제공 및 안정성 개선 | macOS `≈28.8 MB`<br>Windows `≈24.5 MB` |
| **`v1.0.82`** | `2026-12-04` | 보이는 항목 선택·전체 선택 해제 필터 연동 수정, Tag A–D 한 줄 표시(D 주황색)·실시간 미리보기 태그 유지·미리보기 버튼 제거·지우기 전체 너비, 이름 바꾸기 패널 도움말 8개 추가, ThumbnailsAgent 오탐 수정으로 프로그램 이름 표시 | macOS `≈28.8 MB`<br>Windows `≈22.7 MB` |
| **`v1.0.81`** | `2026-12-01` | Free 버전 이미지 한도를 **최대 3장**으로 확대해 실제 보고서 흐름 체험 개선, `HWPX-Manager-1.0.81.dmg` 및 `HWPXManager.exe` 배포, README 인라인 SHA-256 해시 제공(`SHA256SUMS.txt`는 다음 릴리스에서 복원 예정) | macOS `≈28.8 MB`<br>Windows `≈22.7 MB` |
| **`build-80`** | `2026-12-01` | 첫 공개 릴리스: 5초 자동 폴더 감지, `_share`/`_link` 저장, JPG/PNG 변환기(Pro), Windows WMF 미리 보기, 세부 필터, `001/021` 카운터, 풀 나이트 모드, 30일 오프라인 라이선스, `SHA256SUMS.txt` 포함 | [릴리스 보기](https://github.com/dbswodur/hwpx-manager-releases/releases/tag/build-80) |

---

### 무결성 확인(SHA-256) 및 첫 실행 보안 안내

처음 앱을 실행할 때 macOS나 Windows에서 **"확인되지 않은 개발자"** 또는 **"Windows의 PC 보호"** 안내 창이 뜰 수 있습니다. 놀라지 않으셔도 됩니다. HWPX Manager는 현재 유료 Apple 공증이나 Windows EV 인증서 대신 **ad-hoc 서명**으로 배포되는 독립 개발 앱이기 때문에 운영체제가 처음 한 번만 사용자 확인을 요청하는 것입니다.

`v1.0.84`에는 별도의 `SHA256SUMS.txt` 파일이 첨부되어 있지 않으며(`build-80`에만 존재), 아래 공식 SHA-256 지문으로 다운로드한 파일이 원본과 100% 동일한지 언제든 직접 확인하실 수 있습니다.

| 파일명 | 공식 SHA-256 해시 (`v1.0.84`) |
| :--- | :--- |
| `HWPX-Manager-1.0.84.dmg` | `71ba252836dc333a5a83cb2f6bab257efb8c0b4d1ceb58a266bea639362d1fcc` |
| `HWPXManager-Setup-1.0.84.exe` | `fbdcba2b8b47c8b9f44fbd82d2af63e0c5010533f0c0a3f97a17134f1fbbecd0` |

#### macOS에서 처음 여는 방법 (1-2-3)

1. `HWPX-Manager-1.0.84.dmg`를 열고 **`HWPX Manager.app`**을 **응용 프로그램(Applications)** 폴더로 끌어다 놓습니다.
2. 처음 한 번만 `HWPX Manager.app`을 **우클릭 → 열기 → 열기 확인**으로 실행합니다 *(차단 메시지가 보이면 **시스템 설정 → 개인정보 보호 및 보안**에서 `그래도 열기`를 눌러 주세요)*.
3. 이후부터는 다른 일반 앱처럼 더블 클릭으로 바로 열립니다.

#### Windows에서 처음 여는 방법 (1-2-3)

1. `HWPXManager-Setup-1.0.84.exe`를 더블 클릭해 설치를 시작합니다 *(Windows SmartScreen *"Windows의 PC 보호"* 창이 나타나는 경우에만 **추가 정보 → 실행**을 눌러 진행해 주세요)*.
2. 화면에 표시되는 설치 마법사의 안내에 따라 HWPX Manager를 설치합니다.
3. 설치가 완료되면 **시작 메뉴** 또는 바탕 화면 바로 가기에서 HWPX Manager를 바로 실행할 수 있습니다.

<details>
<summary>선택 사항: 터미널·명령 프롬프트로 SHA-256 직접 확인하기 (클릭해서 펼치기)</summary>

파일을 다운로드한 폴더에서 아래 명령어를 실행한 뒤, 출력된 64자리 문자열이 위 표의 공식 SHA-256 해시와 정확히 일치하는지 비교하세요.

**macOS (터미널):**
```bash
shasum -a 256 HWPX-Manager-1.0.84.dmg
```

**Windows (명령 프롬프트 / CMD):**
```cmd
certutil -hashfile HWPXManager-Setup-1.0.84.exe SHA256
```

**Windows (PowerShell):**
```powershell
Get-FileHash HWPXManager-Setup-1.0.84.exe -Algorithm SHA256
```

</details>

---

## English

### What Is HWPX Manager?

Ever been minutes away from submitting a Hangul (`.hwpx`) report only to discover a missing or broken photo? **HWPX Manager (`v1.0.84`)** is a desktop app that shows every embedded and linked photo in your `.hwpx` document in one clear view so you can inspect, fix, and package your report safely.

Just drop your document into the window to immediately see which images are safely inside the file and which ones are missing or broken. **If you move, rename, or replace a photo in your folder, the list updates on its own**—no manual refreshing needed.

> **Official Site & Pro Checkout:** Learn more or upgrade to Pro (secure checkout via Polar) at **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**.

---

### Downloads (`v1.0.84`)

![Version v1.0.84](https://img.shields.io/badge/Version-v1.0.84-2563EB?style=flat-square)
![Date 2026-12-07](https://img.shields.io/badge/Date-2026--12--07-4B5563?style=flat-square)
![macOS size ~28.8 MB](https://img.shields.io/badge/macOS-~28.8%20MB-000000?style=flat-square&logo=apple&logoColor=white)
![Windows size ~24.5 MB](https://img.shields.io/badge/Windows-~24.5%20MB-0078D6?style=flat-square&logo=windows&logoColor=white)

| Platform | File Name | Size | Latest Link (`latest`) | Versioned Link (`v1.0.84`) |
| :--- | :--- | :---: | :---: | :---: |
| **macOS** (Apple Silicon `arm64`) | `HWPX-Manager-1.0.84.dmg` | **≈28.8 MB**<br><sub>30,208,201 bytes</sub> | [![Download macOS .dmg](https://img.shields.io/badge/Download-.dmg-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPX-Manager-1.0.84.dmg) | [Direct v1.0.84](https://github.com/dbswodur/hwpx-manager-releases/releases/download/v1.0.84/HWPX-Manager-1.0.84.dmg) |
| **Windows 10/11** (`x64` Setup) | `HWPXManager-Setup-1.0.84.exe` | **≈24.5 MB**<br><sub>25,723,788 bytes</sub> | [![Download Windows Setup .exe](https://img.shields.io/badge/Download-Setup%20.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-Setup-1.0.84.exe) | [Direct v1.0.84](https://github.com/dbswodur/hwpx-manager-releases/releases/download/v1.0.84/HWPXManager-Setup-1.0.84.exe) |

- **Published:** `2026-12-07`
- **Checksums note:** `v1.0.84` does not include a separate `SHA256SUMS.txt` asset (that file only existed in `build-80`). Both official SHA-256 hashes are listed inline in the **SHA-256 Verification** section below.

---

### 4-Step Report Quickstart

1. **Drag your `.hwpx` file in** — drop your report onto the app window and every image in the document appears right away.
2. **Spot what's missing in red** — missing or broken images are immediately highlighted in red so nothing slips past you.
3. **Relocate or replace while keeping the filename** — point moved photos to their new folder or swap in an updated image while preserving the original filename.
4. **Save as `_share` to deliver or `_link` to keep working light** — save as **`_share`** to bundle every photo inside one submission-ready file, or **`_link`** to keep images in a companion folder so your working file stays fast and light.

---

### Key Features

- **Clear image status & safe editing**: Instantly classifies every photo as **Embedded**, **Linked**, **Missing**, or **Broken**. Preview, replace, rename, change paths, or relink with confidence—backed by temporary save, save, cancel, and undo/revert.
- **Automatic live folder sync**: If you move, rename, or update a photo in your folder, **the list updates on its own every 5 seconds** so what you see always matches what's on disk.
- **Two purpose-built save modes (`_share` and `_link`)**:
  - **`_share.hwpx` (ready to deliver)**: Packs every photo inside a single file so nothing breaks when someone else opens it, with a clear heads-up if file size passes 80% of the recommended limit.
  - **`_link.hwpx` + `_link_images/` (lightweight editing)**: Keeps photos organized outside the document in a clean folder so heavy reports stay nimble while you edit.
- **JPG/PNG Converter (Pro)**: Convert images cleanly between JPG and PNG right inside the app to shrink oversized files or standardize formats.
- **Instant image previews**: Check photos right from the list (including native WMF preview on Windows, and a clear placeholder notice on macOS).
- **Quick filters & `001/021` counter**: Filter by status, tag, or file extension with a one-click reset, and always know where you are in large reports thanks to the `001/021` item counter.
- **Full Night Mode**: A complete dark theme designed to stay easy on your eyes during long editing sessions.
- **30 days offline (Pro)**: After activating your license online, keep using all Pro features for up to 30 days with no internet connection.

---

### Free vs Pro

| Feature | Free | Pro |
| :--- | :---: | :---: |
| Images per `.hwpx` file | **Up to 3 images**<br><sub>Test the full real workflow</sub> | **Unlimited** |
| Status check (Embedded/Linked/Missing/Broken), relink & replace, `_share` & `_link` save, live auto-refresh, filters, Night Mode | Included | Included |
| JPG/PNG Converter | — | **Included** |
| Up to 30 days offline (no internet needed) | — | **Included** |
| Price | Free | **One-time ~€35 / ~$40 approx.**<br><sub>Secure checkout via Polar · billed at 45,000 KRW</sub> |
| License & guarantee | — | **Permanent license · 14-day refund** |

> **Upgrade to Pro:** Get your permanent license securely via **Polar** at **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**.

---

### Changelog

| Version | Date | What's New | Size |
| :--- | :---: | :--- | :---: |
| **`v1.0.84`** | `2026-12-07` | Folder button per photo (linked/missing photos only), before/after comparison with Original/New labels, full-window image view, visible file path on each card, copy paths as-is & copy-paste across windows, open-in-another-window notice, Windows Setup installer, and stability fixes | macOS `≈28.8 MB`<br>Windows `≈24.5 MB` |
| **`v1.0.82`** | `2026-12-04` | Fixed Select visible / Deselect all with active filters and search, single-row Tag A-D (D in orange) with live preview keeping the tag, removed Preview button and full-width Clear, 8 new Rename-panel help tips, fixed false "open in another program (code 555)" (it was macOS ThumbnailsAgent, now shows the program name) | macOS `≈28.8 MB`<br>Windows `≈22.7 MB` |
| **`v1.0.81`** | `2026-12-01` | Increased Free limit to **3 images** to test the real report workflow end-to-end; published updated `HWPX-Manager-1.0.81.dmg` & `HWPXManager.exe` builds; added inline SHA-256 hashes (`SHA256SUMS.txt` returning in the next release) | macOS `≈28.8 MB`<br>Windows `≈22.7 MB` |
| **`build-80`** | `2026-12-01` | Initial public release: automatic 5-second folder refresh, `_share` / `_link` save modes, Pro JPG/PNG converter, Windows WMF preview, fine filters, `001/021` counter, full Night Mode, 30-day offline Pro license, and `SHA256SUMS.txt` | [View release](https://github.com/dbswodur/hwpx-manager-releases/releases/tag/build-80) |

---

### SHA-256 Verification & First-Launch Security Guide

The very first time you open HWPX Manager, macOS or Windows may show a quick warning (*"unidentified developer"* or *"Windows protected your PC"*). Don't worry—this is completely expected. Because HWPX Manager is an independent desktop app packaged with an **ad-hoc signature** (rather than a paid Apple notarization or Windows EV certificate), your operating system simply asks you to confirm once before opening it.

Because `v1.0.84` does not include a standalone `SHA256SUMS.txt` file (it was only bundled in `build-80`), you can verify your download anytime against the official inline SHA-256 fingerprints right here:

| File Name | Official SHA-256 Hash (`v1.0.84`) |
| :--- | :--- |
| `HWPX-Manager-1.0.84.dmg` | `71ba252836dc333a5a83cb2f6bab257efb8c0b4d1ceb58a266bea639362d1fcc` |
| `HWPXManager-Setup-1.0.84.exe` | `fbdcba2b8b47c8b9f44fbd82d2af63e0c5010533f0c0a3f97a17134f1fbbecd0` |

#### Opening on macOS for the first time (1-2-3)

1. Open `HWPX-Manager-1.0.84.dmg` and drag **`HWPX Manager.app`** into your **Applications** folder.
2. On the first launch only, **right-click** (or Control-click) `HWPX Manager.app` → click **Open** → confirm **Open** *(if blocked, go to **System Settings → Privacy & Security** and click **Open Anyway**)*.
3. After that, double-click the app normally like any other program.

#### Opening on Windows for the first time (1-2-3)

1. Double-click `HWPXManager-Setup-1.0.84.exe` to launch the installer *(only if Windows SmartScreen *"Windows protected your PC"* appears, click **More info** → **Run anyway**)*.
2. Follow the installation wizard steps to install HWPX Manager.
3. Once installed, open HWPX Manager anytime from the **Start menu** or its desktop shortcut.

<details>
<summary>Optional: Check the SHA-256 hash yourself via terminal (click to expand)</summary>

Run the command for your system in the folder where you downloaded the file and compare the 64-character output with the official SHA-256 table above.

**macOS (Terminal):**
```bash
shasum -a 256 HWPX-Manager-1.0.84.dmg
```

**Windows (Command Prompt / CMD):**
```cmd
certutil -hashfile HWPXManager-Setup-1.0.84.exe SHA256
```

**Windows (PowerShell):**
```powershell
Get-FileHash HWPXManager-Setup-1.0.84.exe -Algorithm SHA256
```

</details>

---

## Español

### ¿Qué es HWPX Manager?

¿Alguna vez has ido a entregar un informe de Hangul (`.hwpx`) y a última hora faltaba una foto o salía rota? **HWPX Manager (`v1.0.84`)** es una aplicación de escritorio que reúne en una sola vista todas las fotos incrustadas y enlazadas de tu documento `.hwpx` para que puedas revisarlas, corregirlas y dejar tu informe listo sin sustos.

Solo tienes que arrastrar tu documento a la ventana para ver al instante qué imágenes están seguras dentro del archivo y cuáles faltan o están dañadas. **Si mueves, renombras o cambias una foto en tu carpeta, la lista se actualiza sola**, sin tener que recargar nada a mano.

> **Web oficial y compra de Pro:** Más información y actualización a Pro (cobro seguro vía Polar) en **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**.

---

### Descargas (`v1.0.84`)

![Versión v1.0.84](https://img.shields.io/badge/Version-v1.0.84-2563EB?style=flat-square)
![Fecha 2026-12-07](https://img.shields.io/badge/Date-2026--12--07-4B5563?style=flat-square)
![Tamaño macOS ~28.8 MB](https://img.shields.io/badge/macOS-~28.8%20MB-000000?style=flat-square&logo=apple&logoColor=white)
![Tamaño Windows ~24.5 MB](https://img.shields.io/badge/Windows-~24.5%20MB-0078D6?style=flat-square&logo=windows&logoColor=white)

| Plataforma | Nombre del archivo | Tamaño | Enlace siempre actualizado (`latest`) | Enlace versionado (`v1.0.84`) |
| :--- | :--- | :---: | :---: | :---: |
| **macOS** (Apple Silicon `arm64`) | `HWPX-Manager-1.0.84.dmg` | **≈28.8 MB**<br><sub>30,208,201 bytes</sub> | [![Descargar macOS .dmg](https://img.shields.io/badge/Download-.dmg-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPX-Manager-1.0.84.dmg) | [Directo v1.0.84](https://github.com/dbswodur/hwpx-manager-releases/releases/download/v1.0.84/HWPX-Manager-1.0.84.dmg) |
| **Windows 10/11** (`x64` Setup) | `HWPXManager-Setup-1.0.84.exe` | **≈24.5 MB**<br><sub>25,723,788 bytes</sub> | [![Descargar Windows Setup .exe](https://img.shields.io/badge/Download-Setup%20.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-Setup-1.0.84.exe) | [Directo v1.0.84](https://github.com/dbswodur/hwpx-manager-releases/releases/download/v1.0.84/HWPXManager-Setup-1.0.84.exe) |

- **Fecha de publicación:** `2026-12-07`
- **Nota sobre verificaciones:** `v1.0.84` no incluye un archivo `SHA256SUMS.txt` aparte (solo existía en `build-80`). Tienes ambos hashes SHA-256 oficiales inline justo abajo en la sección **Verificación SHA-256**.

---

### Inicio rápido para informes en 4 pasos

1. **Arrastra tu `.hwpx`** — suelta tu informe dentro de la ventana y aparecerá al instante el listado completo de fotos.
2. **Mira qué falta en rojo** — las imágenes perdidas o dañadas destacan de inmediato en rojo para localizarlas en segundos.
3. **Reubica o sustituye manteniendo el nombre** — señala la nueva carpeta donde guardaste la foto o cámbiala por otra actualizada conservando el nombre original.
4. **Guarda como `_share` para entregar o `_link` para seguir ligero** — usa **`_share`** para entregar un único archivo con todas las fotos incrustadas, o **`_link`** para seguir trabajando con un documento ágil y ligero.

---

### Funciones clave

- **Estado claro de cada foto y edición sin miedo**: Clasifica cada imagen como **Incrustada**, **Enlazada**, **Falta** o **Dañada**. Permite vista previa, sustituir, renombrar, cambiar ruta o reubicar con guardado temporal, guardar, cancelar y deshacer para no perder nunca tu trabajo.
- **Actualización automática al vuelo**: Si mueves, renombras o editas una foto en tu carpeta, **la lista se actualiza sola cada 5 segundos**, manteniéndolo todo siempre al día.
- **Dos formas inteligentes de guardar (`_share` y `_link`)**:
  - **`_share.hwpx` (para entregar o enviar)**: Mete todas las fotos dentro del documento para que nunca se rompan al abrirlo en otro equipo, con un aviso útil si el peso supera el 80 % del límite recomendado.
  - **`_link.hwpx` + `_link_images/` (para seguir trabajando ligero)**: Separa las fotos en una carpeta ordenada junto al documento para que los informes grandes se abran y editen rápido.
- **Conversor JPG/PNG (Pro)**: Convierte imágenes entre JPG y PNG sin salir de la app para reducir archivos pesados o unificar formatos.
- **Vista previa al instante**: Revisa cada foto directamente en la lista (incluye vista previa nativa de archivos WMF en Windows y un indicador claro en macOS).
- **Filtros rápidos y contador `001/021`**: Filtra por estado, etiqueta o extensión y limpia los filtros con un solo clic, sabiendo siempre en qué punto vas gracias al contador `001/021`.
- **Modo noche completo**: Interfaz oscura pensada para cuidar la vista en sesiones largas de revisión.
- **30 días sin internet (Pro)**: Tras activar tu licencia con conexión, puedes seguir usando todas las funciones Pro hasta 30 días sin internet.

---

### Free vs Pro

| Función | Free | Pro |
| :--- | :---: | :---: |
| Imágenes por archivo `.hwpx` | **Hasta 3 imágenes**<br><sub>Para probar el flujo real completo</sub> | **Ilimitadas** |
| Diagnóstico (Incrustada/Enlazada/Falta/Dañada), reubicar/sustituir, guardar `_share` y `_link`, actualización automática, filtros y modo noche | Incluido | Incluido |
| Conversor JPG/PNG | — | **Incluido** |
| Hasta 30 días sin internet | — | **Incluido** |
| Precio | Gratis | **Pago único ~35 € / ~$40 aprox.**<br><sub>Cobro seguro vía Polar · cargo base 45.000 KRW</sub> |
| Licencia y garantía | — | **Licencia permanente · 14 días de reembolso** |

> **Comprar Pro:** Consigue tu licencia permanente con pago seguro vía **Polar** en **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**.

---

### Historial de versiones (Changelog)

| Versión | Fecha | Novedades | Tamaño |
| :--- | :---: | :--- | :---: |
| **`v1.0.84`** | `2026-12-07` | Botón de carpeta por foto (solo en fotos vinculadas o faltantes), comparador antes/después con etiquetas Original/Nueva, vista de imagen completa que aprovecha la ventana, ruta visible en la tarjeta, copiar ruta tal cual y copiar-pegar entre ventanas, aviso si el archivo está abierto en otra ventana, instalador Setup para Windows y mejoras de estabilidad | macOS `≈28.8 MB`<br>Windows `≈24.5 MB` |
| **`v1.0.82`** | `2026-12-04` | Marcar vistas y Desmarcar corregidos con filtros y búsqueda, Tag A–D en una línea (D naranja) con vista previa en vivo que conserva el tag, botón Vista previa eliminado y Limpiar a todo el ancho, 8 ayudas nuevas en el panel Renombrar, corregido falso "abierto en otro programa (cod. 555)" (era ThumbnailsAgent, ahora muestra el nombre) | macOS `≈28.8 MB`<br>Windows `≈22.7 MB` |
| **`v1.0.81`** | `2026-12-01` | Límite Free ampliado a **3 imágenes** para probar el flujo real de informes; nuevos instaladores `HWPX-Manager-1.0.81.dmg` y `HWPXManager.exe`; hashes SHA-256 inline en el README (`SHA256SUMS.txt` llegará en el próximo release) | macOS `≈28.8 MB`<br>Windows `≈22.7 MB` |
| **`build-80`** | `2026-12-01` | Primera publicación: actualización automática cada 5 s, guardado `_share`/`_link`, conversor JPG/PNG (Pro), vista previa WMF en Windows, filtros finos, contador `001/021`, modo noche completo, licencia Pro con 30 días offline y `SHA256SUMS.txt` | [Ver release](https://github.com/dbswodur/hwpx-manager-releases/releases/tag/build-80) |

---

### Verificación SHA-256 y aviso de primera apertura (firma ad-hoc)

La primera vez que abras HWPX Manager es completamente normal que macOS o Windows muestren un aviso (*"desarrollador no identificado"* o *"Windows protegió su PC"*). No significa que el archivo sea peligroso: simplemente es una app independiente distribuida con **firma ad-hoc** (sin certificado de pago de Apple ni certificado EV de Windows), así que tu sistema te pide confirmación solo la primera vez.

Como `v1.0.84` no trae un archivo `SHA256SUMS.txt` independiente (solo existía en `build-80`), aquí tienes las huellas SHA-256 oficiales inline para comprobar que tu descarga es 100 % auténtica:

| Archivo | Hash SHA-256 oficial (`v1.0.84`) |
| :--- | :--- |
| `HWPX-Manager-1.0.84.dmg` | `71ba252836dc333a5a83cb2f6bab257efb8c0b4d1ceb58a266bea639362d1fcc` |
| `HWPXManager-Setup-1.0.84.exe` | `fbdcba2b8b47c8b9f44fbd82d2af63e0c5010533f0c0a3f97a17134f1fbbecd0` |

#### Cómo abrirlo la primera vez en macOS (1-2-3)

1. Abre `HWPX-Manager-1.0.84.dmg` y arrastra **`HWPX Manager.app`** a tu carpeta **Aplicaciones**.
2. Solo la primera vez, haz **clic derecho** (o Control + clic) sobre `HWPX Manager.app` → **Abrir** → confirma en **Abrir** *(si aparece bloqueada, entra en **Ajustes del Sistema → Privacidad y seguridad** y pulsa **Abrir igualmente**)*.
3. A partir de ahí podrás abrirla con doble clic como cualquier otra app.

#### Cómo abrirlo la primera vez en Windows (1-2-3)

1. Haz doble clic sobre `HWPXManager-Setup-1.0.84.exe` para iniciar el instalador *(solo si aparece Windows SmartScreen *"Windows protegió su PC"*, haz clic en **Más información** → **Ejecutar de todas formas**)*.
2. Sigue los pasos del asistente de instalación para instalar HWPX Manager.
3. Cuando termine, abre HWPX Manager desde el **menú Inicio** o desde el acceso directo del escritorio.

<details>
<summary>Opcional: Comprobar el hash SHA-256 desde la terminal (haz clic para desplegar)</summary>

Ejecuta el comando de tu sistema en la carpeta donde descargaste el archivo y verifica que el código de 64 caracteres coincide exactamente con la tabla oficial de arriba.

**macOS (Terminal):**
```bash
shasum -a 256 HWPX-Manager-1.0.84.dmg
```

**Windows (Símbolo del sistema / CMD):**
```cmd
certutil -hashfile HWPXManager-Setup-1.0.84.exe SHA256
```

**Windows (PowerShell):**
```powershell
Get-FileHash HWPXManager-Setup-1.0.84.exe -Algorithm SHA256
```

</details>

