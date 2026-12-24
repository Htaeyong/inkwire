# InkWire

Android 태블릿을 Windows PC의 펜 화면으로 쓰게 하는 프로그램입니다. Windows 쪽은 압축을 풀어
실행하는 포터블 프로그램이고, 태블릿 쪽은 Android 앱입니다.

소개와 실행 순서: **https://dev.chilgong88.com/inkwire**

## 이 저장소에 대해

**이 저장소는 배포 전용입니다.** 설치 파일을 내려받는 곳이며, **소스 코드는 공개하지 않습니다.**

## 받는 법

[Releases](../../releases) 에서 `InkWire-<버전>-win-x64-portable.zip` 을 받아 쓰기 가능한 폴더에
압축을 풀고 `inkwire-pc.exe` 를 실행하세요. 설치 과정은 없습니다. 태블릿 앱은 Google Play 에서
받게 되며, 공개되면 위 소개 페이지에 연결됩니다.

- **FFmpeg 는 들어 있지 않습니다.** `ffmpeg.exe` 를 같은 폴더에 두거나 PATH 에서 실행되게
  설치하세요. 기본 설정이 libx264 인코더를 쓰므로 **libx264 가 포함된 빌드**가 필요합니다.
- Windows 10 버전 1809 이상(64비트), Android 10 이상 태블릿.
- Wi-Fi 는 같은 로컬 네트워크에서만 됩니다. USB 는 Windows 가 태블릿에 **WinUSB 드라이버를 쓰도록
  준비된 기기에서만** 됩니다.

각 릴리스에 파일의 SHA-256 을 적어 둡니다. 받은 파일이 맞는지 비교해 보세요.

## 알아 두실 점

- 코드 서명이 아직 없어 SmartScreen 이나 백신이 막거나 검사할 수 있습니다. 화면을 캡처하고 펜
  입력을 PC에 넣는 프로그램이라 백신이 오탐하는 경우가 있습니다.
- 개인정보처리방침: https://dev.chilgong88.com/inkwire/privacy
- 문의: capian577@gmail.com

---

InkWire turns an Android tablet into a pen screen for a Windows PC. This repository only hosts the
downloads; the source code is not published. FFmpeg (with libx264) has to be installed separately.
Details: https://dev.chilgong88.com/en/inkwire · Privacy: https://dev.chilgong88.com/en/inkwire/privacy
