<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <strong>한국어</strong><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# AutoPowerMode

현재 버전: v1.3.3

AutoPowerMode는 Windows 전용 시스템 트레이 애플리케이션으로, 현재 사용자가 컴퓨터를 활발히 사용하고 있는지에 따라 Windows 전원 플랜을 자동으로 전환합니다.

GitHub Releases는 Windows x64 프레임워크에 종속된 소규모 패키지를 제공합니다. Windows에는 .NET 8 Desktop Runtime이 설치되어 있어야 합니다. 애플리케이션이 코드 서명되지 않으므로 Windows에서는 "Unknown publisher" 경고가 표시될 수 있습니다. 이 리포지토리에서 패키지를 다운로드한 경우에만 계속 진행하십시오.

애플리케이션은 시스템 트레이에서 바로 시작됩니다. 구성된 대기 시간 임계값 이후에는 대기 전력 플랜으로 전환되며, 키보드 또는 마우스 입력이 재개되면 다시 활성 전력 플랜으로 돌아갑니다.

## 언어

- 처음 실행 시 모든 중국어 Windows 언어 설정(`zh-*`)은 간체 중국어를 사용합니다.
- 모든 비중국어 Windows 언어 설정는 영어를 사용합니다.
- 언제든지 **설정 → 언어**를 열어 **시스템 언어 따라하기**, **영어**, 또는 **간체 중국어** 중 하나를 선택할 수 있습니다.
- 선택된 설정은 현재 사용자의 구성 파일에 로컬로 저장됩니다.

## 특징

- 시작 시 주 창을 열지 않고 시스템 트레이에서 실행됩니다.
- 키보드와 마우스의 대기 시간을 감지하기 위해 Windows의 `GetLastInputInfo`를 사용합니다.
- 기본적으로 1,200초 대기 임계값을 사용합니다. 활성 및 대기 계획 확인은 1~60초로 독립적으로 구성할 수 있으며, 활성 상태일 때는 30초로, 아직 분류되지 않았을 때는 1초로, 대기 계획에 진입한 후 1초로 설정되어 있어 다시 입력을 받으면 활성 계획을 빠르게 복원할 수 있습니다.
- 두 가지 독립적이고 선택 가능한 대기 보호 기능을 제공하며, 둘 다 기본적으로 비활성화되어 있습니다: 다른 프로그램이 `ES_SYSTEM_REQUIRED`, `ES_DISPLAY_REQUIRED`, 또는 `ES_AWAYMODE_REQUIRED`를 선언할 때 대기 규칙을 건너뛰고, 전경 창이 전체 화면일 때도 건너뛰습니다.
- 대상 상태가 변경될 때만 `powercfg /setactive`를 호출하고, 성공을 보고하기 전에 활성 계획 GUID를 확인합니다.
- 시작 시 동기화, 성공적인 전환, 실패한 전환, 외부 전원 계획 변경에 대한 간결한 알림을 제공합니다.
- 유휴 계획으로 전환하기 전에 연속된 두 번의 유휴 체크가 필요하며, 사용자의 활동은 즉시 활성 계획을 재개합니다.
- 일시 중지/재개, 수동 계획 전환, 외부 우회 보호, 진단, 시작 등록, 단일 인스턴스 활성화를 지원합니다.
- 디스플레이 간 동적 재배치, 콘텐츠 인식 기반 초기 크기 설정, 수직 스크롤만 지원되는 쌓인 좁은 창 레이아웃, 항상 표시되는 하단 액션 바를 포함하여, 모니터당 V2 DPI 레이아웃을 100%에서 250%까지 사용합니다.
- 구성 및 로그를 현재 사용자의 AppData 디렉터리 내에서 로컬에 저장합니다.

## 개인정보 보호

AutoPowerMode에는 텔레메트리, 분석, 광고 SDK, 원격 API 클라이언트, 업데이트 비콘 또는 백그라운드 업로드 코드가 포함되어 있지 않습니다. 이는 구성 정보, 전력 계획 세부 정보, 진단 정보, 로그, 사용자 이름, 파일 경로 또는 장치 정보를 이 프로젝트나 제3자에게 전송하지 않습니다.

모든 일반적인 처리는 로컬에서 이루어집니다: Windows의 대기 상태 감지, 시스템 실행 상태 읽기, 전경 창 및 모니터에 종속된 비교, `powercfg`, 현재 사용자의 시작 등록, 구성, 진단 및 로그. 네트워크 대상을 열 수 있는 유일한 기능은 사용자가 시작하는 **GitHub 프로젝트 페이지** 버튼이며, 이는 Windows에 기본 브라우저에서 이 공개 저장소를 열도록 요청합니다. 진단 복사는 또한 사용자가 시작하며, 로컬 클립보드에만 기록됩니다.

로그는 회전에 의해 제한되며 AppData 애플리케이션 경로와 실행 파일 디렉터리를 정화합니다. 릴리스 빌드는 디버그 심볼을 비활성화하며, GitHub Actions 빌드는 로컬 빌드 아티팩트 없이 소스에서 릴리스 아카이브를 생성합니다.

## 프로젝트 구조

```text
AutoPowerMode.sln               Visual Studio / dotnet solution
src/AutoPowerMode/              Application source
  Configuration/               Configuration model and persistence
  Localization/                System-language detection and UI strings
  Models/                       State and data models
  Policies/                     Switching and notification policies
  Services/                     Windows and local-system services
  UI/                           Tray, settings, and diagnostics UI
tests/AutoPowerMode.Tests/      Logic tests
tests/AutoPowerMode.WindowsUi.Tests/ Windows-only Settings UI smoke test
docs/reviews/                   Historical release reviews
archive/                        Git-ignored local build history
```

## 빌드 및 테스트

```bash
dotnet build AutoPowerMode.sln --configuration Release
dotnet run --project tests/AutoPowerMode.Tests/AutoPowerMode.Tests.csproj
# Windows only:
dotnet run --project tests/AutoPowerMode.WindowsUi.Tests/AutoPowerMode.WindowsUi.Tests.csproj
```

논리 테스트는 구성 마이그레이션, 독립적으로 구성 가능한 이중 속도 모니터링, 대기 상태 보호, 언어 선택 및 지속성, 전원 계획 파싱, 스위치 정책, 알림, DPI 레이아웃, 로그 회전 및 경로 소독, 시작 등록, 외부 우회 보호를 다룹니다. Windows 전용 스모크 테스트는 지역화된 설정 양식을 열고 광범위한 레이아웃과 콤팩트 레이아웃 모두를 테스트합니다.

## 라이선스 및 기여

AutoPowerMode는 [MIT 라이선스](LICENSE) 하에 배포된 오픈 소스 소프트웨어입니다.
기여, 버그 보고, 집중된 pull request는 환영합니다. 개발 및 검증 워크플로우는
[CONTRIBUTING.md](CONTRIBUTING.md)를 참조하십시오.
보안 취약점의 경우, 공개 이슈를 열기보다는
[SECURITY.md](SECURITY.md)를 따르십시오.
