<div align="center">

# HWPX Manager

**HWPX Image Manager & Link Manager for Hangul (`.hwpx`) Documents**

[![Latest Build](https://img.shields.io/github/v/release/dbswodur/hwpx-manager-releases?label=Current%20Build&style=flat-square)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest)
[![macOS Apple Silicon](https://img.shields.io/badge/macOS-Apple%20Silicon%20(arm64)-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.zip)
[![Windows x64](https://img.shields.io/badge/Windows-10%2F11%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe)

### [Visit Official Site & Buy Pro → https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)

[![Buy Pro on Official Site](https://img.shields.io/badge/Official%20Site%20%26%20Buy%20Pro%20(Polar)-hwpx--landing.vercel.app-2563EB?style=for-the-badge)](https://hwpx-landing.vercel.app)

[English](#english) · [Español](#español) · [한국어](#한국어)

</div>

---

## English

> **Official distribution repository for HWPX Manager desktop builds (current: `build-80`).**
> For product walkthroughs, license activation, and **Pro checkout via Polar**, visit **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**.

### Downloads (Latest Build)

| Platform | Package | Download |
| :--- | :--- | :--- |
| **macOS** (Apple Silicon `arm64`) | `HWPXManager-mac-arm64.zip` | [![Download macOS](https://img.shields.io/badge/macOS%20arm64-Download%20.zip-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.zip) |
| **Windows 10/11** (`x64`, single standalone `.exe`) | `HWPXManager-win-x64.exe` | [![Download Windows](https://img.shields.io/badge/Windows%20x64-Download%20.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe) |
| **Checksums** (`SHA-256`) | `SHA256SUMS.txt` | [![Download Checksums](https://img.shields.io/badge/SHA--256-SHA256SUMS.txt-4B5563?style=for-the-badge)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/SHA256SUMS.txt) |

All download links always resolve to the latest published build on [Releases](https://github.com/dbswodur/hwpx-manager-releases/releases/latest).

### Key Features (`build-80`)

- **Live detection (`/api/watch`)**: Automatically checks for changes every **5 seconds**.
- **JPG/PNG Converter (Pro)**: Convert embedded document images cleanly between JPG and PNG.
- **Save As Shared / Linked modes**:
  - **Shared (`_share.hwpx`)**: Packages a self-contained document and warns when size exceeds **80%**.
  - **Linked (`_link.hwpx` + `_link_images/`)**: Externalizes images into a companion `_link_images` folder.
- **WMF preview**: Native **GDI+** rendering on **Windows**; displays a clean placeholder on **macOS**.
- **Fine filters & quick switcher**: Fine-grained filtering plus a **State / Tags / Extension** switcher with a one-click **Clear** button.
- **Record counter**: Zero-padded counter format (`001/021`) for quick visual tracking.
- **Full Night Mode**: Complete dark interface for low-light editing sessions.
- **30-day offline grace license**: Keep working offline for up to 30 days between license checks.

### Free vs Pro

| Feature | Free | Pro |
| :--- | :---: | :---: |
| Images per `.hwpx` file | Up to **2 images** | **Unlimited** |
| Core HWPX image & link management | Included | Included |
| JPG/PNG Converter | — | Included |
| 30-day offline grace license | — | Included |
| Price | Free | **45,000 KRW** *(charged via Polar; ~€35 / ~$40 indicative)* |
| License terms | — | **Lifetime license · 14-day refund** |

> **Upgrade to Pro:** Purchase securely via **Polar** on the official site → **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**

### SHA-256 Verification

Download `SHA256SUMS.txt` alongside your binary into the same folder, then verify integrity:

**macOS / Linux:**
```bash
sha256sum -c SHA256SUMS.txt
# On stock macOS without GNU coreutils:
shasum -a 256 -c SHA256SUMS.txt
```

**Windows (Command Prompt or PowerShell):**
```powershell
# Command Prompt
certutil -hashfile HWPXManager-win-x64.exe SHA256

# PowerShell
Get-FileHash HWPXManager-win-x64.exe -Algorithm SHA256
```
Compare the output hash against the corresponding line in `SHA256SUMS.txt`.

### First-Run Security Notice (Ad-hoc Signature / SmartScreen)

Current desktop builds are distributed without a paid Apple Developer ID notarization or EV Windows code-signing certificate:

- **macOS (Gatekeeper):** Because the app uses an ad-hoc signature, macOS may block double-clicking on first launch. **Right-click** `HWPXManager.app` → **Open** → confirm **Open** (or allow it in *System Settings → Privacy & Security*).
- **Windows (SmartScreen):** Windows Defender SmartScreen may display *"Windows protected your PC"*. Click **More info** → **Run anyway**.

Always verify the file against `SHA256SUMS.txt` before running.

---

## Español

**HWPX Manager** es un gestor de imágenes y enlaces para documentos `.hwpx` de Hangul (compilación actual: **`build-80`**).

> **Sitio oficial y compra de Pro (vía Polar):** **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**

- **Descargas (última compilación):** [macOS Apple Silicon `arm64` (.zip)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.zip) · [Windows 10/11 `x64` (.exe portable único)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe) · [SHA256SUMS.txt](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/SHA256SUMS.txt)
- **Funciones clave (`build-80`):** Detección en vivo vía `/api/watch` cada 5 s · Conversor JPG/PNG (Pro) · Guardar como Compartido (`_share.hwpx`, aviso si supera el 80 %) o Enlazado (`_link.hwpx` + carpeta `_link_images`) · Vista previa WMF vía GDI+ solo en Windows (marcador de posición en macOS) · Filtros finos y selector Estado/Etiquetas/Extensión con botón limpiar · Contador `001/021` · Modo noche completo · Licencia con periodo de gracia offline de 30 días.
- **Free vs Pro:** **Free** admite hasta **2 imágenes** por archivo `.hwpx`. **Pro** ofrece imágenes **ilimitadas** y conversor JPG/PNG por **45,000 KRW** (cargo real vía Polar; orientativo **~35 € / ~40 USD**), **licencia de por vida** y **reembolso de 14 días**.
- **Verificación y primer inicio:** Verifica los binarios con `sha256sum -c SHA256SUMS.txt` (macOS/Linux) o `certutil` / `Get-FileHash` (Windows). En macOS (firma ad-hoc), haz clic derecho → **Abrir** la primera vez; en Windows (SmartScreen), pulsa **Más información** → **Ejecutar de todas formas**.

---

## 한국어

**HWPX Manager**는 한글(`.hwpx`) 문서용 이미지·링크 매니저입니다(현재 빌드: **`build-80`**).

> **공식 사이트 및 Pro 구매 (Polar 결제):** **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**

- **최신 빌드 다운로드:** [macOS Apple Silicon `arm64` (.zip)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.zip) · [Windows 10/11 `x64` (단일 실행 `.exe`)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe) · [SHA256SUMS.txt](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/SHA256SUMS.txt)
- **주요 기능 (`build-80`):** `/api/watch` 기반 5초 간격 실시간 감지 · JPG/PNG 변환기(Pro) · 공유/링크 모드 저장(`_share.hwpx` 80% 초과 경고, `_link.hwpx` + `_link_images` 폴더) · Windows 전용 GDI+ 기반 WMF 미리보기(macOS는 플레이스홀더 표시) · 세부 필터 및 상태/태그/확장자 전환기와 초기화 버튼 · `001/021` 형식 레코드 카운터 · 풀 나이트 모드 · 30일 오프라인 유예 라이선스.
- **Free vs Pro:** **Free**는 `.hwpx` 파일당 최대 **2장**까지 지원합니다. **Pro**는 이미지 **무제한** 및 JPG/PNG 변환기를 포함하며, Polar 실제 결제 금액 **45,000 KRW**(참고 환산 **~€35 / ~$40**), **영구 라이선스**, **14일 환불 보장**을 제공합니다.
- **무결성 검증 및 최초 실행 안내:** `sha256sum -c SHA256SUMS.txt`(macOS/Linux) 또는 `certutil` / `Get-FileHash`(Windows)로 해시를 확인하세요. ad-hoc 서명 빌드는 최초 실행 시 macOS(Gatekeeper)에서 앱을 우클릭 → **열기**, Windows(SmartScreen)에서 **추가 정보** → **실행**을 선택하면 됩니다.
