# 다운로드 및 업데이트 · Offer King 2.9.1

[简体中文](../../DOWNLOAD.md) · [English](../en/DOWNLOAD.md) · [日本語](../ja/DOWNLOAD.md) · [한국어](DOWNLOAD.md)

[시작하기](README.md) · [AI 설정](AI-SETUP.md) · [공식 사전 배포판](https://github.com/YCC-Lover/Offer-King/releases/tag/v2.9.1)

## 기기에 맞는 파일 선택

- **Windows 10/11 x64**: [Offer-King-Setup-2.9.1.exe](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-Setup-2.9.1.exe) · 112,185,277바이트 · 서명되지 않은 NSIS 설치 파일
- **Android**(최소 SDK 24, 대상 36): [Offer-King-2.9.1-android-trial.apk](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/Offer-King-2.9.1-android-trial.apk) · 33,866,703바이트 · 개발용 서명

계정이나 개발 도구는 필요 없습니다. Latest 표시나 Source code 압축 파일 대신 위 파일을 받으세요. 아래 방법으로 파일을 확인한 뒤 기기 안내에 따라 설치합니다. 경고의 의미가 확실하지 않으면 중단하세요. 보안 기능을 끄지 마세요. macOS, iOS, Linux 설치 파일은 제공하지 않습니다.

**검증 범위:** Windows 실제 신규 설치·업데이트·제거와 Android 실기기 설치·업데이트·파일 권한 및 업데이트 후 AI 키 사용은 확인하지 못했습니다. 데스크톱 패키지 테스트와 APK 서명 확인은 실기기 검증을 대신할 수 없습니다. 먼저 가상 기록으로 시험해 보세요.

## 기존 데이터를 유지하려면

1. 이전 버전의 **설정 및 백업**에서 JSON을 내보내 앱 외부에 저장하고, 첨부 파일 원본도 따로 보관하세요. 백업에 키, AI 설정, 첨부 파일 내용은 들어 있지 않습니다. 서비스 제공업체 계정에도 접근할 수 있는지 확인하세요. **먼저 앱을 삭제하거나 데이터를 지우지 마세요.**
2. Windows: 변경 사항을 저장하고 앱을 종료한 뒤 같은 계정과 위치에서 설치하세요. Android: 같은 기기에서 APK를 열어 **업데이트**를 선택하세요. 2.9.0과 패키지명 및 개발자 서명이 같습니다. 서명 충돌, 다운그레이드, 삭제 경고가 나오면 중단하세요. 2.6.0 이하 체험판에서는 수동으로 다운로드해야 합니다. 기존 설치본과 호환되면 중간 버전은 필요 없습니다.
3. 버전, 지원 기록, 최근 메모, 첨부 및 AI 설정을 확인하세요. 목록이 비어 보이면 필터, 보관함, 기기 계정을 먼저 살펴보고 기존 백업을 덮어쓰지 마세요.

업데이트 후 작업별 모델, 검색 및 자동 조사 설정을 확인하세요. 확인하려고 초기 설정을 다시 적용할 필요는 없습니다. 2.9.1은 GitHub에서 받으세요. 바이두 공유 폴더에는 구버전 2.9.0만 있습니다.

<a id="updates"></a>

### 체험판 업데이트 확인

Windows 2.5.4 이상과 Android 체험판 2.6.1 이상에서는 **도움말 및 정보 → 앱 업데이트**에서 **시험 버전 알림도 받기**를 켠 다음 **업데이트 확인**을 누르세요. 무시한 버전이 있다면 알림을 복원하세요. 메뉴가 없으면 위 링크로 직접 받으세요. 자동 확인은 앱 사용 중 24시간에 최대 한 번입니다. 알림은 공식 페이지를 열 뿐 자동 다운로드하거나 설치하지 않습니다. Latest는 이전 정식 버전을 가리킬 수 있습니다.

[업데이트 화면 예시(중국어)](https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/42-update.png)

## 다운로드 파일 확인

다운로드 폴더에서 해당 파일의 PowerShell 명령 한 줄을 실행하세요. 인증서가 아니라 EXE 또는 APK의 해시 전체와 비교하세요. 일치는 파일이 같다는 뜻이며 보안을 보증하지 않습니다.

**Windows EXE · SHA-256**

`c6255c19ffd096d792b308482ef7ec3758f20a7a5224b1ab6e5b98661d1c4ce9`

**Android APK · SHA-256**

`62252d51b21fe942692f8794f0936e9fb6b0eea5616b01bffedd320801ab1e3d`

**Android 서명 인증서 · SHA-256**

`fde52feb5504b0aae58de3856dc6902d6fa52b75af26f00ec0fe20cd347520ae`

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-Setup-2.9.1.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Offer-King-2.9.1-android-trial.apk"
```

[SHA256SUMS.txt](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/SHA256SUMS.txt) · [TEST-RESULTS.md](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/TEST-RESULTS.md) · [TEST-RESULTS.json](https://github.com/YCC-Lover/Offer-King/releases/download/v2.9.1/TEST-RESULTS.json)
