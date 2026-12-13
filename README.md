# APEX Formula

가상의 11개 팀과 22대의 차로 달리는 Windows용 포뮬러 레이싱 게임입니다. 이 저장소에는 테스트판과 런처를 배포합니다.

**[Windows 런처 받기](https://github.com/hrxlou/apex-releases/releases/latest/download/ApexLauncher.exe)**　·　[업데이트 내역](https://github.com/hrxlou/apex-releases/releases/latest)　·　[체크섬](https://github.com/hrxlou/apex-releases/releases/latest/download/SHA256SUMS.txt)

![APEX Formula 런처](Launcher.png)

## 처음 시작하기

1. Windows 10 또는 11의 64비트 PC에서 위 링크로 `ApexLauncher.exe` 하나만 받으세요. GitHub 계정은 필요 없습니다. 런처는 .NET Framework 4.7.2 이상을 사용합니다.
2. 런처에서 **게임 설치**를 누르세요. 설치 위치를 바꾸려면 우측 하단 톱니바퀴를 눌러 설정을 여세요. 기본 폴더는 `%LOCALAPPDATA%\APEX Formula\Library`입니다. 사진과 영상 외에 약 2GB의 여유 공간을 권장합니다.
3. 우측 하단 톱니바퀴에서 **바탕 화면 바로가기 만들기**를 누르면 로컬 앱 폴더에 런처를 복사하고 바탕 화면에 바로가기를 만듭니다. **게임 실행**으로 시작하세요.

배포 파일에는 Windows용 상용 코드 서명이 없어 첫 실행 시 SmartScreen 경고가 표시될 수 있습니다. 다운로드 주소와 SHA-256을 확인하세요. 확인되지 않은 파일은 실행하지 마세요. Windows 보안 기능을 끄거나 관리자 권한을 부여할 필요가 없습니다.

```powershell
Get-FileHash .\ApexLauncher.exe -Algorithm SHA256
```

## 업데이트와 복구

- 시작할 때와 런처를 열어 둔 동안 15분마다 배포를 확인합니다. 게임을 종료한 후 **업데이트**를 누르세요.
- **일시 정지** 후 **이어받기**를 누르세요. 연결이 끊기면 같은 버전의 다운로드를 다시 시작해 보세요.
- 설치에 문제가 있으면 설정의 **파일 검사 및 복구**로 손상된 묶음을 다시 받으세요. **이전 버전으로 전환**을 누르면 직전 설치본으로 전환합니다. 세이브 파일 자체는 되돌리지 않습니다.
- 게임 설정과 기록은 같은 Windows 사용자 프로필을 사용합니다. 사진은 촬영한 버전의 Game\Photos에 남습니다. 설치 위치를 바꾸면 새 라이브러리를 선택하며 기존 파일은 이동하지 않습니다.
- 패키지 목록에는 별도 RSA 서명이 있습니다. 런처가 이를 확인하고 각 묶음 및 파일의 SHA-256을 검사합니다. 런처 자체에 새 버전이 생기면 이 페이지에서 다시 받아 주세요.
- Releases 아래의 ZIP들은 런처 전용입니다. GitHub가 자동으로 만드는 Source code에는 게임이 없습니다.

## 제작 및 라이선스

런처에는 [Pretendard](Pretendard-OFL.txt)와 [Chakra Petch](chakrapetch-OFL.txt) 글꼴을 사용합니다. [제작 정보](Credits.txt)와 [외부 구성 요소 고지](Notices/NOTICE.txt)를 확인하세요. 원본 게임과 런처 코드는 비공개입니다. 이 프로젝트는 Formula 1, FIA 및 실제 팀과 제휴 관계가 없습니다.
