# UsageMeter for Windows

**한국어** · [English](README.en.md)

화면 **테두리에 색 띠**로 Claude · Gemini · Antigravity · Codex(ChatGPT 플랜) · Grok · Muse · Kimi의 남은 사용량을 보여 주는 Windows 트레이 위젯입니다.
사용량을 쓸수록 띠가 짧아져서, 창을 열지 않고도 곁눈질로 잔여량을 알 수 있습니다.

이 저장소는 **Microsoft Store에 올리는 Windows 버전**입니다. macOS 버전은 [usagemeter](https://github.com/WWhaleFe/usagemeter)에 있고, 두 버전은 같은 Rust 코드로 만듭니다.

> **3.0에서 크게 바뀌었습니다.** 화면 가장자리에서 솟는 상자와 새 설정 창·분석 창이 생겼습니다. 2.x에서 업데이트하면 설정·로그인·기록이 이어지고, 쓰던 테두리 선도 그대로 나옵니다.

## ⬇️ 설치

- **Microsoft Store**: [UsageMeter](https://apps.microsoft.com/detail/9P0K09D9VQNM)에서 설치하면 업데이트는 Store가 알아서 합니다.
- **시험판**: [Releases](https://github.com/WWhaleFe/usagemeter-windows/releases)에서 PC에 맞는 파일을 받습니다.
  - 대부분의 PC: `UsageMeter-<버전>-windows-x64-setup.exe`
  - Snapdragon 같은 ARM PC: `...-windows-arm64-setup.exe` (설정 → 시스템 → 정보 → "시스템 종류"에서 확인)
  - 설치 없이 쓰려면 `-portable.zip`을 풀어 `usagemeter.exe` 실행(Microsoft Edge WebView2 필요, Windows 11에는 기본 포함)
  - 처음 실행할 때 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**(시험판은 코드 서명 전입니다)
  - 시험판은 Store 앱과 같은 화면으로 빌드합니다(앱 안 업데이트 확인 없음). 새 시험판은 Releases에서 다시 받습니다.

Windows 10/11, x64·ARM64.

## ✨ 기능

- 화면 가장자리에 AI별 색 띠로 남은 사용량(또는 쓴 양) 표시, 세부 항목(5시간·주간·모델별) 겹쳐 보기
- AI마다 계정을 최대 5개까지 추가(예: 개인·회사 Claude), 계정별 로그인·선·색·이름
- 화면 가장자리에 마우스를 대거나 단축키를 누르면 솟는 상자(한눈에·간단히·자세히, 배치·모양·색 조절)
- 모니터가 여럿이면 실제 배치 그림에서 상자를 열 화면과 변·꼭짓점을 고르기(모니터끼리 이어진 곳에서는 열리지 않음)
- 상자 바탕색과 여는 버튼 색을 따로 고르고, 버튼과 상자가 나올 자리도 따로 정하기(설정을 바꾸면 바로 보임), 버튼 안에 화살표 넣기
- Windows 로그인 시 자동 실행, 설정의 **계정** 맨 위에서 켜기(v3.7.1)
- Muse 앱(muse.ai)의 주간 한도와 Kimi 글로벌판(kimi.ai)의 월간 한도 표시. Muse Code와 Kimi 중국판은 지원하지 않음(v3.7.0)
- 한도마다 5시간, 24시간, 주간처럼 실제 기간을 표시하고, Grok은 쓸 수 있는 모드와 Grok Build를 나눠 표시(v3.7.0)
- **세부 항목**에서 모델별 한도를 모두 볼지 빠듯한 것만 볼지 고르고, 이름이 바뀐 모델의 색과 기록을 이어 붙이기(v3.7.0)
- 간단히·자세히에서 AI의 차례를 바꾸거나 숨기고, 상자 설정을 이름 붙인 프리셋으로 저장(이름은 나중에 바꿀 수 있음)(v3.6.0)
- 상자 테마로 상자의 AI별 색과 자세히 보기 색을 한 번에 맞추기(v3.6.0)
- Antigravity CLI(agy)를 설치하고 로그인하면 Antigravity 사용량을 Gemini와 따로 표시, **AI와 계정**에서 언제든 연결 끊기(v3.6.0)
- 테두리 선에 마우스를 대면 정보 카드와 그 선 강조
- 트레이 아이콘: 클릭하면 정보 카드, 메뉴(클릭 방식은 설정에서 선택)
- 작업 표시줄을 두르는 선(작업 표시줄을 위·아래·왼쪽·오른쪽 어디로 옮겨도 따라감)
- 사용량 알림, 분석 창(사용 추이·요일×시간대 등)
- 한국어 · English · 日本語

## 🔒 개인정보

로그인 정보와 사용량은 이 PC 안에만 저장하고 개발자에게 보내지 않습니다. 자세한 내용은 [PRIVACY.md](PRIVACY.md).

## 🐞 문제 알리기

[Issues](https://github.com/WWhaleFe/usagemeter-windows/issues)에 남겨 주세요. `%APPDATA%\UsageMeter\usagemeter.log`를 붙이면 원인을 빨리 찾을 수 있습니다(쿠키·대화 내용은 기록하지 않습니다).

## 개발

코드는 `rust/`(Tauri 2 + Svelte)에 있고 macOS 버전과 같은 코드입니다. 빌드·패키지는 `.github/workflows/package-windows.yml`, 테스트는 `rust/tools/check.sh`.
