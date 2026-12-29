# torrentdia

Official TorrentDia app for Windows and Android.

Windows(포터블/설치형) + Android(APK) 앱입니다. 테마(기본 민트/계절/날씨/행복/지브리 25종/만화 원피스)와 하단 행진 애니메이션, VPN 오프/미드/온 연출을 갖춘 개인용 빌드입니다.

## 다운로드

GitHub [Releases](https://github.com/ldw0403-netizen/torrentdia-app/releases)에서 받으세요.

| 파일 | 설명 |
| --- | --- |
| `torrentdia-portable-vNNN.zip` | Windows 포터블 — 압축 풀고 `torrentdia.exe` 실행 |
| `torrentdia-setup-vNNN.exe` | Windows 설치형 (NSIS, 바탕화면/시작메뉴 바로가기 + 제거 포함) |
| `torrentdia-vNNN.apk` | Android 설치형 |
| `app.asar` | 단독 교체용 |
| `update.json` | 자동업데이트 메타데이터 |
| `SHA256SUMS.txt` | 체크섬 |

- Windows 알 수 없는 게시자 경고는 코드서명 인증서가 없어 표시됩니다. "추가 정보 → 실행"으로 진행하세요.
- 설정은 `torrentdia-config`에 저장되어 버전 폴더를 바꿔도 이어집니다.
- Android는 서명이 바뀐 빌드라 기존 앱을 지우고 재설치해야 할 수 있습니다.

## 자동업데이트

- 설정 최하단 제작자 박스의 "자동업데이트 확인" 버튼, 또는 실행 약 8초 뒤 자동 확인합니다.
- GitHub 릴리스의 `update.json`을 확인해 새 버전 zip을 다운로드하고, SHA-256 검증 후 옆 폴더에 풀어 새 버전을 실행합니다.
- Android는 릴리즈 페이지로 안내합니다.
- 저장소 변경: 실행 폴더나 설정 폴더에 `update-config.json` → `{"repo":"owner/name"}`
- 끄기: `{"enabled":false}`

## 릴리즈 이력

- [v616](docs/releases/v616.md) — APK 설치 수정(resources.arsc 무압축), Windows 설치형/포터블 + Android APK + app.asar

- [v614](docs/releases/v614.md) — 섹션 여백 통일, 써니호 전화면 배경, 그림자 침범 축소, Windows 설치형 + Android APK, 자동업데이트 설정 최하단
- [v486 (4.8.6)](docs/releases/v486.md) — 정식 기준 릴리즈 (Windows 포터블 / Android APK / macOS DMG)

## 제작

기쁜날의왈츠
