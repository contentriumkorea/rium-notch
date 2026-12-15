<p align="center"><img src="assets/cover.svg" alt="Rium Notch — macOS 노치에 담는 나만의 작업 공간" width="100%"></p>
<h1 align="center">Rium Notch</h1>
<p align="center"><strong>macOS 노치에 담는 나만의 작업 공간</strong><br>음악, 에이전트 상태와 자주 쓰는 도구를 노치에서 만나는 오픈소스 앱</p>
<p align="center"><a href="https://github.com/contentriumkorea/rium-notch/releases"><img src="https://img.shields.io/github/v/release/contentriumkorea/rium-notch" alt="Latest release"></a> <img src="https://img.shields.io/badge/macOS-14%2B%20%7C%20Apple%20silicon-blue" alt="macOS 14 이상, Apple silicon"> <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a></p>
<p align="center"><a href="#빠르게-시작하기">설치하기</a> · <a href="https://github.com/contentriumkorea/rium-notch/releases/download/v1.0.12/Rium-Notch-v1.0.12-macOS-arm64.dmg">Mac 다운로드</a> · <a href="#사용-모습">사용 모습</a> · <a href="#적용-범위와-제한">상세 안내</a></p>

---

## 빠르게 시작하기

[![Rium Notch 1.0.12 다운로드](https://img.shields.io/badge/Rium%20Notch%201.0.12-Mac%20다운로드-1677d2?style=for-the-badge)](https://github.com/contentriumkorea/rium-notch/releases/download/v1.0.12/Rium-Notch-v1.0.12-macOS-arm64.dmg)

macOS 14 이상과 Apple Silicon Mac이 필요합니다. DMG를 열어 **Rium Notch.app**을 **Applications** 폴더에 복사하세요. 기존 버전에서 자동 업데이트는 아직 검증되지 않아 직접 설치해야 합니다.

앱은 자체 서명됐으며 Apple 공증을 받지 않아 macOS에서 실행이 차단될 수 있습니다. 다른 Mac에서의 설치와 실행은 아직 검증하지 않았습니다. [릴리스 및 체크섬 확인 →](https://github.com/contentriumkorea/rium-notch/releases/tag/v1.0.12)

## 필요한 순간, 노치에서

| 01 · 노치 | 02 · 미디어와 에이전트 | 03 · 빠른 도구 |
| :--- | :--- | :--- |
| **작업 중에도 가까이** | **상태를 한눈에** | **자주 쓰는 기능을 한곳에** |
| 노치에 포인터를 올려 카드와 탭을 열고 홈 카드 표시와 탭 순서를 조정합니다. | 재생 정보와 Codex·Claude 활동을 확인합니다. | 날씨, 일정, 인터넷 속도 측정과 파일 보관함을 사용합니다. |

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
| macOS DMG | [Rium Notch 1.0.12 다운로드](https://github.com/contentriumkorea/rium-notch/releases/download/v1.0.12/Rium-Notch-v1.0.12-macOS-arm64.dmg) · Apple Silicon, macOS 14 이상 |
| 기존 사용자 | 기존 버전에서 자동 업데이트는 검증되지 않았으므로 DMG로 직접 설치합니다. 기존 설정과 계정 연결의 유지 여부는 확인이 필요합니다. |
| 소스 코드 | 현재 공개 저장소의 소스는 배포 앱의 최신 변경사항을 모두 포함하지 않습니다. |

## 이렇게 사용하세요

```text
노치에 포인터 올리기 → 원하는 탭 선택 → 설정에서 사용할 기능 조정
```

**작업** 탭에서는 뒤쪽 제목을 눌러 대화를 바꿀 수 있습니다. **Return 키**로 전송하고 **Shift + Return 키**로 줄을 바꿉니다. 닫은 작업은 해당 대화에 새 입력이나 활동이 생기면 다시 표시됩니다.

Codex Desktop을 연동한 경우 진행 중인 작업을 마친 뒤 ChatGPT를 완전히 종료하고 다시 실행해 주세요. ChatGPT의 비동기 질문을 노치에서 닫으려면 해당 대화가 열려 있어야 하며 리움노치에 손쉬운 사용 권한이 필요합니다. 닫기가 확인되지 않은 질문은 노치에 남습니다.

**일정과 할 일**에서 **Google 로그인**을 누르면 Google Calendar와 Google Tasks를 한 계정에 연결합니다. 처음 연결할 때는 Calendar API와 Tasks API를 활성화한 Google Cloud 프로젝트의 [데스크톱 앱 OAuth JSON](https://developers.google.com/identity/protocols/oauth2/native-app#creatingcred)을 선택합니다. 로그인과 권한 허용은 브라우저에서 한 번 진행합니다. 설정 파일과 로그인 정보는 이 Mac의 키체인에 보관합니다.

## 적용 범위와 제한

전체 기능·디자인, 다른 Mac에서의 설치, 기존 설정 유지와 자동 업데이트는 아직 검증 중입니다. 노치를 열 때 프레임이 떨어질 수 있고, Google·SKT 연결에 키체인 승인이 다시 필요할 수 있습니다. 음악 제어는 macOS 업데이트에 따라 동작이 달라질 수 있습니다. Codex·Claude 연동은 로컬 세션 정보를 읽습니다.

<details><summary><strong>English overview</strong></summary>

Rium Notch is a macOS notch utility for Apple silicon. The app is self-signed and not notarized by Apple. Compatibility with automatic updates from older versions has not been verified.

</details>

---
<p align="center"><strong>CONTENTRIUM</strong><br><a href="LICENSE">MIT License</a> · <a href="https://github.com/contentriumkorea/rium-notch/releases">Latest release</a></p>
<sub>타사 구성요소에는 별도 라이선스가 적용됩니다. 자세한 내용은 <a href="THIRD_PARTY_NOTICES.md">고지</a>를 참조하세요. Glance 및 다른 제품의 상표는 각 소유자에게 속합니다.</sub>
<p align="center"><a href="https://contentrium.com/"><img src="https://img.shields.io/badge/CONTENTRIUM-홈페이지%20바로가기-1677d2?style=for-the-badge" alt="Contentrium 홈페이지 바로가기"></a></p>
