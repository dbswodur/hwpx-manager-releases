<div align="center">

# HWPX Manager - HWPX 이미지 연결 관리자

**한글(`.hwpx`) 문서의 포함·연결 이미지를 한눈에 점검하고 안전하게 관리하는 데스크톱 도구**

[![Latest Build](https://img.shields.io/github/v/release/dbswodur/hwpx-manager-releases?label=Latest%20Build&style=flat-square)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest)
[![macOS Apple Silicon](https://img.shields.io/badge/macOS-Apple%20Silicon%20(arm64)-000000?style=flat-square&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.dmg)
[![Windows x64](https://img.shields.io/badge/Windows-10%2F11%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe)

### [공식 사이트 바로가기 및 Pro 구매하기 → https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)

[![공식 사이트 · Pro 구매 (Polar)](https://img.shields.io/badge/Official%20Site%20%C2%B7%20Pro%20(Polar)-hwpx--landing.vercel.app-2563EB?style=for-the-badge)](https://hwpx-landing.vercel.app)

[한국어](#한국어) · [English](#english) · [Español](#español)

</div>

---

## 한국어

**HWPX Manager - HWPX 이미지 연결 관리자**는 한글(`.hwpx`) 문서 안의 이미지와 외부 이미지 연결 상태를 한눈에 확인하고 편집·정리할 수 있는 데스크톱 앱입니다(현재 빌드: **`build-80`**).

문서 속 이미지의 상태를 **`포함됨`**, **`연결됨`**, **`없음`**, **`손상됨`**으로 명확하게 구분해 표시하며, **`전체`** / **`이미지`** / **`태그`** 보기와 함께 **`미리 보기`**, **`교체`**, **`이름 바꾸기`**, **`경로 변경`**, **`새 경로 지정`**, **`임시 저장`**, **`저장`**, **`취소`**, **`되돌리기`** 작업을 안정적으로 지원합니다.

> **공식 사이트 및 Pro 구매 (Polar 결제):** 제품 소개, 사용 안내, 라이선스 활성화 및 Pro 업그레이드는 공식 사이트 **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)** 에서 이용하실 수 있습니다.

### 다운로드 (최신 빌드)

| 플랫폼 | 파일명 | 다운로드 |
| :--- | :--- | :--- |
| **macOS** (Apple Silicon `arm64`, `.dmg`) | `HWPXManager-mac-arm64.dmg` | [![macOS 다운로드](https://img.shields.io/badge/macOS%20arm64-Download%20.dmg-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.dmg) |
| **Windows 10/11** (`x64`, 단일 실행 `.exe`) | `HWPXManager-win-x64.exe` | [![Windows 다운로드](https://img.shields.io/badge/Windows%20x64-Download%20.exe-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe) |
| **체크섬** (`SHA-256`) | `SHA256SUMS.txt` | [![SHA256SUMS.txt 다운로드](https://img.shields.io/badge/SHA--256-SHA256SUMS.txt-4B5563?style=for-the-badge)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/SHA256SUMS.txt) |

모든 다운로드 링크는 별도의 버전 고정 없이 [최신 릴리스](https://github.com/dbswodur/hwpx-manager-releases/releases/latest)에 게시된 최신 빌드로 자동 연결됩니다.

### 주요 기능 (`build-80`)

- **상태 진단 및 안전한 편집 흐름**: 문서 내 이미지를 **`포함됨`**, **`연결됨`**, **`없음`**, **`손상됨`** 4가지 상태로 즉시 분류합니다. **`전체`** · **`이미지`** · **`태그`** 기준으로 항목을 살펴보며 **`교체`**, **`이름 바꾸기`**, **`경로 변경`**, **`새 경로 지정`**을 수행하고, **`임시 저장`**, **`저장`**, **`취소`**, **`되돌리기`**로 안전하게 작업을 반영하거나 복구할 수 있습니다.
- **실시간 감지 (`/api/watch`)**: **5초 간격**으로 문서와 연결된 이미지 파일의 변경 여부를 자동 감지해 목록을 최신 상태로 유지합니다.
- **JPG/PNG 변환기 (Pro)**: 문서 내 이미지를 용도에 맞게 JPG와 PNG 형식으로 깔끔하게 상호 변환합니다.
- **공유용 / 연결용 다른 이름으로 저장**:
  - **공유용 저장 (`_share.hwpx`)**: 이미지를 문서 내부에 모두 포함해 바로 전달할 수 있는 독립 파일로 저장하며, 문서 용량이 기준의 **80%를 초과할 경우 경고**를 표시합니다.
  - **연결용 저장 (`_link.hwpx` + `_link_images/` 폴더)**: 이미지를 외부 `_link_images` 폴더로 분리해 연결함으로써 가벼운 문서 구조를 유지합니다.
- **WMF `미리 보기`**: **Windows**에서는 네이티브 **GDI+** 렌더링으로 WMF 이미지를 바로 **`미리 보기`** 할 수 있으며, **macOS**에서는 전용 자리 표시자(placeholder)로 안내합니다.
- **세부 필터 및 빠른 선택기**: 정밀 필터와 **상태 / 태그 / 확장자** 전환 선택기를 제공하며, **`지우기`** 버튼 한 번으로 설정된 필터를 즉시 초기화할 수 있습니다.
- **항목 카운터 (`001/021`)**: 자릿수를 맞춘 `001/021` 형식 카운터로 대용량 문서의 이미지 진행 상황을 직관적으로 파악합니다.
- **풀 나이트 모드**: 어두운 환경과 장시간 편집 작업에 적합한 완전한 다크 테마 인터페이스를 지원합니다.
- **30일 오프라인 유예 라이선스**: 온라인 라이선스 확인 이후 최대 **30일간 오프라인 환경**에서도 끊김 없이 Pro 기능을 사용할 수 있습니다.

### Free vs Pro

| 항목 | Free | Pro |
| :--- | :---: | :---: |
| `.hwpx` 파일당 관리 가능 이미지 | 최대 **2장** | **무제한** |
| 기본 이미지·연결 관리 (`포함됨`/`연결됨`/`없음`/`손상됨`, `교체`, `경로 변경`, `새 경로 지정` 등) | 지원 | 지원 |
| JPG/PNG 변환기 | — | 지원 |
| 30일 오프라인 유예 라이선스 | — | 지원 |
| 가격 | 무료 | **45,000 KRW** *(Polar 결제)* |
| 라이선스 조건 | — | **영구 라이선스 · 14일 환불 보장** |

> **Pro 구매 안내:** 공식 사이트 **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)** 에서 **Polar**를 통해 안전하게 구매하실 수 있습니다.

### SHA-256 무결성 검증

실행 파일과 같은 폴더에 `SHA256SUMS.txt`를 다운로드한 뒤 아래 명령어로 무결성을 검증하세요.

**macOS / Linux:**
```bash
# 기본 macOS (shasum)
shasum -a 256 -c SHA256SUMS.txt

# GNU coreutils 환경 (sha256sum)
sha256sum -c SHA256SUMS.txt
```

**Windows (명령 프롬프트 / PowerShell):**
```powershell
# 명령 프롬프트 (CMD)
certutil -hashfile HWPXManager-win-x64.exe SHA256

# PowerShell
Get-FileHash HWPXManager-win-x64.exe -Algorithm SHA256
```

출력된 해시값이 `SHA256SUMS.txt`의 해당 파일 해시와 정확히 일치하는지 확인하세요.

### 최초 실행 시 보안 안내 (ad-hoc 서명 · Gatekeeper / SmartScreen)

현재 배포 빌드는 유료 Apple Developer ID 공증 및 Windows EV 코드 서명 없이 **ad-hoc 서명**으로 패키징되어 있어 최초 실행 시 운영체제 보안 경고가 표시될 수 있습니다.

- **macOS (Gatekeeper):** `.dmg`를 열어 `HWPX Manager.app`을 **응용 프로그램(Applications)** 폴더로 드래그한 뒤 실행하세요. ad-hoc 서명 앱이므로 더블 클릭 시 실행이 차단될 수 있습니다. 앱을 **우클릭 → 열기 → 열기 확인**으로 실행하거나, *시스템 설정 → 개인정보 보호 및 보안*에서 실행을 허용하세요.
- **Windows (SmartScreen):** *"Windows의 PC 보호"* 경고가 나타나면 **추가 정보 → 실행**을 선택하세요.

실행 전 반드시 `SHA256SUMS.txt`로 파일 무결성을 검증하시기 바랍니다.

---

## English

- **Overview (`build-80`):** Desktop image and link manager for Hangul (`.hwpx`) documents with live `/api/watch` detection every 5 seconds.
- **Latest Downloads:** [macOS Apple Silicon `arm64` (.dmg)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.dmg) · [Windows 10/11 `x64` (.exe)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe) · [SHA256SUMS.txt](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/SHA256SUMS.txt)
- **Key Features:** Save as Shared (`_share.hwpx`, 80% size warning) or Linked (`_link.hwpx` + `_link_images/`), JPG/PNG converter (Pro), Windows GDI+ WMF preview (placeholder on macOS), fine filters (State/Tags/Extension with clear), `001/021` counter, and full Night Mode.
- **Free vs Pro:** Free supports up to **2 images per file**; Pro unlocks **unlimited images**, JPG/PNG conversion, and a **30-day offline grace** lifetime license (**45,000 KRW** via Polar, **14-day refund**).
- **Security & Full Details:** Ad-hoc signed builds—verify `SHA256SUMS.txt`, then use right-click → **Open** on macOS (Gatekeeper) or **More info → Run anyway** on Windows (SmartScreen). Visit **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)** for full details and Pro checkout.

---

## Español

- **Qué es (`build-80`):** Gestor de escritorio de imágenes y enlaces para documentos `.hwpx` de Hangul con detección en vivo mediante `/api/watch` cada 5 segundos.
- **Descargas (última compilación):** [macOS Apple Silicon `arm64` (.dmg)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-mac-arm64.dmg) · [Windows 10/11 `x64` (.exe)](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/HWPXManager-win-x64.exe) · [SHA256SUMS.txt](https://github.com/dbswodur/hwpx-manager-releases/releases/latest/download/SHA256SUMS.txt)
- **Funciones clave:** Guardar como Compartido (`_share.hwpx`, aviso al superar el 80 %) o Enlazado (`_link.hwpx` + `_link_images/`), conversor JPG/PNG (Pro), vista previa WMF vía GDI+ en Windows (marcador en macOS), filtros finos (Estado/Etiquetas/Extensión con botón limpiar), contador `001/021` y modo noche completo.
- **Free vs Pro:** **Free** admite hasta **2 imágenes por archivo**; **Pro** incluye imágenes **ilimitadas**, conversor JPG/PNG y **licencia de por vida** con periodo de gracia offline de **30 días** (**45,000 KRW** vía Polar, **reembolso de 14 días**).
- **Seguridad y detalles completos:** Las compilaciones usan firma ad-hoc; verifica `SHA256SUMS.txt` y usa clic derecho → **Abrir** en macOS (Gatekeeper) o **Más información → Ejecutar de todas formas** en Windows (SmartScreen). Más detalles y compra de Pro en **[https://hwpx-landing.vercel.app](https://hwpx-landing.vercel.app)**.
