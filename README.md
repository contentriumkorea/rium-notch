<p align="center"><img src="assets/cover.svg" alt="Rium Notch — macOS 노치에 담는 나만의 작업 공간" width="100%"></p>
<h1 align="center">Rium Notch</h1>
<p align="center"><strong>macOS 노치에 담는 나만의 작업 공간</strong><br>음악, 에이전트 상태와 자주 쓰는 도구를 노치에서 만나는 오픈소스 앱</p>
<p align="center"><a href="https://github.com/contentriumkorea/rium-notch/releases"><img src="https://img.shields.io/github/v/release/contentriumkorea/rium-notch" alt="Latest release"></a> <img src="https://img.shields.io/badge/macOS-14%2B%20%7C%20Apple%20silicon-blue" alt="macOS 14 이상, Apple silicon"> <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a></p>
<p align="center"><a href="#빠르게-시작하기">설치하기</a> · <a href="https://github.com/contentriumkorea/rium-notch/releases/download/v1.0.26/Rium-Notch-v1.0.26-macOS-arm64.dmg">Mac용 DMG 다운로드</a> · <a href="#사용-모습">사용 모습</a> · <a href="#적용-범위와-제한">상세 안내</a></p>

---

## 빠르게 시작하기

[![Rium Notch 1.0.26 DMG 다운로드](https://img.shields.io/badge/Rium%20Notch%201.0.26-Mac%20다운로드-1677d2?style=for-the-badge)](https://github.com/contentriumkorea/rium-notch/releases/download/v1.0.26/Rium-Notch-v1.0.26-macOS-arm64.dmg)

Apple silicon Mac과 macOS 14 이상이 필요합니다.

1. 리움노치가 실행 중이면 종료하고 내려받은 **DMG**를 여세요.
2. 위쪽 **Rium Notch** 아이콘을 아래쪽 **응용 프로그램(Applications)** 폴더로 끌어 놓으세요. 기존 앱이 있으면 **대치**를 선택하세요.
3. 복사가 끝나면 설치 디스크를 추출하고 **응용 프로그램** 폴더에서 리움노치를 여세요.

**DMG와 앱 모두 Developer ID로 서명하고 Apple 공증을 받았습니다.** [릴리스 및 체크섬 확인 →](https://github.com/contentriumkorea/rium-notch/releases/tag/v1.0.26)

## 필요한 순간, 노치에서

| 01 · 노치 | 02 · 미디어와 에이전트 | 03 · 빠른 도구 |
| :--- | :--- | :--- |
| **작업 중에도 가까이** | **상태를 한눈에** | **자주 쓰는 기능을 한곳에** |
| 노치에 포인터를 올려 카드와 탭을 열고 홈 카드 표시와 탭 순서를 조정합니다. | 재생 정보와 Codex·Claude 활동을 확인합니다. | 실시간 번역, 날씨, 일정, 시스템 모니터링, 인터넷 속도 측정과 AirDrop 전송을 사용합니다. |

## 사용 모습

<p align="center"><img src="assets/overview.svg" alt="노치에서 미디어, 에이전트 상태, 빠른 도구를 여는 기능 구성도" width="880"></p>

**노치의 작은 공간에서 필요한 화면으로 확장합니다.**

위 이미지는 앱 화면을 재현한 스크린샷이 아니라 기능 구성도입니다.

<details><summary><strong>추가 기능</strong></summary>

Google Calendar와 Google Tasks, 받아쓰기, AirDrop 및 스크린샷 감시, 텔레프롬프터가 포함되어 있습니다. 일부 기능은 macOS 권한과 별도의 설정이 필요합니다.

</details>

## 제공 형태

| 방식 | 사용 방법 |
| :--- | :--- |
| macOS DMG | [Rium Notch 1.0.26 DMG 다운로드](https://github.com/contentriumkorea/rium-notch/releases/download/v1.0.26/Rium-Notch-v1.0.26-macOS-arm64.dmg) · Apple Silicon, macOS 14 이상 |
| 기존 사용자 | 이전 버전에서 업데이트할 때는 DMG로 직접 설치하세요. macOS에서 일부 권한을 다시 요청할 수 있습니다. |
| 소스 코드 | 현재 공개 저장소의 소스는 배포 앱의 최신 변경사항을 모두 포함하지 않습니다. |

## 이렇게 사용하세요

```text
노치에 포인터 올리기 → 원하는 탭 선택 → 설정에서 사용할 기능 조정
```

**AirDrop**으로 파일을 공유하려면 접힌 노치에 파일을 끌어 놓고 받는 사람을 선택하세요. **설정 → 연동 → 스크린샷과 AirDrop**에서 스크린샷 감지, AirDrop 수신 감지, 화면 가장자리에 파일 표시를 각각 켜거나 끌 수 있습니다.

**노치 라이팅**은 노치를 접은 상태에서도 그대로 보입니다. 이때 창 높이가 라이팅과 효과에 맞춰 줄어들어 App Store 설치 인증 화면과 겹칠 가능성을 낮춥니다. 외장 모니터로 전환하거나 화면을 회전하고 배율을 바꾸면 조명 위치와 폭을 다시 맞춥니다. 플로팅 모드에서도 조명이 노치 양쪽 곡선을 따라 이어집니다.

**상단 왕복 조명**은 기본으로 꺼져 있습니다. **설정 → 모양 → 노치 조명 → 상단 왕복 조명**에서 노치 위를 두 줄기로 오가는 빛을 켤 수 있습니다. 기본 조명과 화면 가장자리를 도는 효과는 기존 설정대로 유지됩니다.

**홈 배경**은 노치 양쪽과 아래 모서리까지 이어집니다. 위쪽 메뉴로 갈수록 색이 옅어져 카드와 메뉴의 글씨를 읽기 편합니다.

**시스템 모니터링 상세 보기**에서 CPU, GPU, RAM 사용률과 최근 변화를 한눈에 볼 수 있습니다. GPU 행에는 Mac 전체의 GPU 사용률과 모델명이 표시됩니다. 사용률을 읽을 수 없을 때는 ‘—’로 표시됩니다.

**실시간 번역**은 macOS 26 이상에서 별도 팝업으로 열립니다. 메뉴 막대의 **리움노치** 또는 노치 오른쪽 **더보기**에서 **실시간 번역**을 선택하세요. 화면 위쪽 중앙에 뜨는 창에서 **Mac 소리** 또는 **마이크**를 고르고 **번역 시작**을 누르세요. 기본값은 영어에서 한국어로 번역하는 설정입니다.

- 기본 크기에서는 위에 한국어 번역이 큰 글씨로 세 줄, 아래에 영어 원문이 작은 글씨로 세 줄 보입니다. 번역을 기다리는 동안에도 인식된 단어가 원문에 바로 이어집니다.
- 번역과 원문은 각각 새 줄이 생길 때 기존 글이 위로 올라가고 그 아래에 새 글이 이어집니다. 긴 번역은 창 너비에 맞춰 줄을 바꿉니다. macOS에서 **동작 줄이기**를 켜면 전환 효과를 생략합니다.
- 위로 스크롤하면 지난 번역과 원문을 함께 볼 수 있습니다. 읽는 동안 새 자막이 와도 스크롤 위치를 유지합니다. **최신**을 누르거나 맨 아래로 스크롤하면 실시간 자막으로 돌아갑니다.
- 자막창과 설정창에는 가장자리를 따라 배경이 굴절되는 투명한 유리 효과를 적용했습니다. 창을 드래그하면 화면 가운데, 위쪽 중앙이나 맨 위에 맞춰집니다. 오른쪽 아래 모서리를 드래그하면 크기를 조절할 수 있습니다.
- 번역 중에는 자막창에 포인터를 올리면 설정과 중지 버튼이 보입니다. 오른쪽 위 닫기 버튼을 누르면 번역도 중지됩니다.
- **Mac 소리**는 음성 인식과 화면 및 시스템 오디오 녹음 권한을 사용합니다. **마이크**는 음성 인식과 마이크 권한을 사용합니다.
- Mac 소리 권한 안내가 뜨면 **설정 열기**를 눌러 **Rium Notch**를 허용하고 **다시 시도**를 누르세요. 이미 허용했다면 **앱 재시작**으로 리움노치만 다시 열고 **번역 시작**을 눌러 보세요.
- **재시작해도 권한 안내가 뜰 때**는 이전 버전의 권한이 남아 있을 수 있습니다. **시스템 설정 → 개인정보 보호 및 보안 → 화면 및 시스템 오디오 녹음**의 위쪽 목록에서 **Rium Notch**만 선택해 **제거(−)**를 누르세요. **추가(+) → 응용 프로그램 → Rium Notch**로 다시 등록해 켜고, macOS가 요청하면 **종료 및 다시 열기**를 선택하세요.
- 선택한 언어의 기기 내 음성 인식과 번역 언어 설치가 필요합니다. 오디오는 파일로 저장하지 않습니다. 원문과 번역은 각각 최근 120개까지 메모리에 보관하며 번역을 중지하면 지웁니다.
- 입력이나 언어를 바꾸면 번역이 멈춥니다. 다시 시작하려면 **번역 시작**을 누르세요. **더보기**에서도 **번역 중지**를 선택할 수 있습니다.

**작업** 탭에서는 뒤쪽 제목을 눌러 대화를 바꿀 수 있습니다. **Return 키**로 전송하고 **Shift + Return 키**로 줄을 바꿉니다. 닫은 작업은 해당 대화에 새 입력이나 활동이 생기면 다시 표시됩니다.

Codex Desktop을 연동한 경우 진행 중인 작업을 마친 뒤 ChatGPT를 완전히 종료하고 다시 실행해 주세요. 설정에서 Codex Desktop의 실제 연결 상태를 확인할 수 있습니다. ChatGPT 화면에 표시된 질문에 직접 답하거나 닫으려면 해당 대화를 열어 두고 리움노치에 손쉬운 사용 권한을 허용하세요. 닫기가 확인되지 않은 질문은 노치에 남습니다.

**일정과 할 일**에서 **Google 로그인**을 누르면 Google Calendar와 Google Tasks를 한 계정에 연결합니다. 처음 연결할 때는 Calendar API와 Tasks API를 활성화한 Google Cloud 프로젝트의 [데스크톱 앱 OAuth JSON](https://developers.google.com/identity/protocols/oauth2/native-app#creatingcred)을 선택합니다. 로그인과 권한 허용은 브라우저에서 한 번 진행합니다. 설정 파일과 로그인 정보는 이 Mac의 키체인에 보관합니다.

## 적용 범위와 제한

전체 기능·디자인, 다른 Mac에서의 설치, 기존 설정 유지와 자동 업데이트는 아직 검증 중입니다. 노치를 열 때 프레임이 떨어질 수 있고, Google·SKT 연결에 키체인 승인이 다시 필요할 수 있습니다. 음악 제어는 macOS 업데이트에 따라 동작이 달라질 수 있습니다. Codex·Claude 연동은 로컬 세션 정보를 읽습니다.

<details><summary><strong>English overview</strong></summary>

Rium Notch is a macOS notch utility for Apple silicon. Live translation from Mac audio or the microphone requires macOS 26 or later and installed on-device language models. Both the 1.0.26 disk image and the app are signed with Developer ID and notarized by Apple. Quit Rium Notch if it’s running, open the DMG and drag the app down to Applications. Replace the previous copy if prompted, then eject the disk image and launch the app from Applications. macOS may ask you to grant permissions again.

</details>

---
<p align="center"><strong>CONTENTRIUM</strong><br><a href="LICENSE">MIT License</a> · <a href="https://github.com/contentriumkorea/rium-notch/releases">Latest release</a></p>
<sub>타사 구성요소에는 별도 라이선스가 적용됩니다. 자세한 내용은 <a href="THIRD_PARTY_NOTICES.md">고지</a>를 참조하세요. Glance 및 다른 제품의 상표는 각 소유자에게 속합니다.</sub>
<p align="center"><a href="https://contentrium.com/"><img src="https://img.shields.io/badge/CONTENTRIUM-홈페이지%20바로가기-1677d2?style=for-the-badge" alt="Contentrium 홈페이지 바로가기"></a></p>
