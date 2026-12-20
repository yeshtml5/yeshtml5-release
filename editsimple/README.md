<p align="center"><img src="assets/icon.png" width="128" alt="EditSimple 아이콘"></p>

# EditSimple

글과 코드를 색으로 구분해 편집하는 macOS 텍스트 편집기입니다. 마크다운 미리보기와 Mermaid 그림, 코드 실행을 한 창에서 씁니다.

배포 파일만 둡니다. 소스 코드는 포함하지 않습니다. 다른 앱은 [저장소 첫 화면](../README.md)에 있습니다.

![EditSimple 다크 분할 화면](assets/screenshot-dark.png)

## 다운로드

[EditSimple 0.3.0 받기](https://github.com/yeshtml5/yeshtml5-release/releases/download/editsimple-v0.3.0/EditSimple-0.3.0-arm64.zip) · [릴리스 내용](https://github.com/yeshtml5/yeshtml5-release/releases/tag/editsimple-v0.3.0)

- macOS 14 이상, Apple Silicon(arm64) 전용

## 설치와 첫 실행

1. zip 을 풀어 `EditSimple.app` 을 응용 프로그램 폴더로 옮깁니다.
2. 이 앱은 Apple 공증을 받지 않아 처음 열 때 macOS 가 막습니다.
   - macOS 14: 앱을 우클릭 ▸ 열기 ▸ 열기
   - macOS 15 이상: 한 번 열어 본 뒤 시스템 설정 ▸ 개인정보 보호 및 보안 ▸ 「그래도 열기」
   - 터미널: `xattr -dr com.apple.quarantine /Applications/EditSimple.app`

## 주요 기능

- 구문 색상, 줄 번호, 들여쓰기 가이드, 문서 탭
- 폴더 창(즐겨찾기 · 트리 · 경로로 이동), 그림 파일 보기
- 마크다운 미리보기(⇧⌘P)와 Mermaid 그림, SVG 저장
- 코드 정리(⌃⌘B), 코드 실행(⌘R) — Python · JavaScript · 셸 · Swift · C · C++ · Go
- 다크·라이트 테마 13종, HTML·PDF 내보내기
- UTF-8 · UTF-16 · EUC-KR 읽기, 저장하지 않은 글 자동 복원

소개: https://yeshtml5.com/projects

이 앱의 릴리스 태그는 `editsimple-v<버전>` 입니다.

## 라이선스 고지

앱에 포함된 오픈소스: mermaid(MIT) · marked(MIT) · Pretendard(OFL) · JetBrains Mono(OFL) · Material Icon Theme(MIT)
