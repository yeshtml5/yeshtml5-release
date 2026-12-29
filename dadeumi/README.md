<p align="center"><img src="assets/icon.png" width="128" alt="다듬이 아이콘"></p>

# 다듬이 (Dadeumi)

> 예전 이름은 EditSimple 입니다. 0.5.0 부터 다듬이(Dadeumi)로 바꿨습니다. 같은 앱이라 설정은 그대로 이어집니다.

글과 코드를 색으로 구분해 편집하는 macOS 텍스트 편집기입니다. 마크다운 미리보기와 Mermaid 그림, 코드 실행을 한 창에서 씁니다.

배포 파일만 둡니다. 소스 코드는 포함하지 않습니다. 다른 앱은 [저장소 첫 화면](../README.md)에 있습니다.

![다듬이 다크 분할 화면](assets/screenshot-dark.png)

## 다운로드

[다듬이 0.25.0 받기](https://github.com/yeshtml5/yeshtml5-release/releases/download/dadeumi-v0.25.0/Dadeumi-0.25.0-arm64.zip) · [릴리스 내용](https://github.com/yeshtml5/yeshtml5-release/releases/tag/dadeumi-v0.25.0)

- macOS 14 이상, Apple Silicon(arm64) 전용

0.23.0에서 만든 보드는 카드와 완료 표시를 유지합니다. 보드를 편집해 저장하면 예전 그룹 위치와 연결 정보가 빠집니다. 이 정보가 필요하면 편집 전에 원본을 복사해 두세요.

## 설치와 첫 실행

1. zip 을 풀어 `Dadeumi.app` 을 응용 프로그램 폴더로 옮깁니다.
2. 이 앱은 Apple 공증을 받지 않아 처음 열 때 macOS 가 막습니다.
   - macOS 14: 앱을 우클릭 ▸ 열기 ▸ 열기
   - macOS 15 이상: 한 번 열어 본 뒤 시스템 설정 ▸ 개인정보 보호 및 보안 ▸ 「그래도 열기」
   - 터미널: `xattr -dr com.apple.quarantine /Applications/Dadeumi.app`

## 주요 기능

- 칸반 보드(`⇧⌘N`) — 새 보드를 열면 그룹과 카드가 바로 보입니다. 카드를 끌어 옮기고 왼쪽 원을 눌러 완료합니다. **파일 ▸ 칸반 보드**에서 이름 변경, JSON 보기와 불러오기·내보내기를 할 수 있습니다.
- 즐겨찾기와 폴더 탭, 펼쳐 보는 폴더 트리, 파일 종류별 아이콘, 그림 파일 보기
- 끌어서 옮기기 — 폴더 창에서 파일이나 폴더를 끌어 폴더나 **위 폴더로** 단추에 놓으면 옮깁니다. 같은 이름이 있으면 옮기지 않습니다
- 폴더로 이동(⇧⌘G) 또는 우클릭 후 **경로로 이동…**. 전체 폴더 경로를 붙여넣으면 바로 이동합니다. 찾기 막대가 열려 있을 때는 ⇧⌘G로 이전 검색 결과를 찾습니다.
- 구문 색상, 줄 번호, 문서 탭, 들여쓰기 가이드와 탭·스페이스 표시(¶). 긴 줄은 화면 폭에서 접습니다
- 마크다운 · HTML 미리보기(⇧⌘P)와 Mermaid 그림, SVG 저장
- 코드 정리(⌃⌘B), 코드 실행(⌘R) — Python · JavaScript · 셸 · Swift · C · C++ · Go
- 터미널(⌃⌘T) — 문서 탭 옆에서 로그인 셸을 열고, 보고 있는 폴더에서 시작합니다
- 스포이드(⌃⌘C) — 화면 어디서든 색을 뽑아 HEX로 복사합니다
- 다크·라이트 테마 18종(테마 창에서 찾아 미리 보고 적용), 내 테마 JSON 주고받기, HTML·PDF 내보내기
- AI 맞춤법 검사 — 이 Mac 의 Apple Intelligence 로만 검사합니다(Apple Intelligence 를 지원하는 Mac, macOS 26 이상)
- 메뉴 막대 아이콘 — 다른 앱을 쓰다가 새 문서 · 클립보드 글 · 파일 · 즐겨찾기 폴더를 바로 엽니다
- 비밀글(비밀번호로 잠그기), 표 편집, 화면 나누기
- UTF-8 · UTF-16 · EUC-KR 읽기, 저장하지 않은 글 자동 복원

[화면과 사용 방법 보기](https://yeshtml5.com/projects/19) · 앱 안에서는 도움말 ▸ 다듬이 사용법(⌘?)

이 앱의 릴리스 태그는 `dadeumi-v<버전>` 입니다. 0.4.1 까지는 EditSimple 이라는 이름이었고 태그는 `editsimple-v<버전>` 입니다.

## 라이선스

다듬이는 MIT 라이선스입니다. 무료로 쓰고 고치고 나눠 줄 수 있습니다.

앱에 포함된 오픈소스: mermaid(MIT) · marked(MIT) · SwiftTerm(MIT) · Pretendard(OFL) · JetBrains Mono(OFL) · [Material Icon Theme](https://github.com/material-extensions/vscode-material-icon-theme)(MIT). 그림 색 팔레트 ColorBrewer · IBM Carbon(Apache 2.0). 전체 고지는 앱 안 `Contents/Resources` 의 `THIRD-PARTY-NOTICES.txt` 에 있습니다.
