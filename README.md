# 제빠르 (Jeppareu)

빠르고 가벼운 macOS 네이티브 키보드 검색·실행 런처.

🌐 소개 페이지: [sjstudio.app/jeppareu](https://sjstudio.app/jeppareu)

Jeppareu(제빠르)는 반응성이 중요한 핵심 작업 흐름을 네이티브 macOS 환경에서 지연 없이 수행할 수 있도록 설계된 생산성 도구입니다.
상주 백그라운드 프로세스로 동작하여, 전역 단축키를 눌렀을 때 즉각적으로 호출되고 첫 번째 키 입력부터 부드럽게 반응합니다.

---

## 📌 저장소 안내 (Repository Notice)

본 저장소(`sjstudio-app/jeppareu`)는 제빠르(Jeppareu)의 **공식 공개 배포(Releases) 및 사용자 기술 지원(Issues)**을 위한 창구입니다.

- **소프트웨어 라이선스 정책**: 제빠르는 SJ Studio가 개발한 **무료 독점 소프트웨어(Free Proprietary Software)**입니다. 오픈소스 라이선스(MIT, Apache, GPL 등)로 배포되지 않으며, **소스 코드는 비공개(Private)로 안전하게 관리**됩니다.
- **배포 창구**: 공식 빌드 패키지(`.zip`) 및 체크섬은 [GitHub Releases](https://github.com/sjstudio-app/jeppareu/releases)를 통해서만 공개 배포됩니다.
- **지원 및 피드백**: 버그 제보, 사용 문의, 기능 제안은 [GitHub Issues](https://github.com/sjstudio-app/jeppareu/issues)를 이용해 주시기 바랍니다.

---

## 🚀 주요 기능 (Core Features)

- **전역 단축키 즉시 호출**
  - <kbd>⌥</kbd> <kbd>Space</kbd>: 런처 열기 / 닫기
  - <kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>P</kbd>: 프로젝트 선택기 (VS Code로 프로젝트 즉시 열기)
  - <kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>T</kbd>: 선택 영역 번역 (어느 앱에서든 선택한 텍스트를 독립 번역 패널에서 즉시 번역)
  - 세 전역 단축키는 상호 독립적이며, 별도 선행 단계 없이 즉시 전환됩니다.
- **한국어와 영어 화면**
  - 앱 안에 언어 설정은 없고 macOS가 정합니다. 시스템 설정 > 일반 > 언어 및 지역의 선호하는 언어 목록에서 한국어와 영어 중 먼저 나오는 쪽으로 실행되며, 응용 프로그램 목록에 `Jeppareu`를 추가하면 이 앱만 따로 정할 수 있습니다. 앱 이름은 두 언어 모두 `Jeppareu`입니다.
  - 검색 접두어는 어느 언어에서나 두 꼴을 모두 받습니다(`앱:`과 `app:`, `경로:`와 `path:` 등).
- **네 가지 검색 모드 순환 (<kbd>⌘</kbd> <kbd>[</kbd>, <kbd>⌘</kbd> <kbd>]</kbd>)**
  - **전체 (All)** ⇄ **클립보드 (Clipboard)** ⇄ **파일 (Files)** ⇄ **번역 (Translations)**
- **오프라인 인라인 계산기 및 단위 변환 (Calculator & Unit Conversion)**
  - 타이핑 중 네트워크 및 디스크 I/O 0건의 100% 완전 오프라인 수식 평가 및 단위 변환 (`CALC` 칩 뱃지)
  - 사칙연산(`+`, `-`, `*`, `/`), 거듭제곱(`^`), 부호 반전, 과학적 표기법, 연산자 우선순위 괄호 지원
  - 단위 변환 지원: 길이/거리, 무게/질량, 온도, 데이터 바이트 용량, 시간 등
  - 접두어 `=`를 통한 명시적 연산(모든 모드) 및 자연스러운 암시적 수식/변환 자동 인식(전체 모드에서만, 계산 결과가 맨 위에 추가되고 일반 결과가 그 아래에 이어짐)
  - 계산 결과 복사 및 런처 닫기(<kbd>Return</kbd>), 결과 복사(<kbd>⌘</kbd> <kbd>C</kbd>)
- **클립보드 기록 (Clipboard History)**
  - 텍스트, 이미지, 파일 복사 이력을 로컬 SQLite에 영구 보관하고 상주 메모리 기반으로 즉시 검색
  - 한글 초성 검색(Choseong Search) 완벽 지원
  - 복사 출처 애플리케이션 표시(종류 아이콘에 겹친 16×16 앱 배지, 포인터를 올리면 macOS 선호 언어의 이름) 및 출처 앱 검색 접두어(`app:`, `앱:`) 필터링 — 여러 단어 앱 이름(`앱:텍스트 편집기 보고서`)과 따옴표(`앱:"텍스트 편집기"`) 지원
  - 모아 붙이기: <kbd>⌃</kbd> <kbd>↵</kbd>로 항목을 고른 순서대로 모으고, <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>↵</kbd>로 줄바꿈으로 이어 한 번에 붙여넣기
  - 자주 쓰는 항목 고정(<kbd>⌘</kbd> <kbd>P</kbd>) 및 섹션 이동(<kbd>⌥</kbd> <kbd>↑</kbd> 또는 <kbd>⌥</kbd> <kbd>↓</kbd>) (고정된 항목 / 클립보드 기록 섹션)
  - 서식 없이 붙여넣기(<kbd>⇧</kbd> <kbd>↵</kbd>), 항목 삭제(<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>⌫</kbd>), 종류 필터(`text:`/`img:`/`file:`), 기간별 기록 삭제(15분/1시간/오늘)
  - 텍스트 변환 동작(<kbd>⌘</kbd> <kbd>K</kbd> → `텍스트 변환…`): 대소문자(`대문자로 만들기`, `소문자로 만들기`), 표기법(`카멜 표기법`, `스네이크 표기법`, `케밥 표기법`), URL/Base64 인코딩·디코딩, 공백 정리 등 11종 순수 변환
  - 텍스트 미리보기 내 인라인 편집(<kbd>⌘</kbd> <kbd>E</kbd>) 및 검색(<kbd>⌘</kbd> <kbd>F</kbd>)
  - 여러 파일 복사 시 개별 파일명 단위 검색 매칭 및 미리보기 파일 넘기기(<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>[</kbd> 또는 <kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>]</kbd>)
  - 연속 동일 복사 중복 방지, 민감 항목 메모리 보류(`민감한 내용`), 특정 앱 기록 제외(`기록하지 않을 앱`)
- **이미지 미리보기 (Image Preview, <kbd>⌘</kbd> <kbd>Y</kbd>)**
  - 클립보드 이미지 및 복사된 이미지 파일을 전용 검사 창에서 확인
  - 확대·축소(<kbd>⌘</kbd> <kbd>+</kbd> 또는 <kbd>⌘</kbd> <kbd>-</kbd>), 실제 크기(<kbd>⌘</kbd> <kbd>0</kbd>), 창 맞춤(<kbd>⌘</kbd> <kbd>9</kbd>), 패닝 및 다중 이미지 탐색(<kbd>←</kbd> 또는 <kbd>→</kbd>)
  - 미리보기 창에서 외부 앱으로 드래그 앤 드롭 지원
- **독립 번역 패널 및 번역 기록 (Translation)**
  - 전역 단축키(<kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>T</kbd>)로 호출되는 가볍고 독립적인 번역 패널
  - 클립보드 항목 번역(<kbd>⌘</kbd> <kbd>K</kbd> → `이 항목 번역`)
  - 번역 기록(번역 모드) 보관, 원문/번역문 언어 방향 전환(<kbd>⌘</kbd> <kbd>S</kbd>), 재번역(<kbd>⌘</kbd> <kbd>O</kbd>), 고정(<kbd>⌘</kbd> <kbd>P</kbd>), 삭제(<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>⌫</kbd>), 원문 복사(<kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>C</kbd>)
- **국어·영한/한영 사전 및 백과사전 (<kbd>?</kbd>)**
  - <kbd>?</kbd> 접두어 입력 시 모드 전환 없이 즉시 인라인 사전 검색 환경으로 진입 (`Dictionary` 칩 뱃지)
  - <kbd>?</kbd> 단독 입력 시 최근 조회한 사전 단어 기록 최신순 탐색 (<kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>⌫</kbd>로 삭제)
  - <kbd>?</kbd> 뒤 단어 입력 시 macOS 로컬 시스템 사전(국어/영한/한영) 저지연 실시간 검색 및 뜻풀이 즉시 확인
  - `표제어: 짧은 뜻` 붙여넣기(<kbd>Return</kbd>, 예: `사과: an apple`), 전체 뜻풀이 복사(<kbd>⌘</kbd> <kbd>C</kbd>), macOS 사전 앱에서 열기(<kbd>⌥</kbd> <kbd>Return</kbd> 또는 <kbd>⌘</kbd> <kbd>O</kbd>)
  - 목록 맨 아래 위키백과 행은 브라우저에서 위키백과 문서를 엽니다. 사전 기능은 네트워크에 접속하지 않습니다.
- **프로젝트 빠른 열기 (Project Open)**
  - 전용 전역 단축키(<kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>P</kbd>)로 프로젝트 선택기를 호출하여 로컬 개발 프로젝트를 VS Code에서 즉시 오픈
- **파일 검색, 경로 기록 및 자동완성 (Files, Path History & Completion)**
  - 홈 폴더 파일 이름을 앱이 메모리에 들고 찾는 파일 검색: 이름 중간의 한글(`도면` → `설계도면.png`), 초성(`ㄷㅁ`), 글자를 건너뛴 영문(`flrpln` → `floorplan`), 폴더와 파일 이름을 섞은 여러 단어(`인테리어 도면`)로도 찾기. 홈 폴더 밖은 Spotlight로 찾기
  - 경로 기록: 런처에서 연 파일·폴더·앱을 최근 200개까지 기억. 파일 모드에서 검색어를 비우거나 `경로:` / `path:`를 입력해 다시 열고, 일반 검색에서도 최근에 연 경로가 위에 나옴. <kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>⌫</kbd> 또는 <kbd>⌘</kbd> <kbd>K</kbd> → `경로 기록 모두 지우기…`로 삭제
  - `/` 또는 `~/` 경로 입력 시 <kbd>Tab</kbd> 키로 경로 자동완성 및 하위 파일/폴더 브라우징
  - 폴더 → Finder에서 열기, 파일 → 기본 앱 실행, 애플리케이션 → 즉시 실행
  - 폴더 또는 파일 위치를 선호하는 터미널에서 즉시 열기(<kbd>⌥</kbd> <kbd>↵</kbd>) (터미널, iTerm2, Ghostty, Warp, Alacritty)
- **웹 세션 및 외부 검색 (External Actions)**
  - 검색어 입력 후 <kbd>Tab</kbd> 키로 웹 세션 진입 (맨 앞 키워드, 예: `g 검색어` → <kbd>Tab</kbd> 으로 제공자 지정)
  - 기본 10종 검색 제공자 지원 (Google, Naver, Google Maps, Daum, X, Naver Map, Kakao Map, Naver Shopping, Danawa, Naver Dictionary)
  - 이번 한 번만 열 브라우저 선택(웹 세션에서 <kbd>⌘</kbd> <kbd>K</kbd>) 및 사용자 맞춤 검색 제공자 추가/관리
- **단축키 안내 체계 (Keyboard Discoverability)**
  - 어느 화면에서든 <kbd>⌘</kbd> <kbd>/</kbd>를 눌러 현재 화면의 단축키 치트시트 팝오버 확인 (실시간 검색 및 자동 포커스 지원, 3D 키캡 UI)
  - 런처 하단 28pt 푸터(Footer)에서 현재 상황에 맞는 핵심 단축키 실시간 안내
- **환경설정 (<kbd>⌘</kbd> <kbd>,</kbd>)**
  - 왼쪽 섹션 사이드바와 오른쪽 설정 목록 구조, 탭은 일반, 클립보드, 프로젝트, 검색, 정보
  - 키보드만으로 탐색: <kbd>↑</kbd> <kbd>↓</kbd> 이동, <kbd>←</kbd> <kbd>→</kbd>·<kbd>⌘</kbd> <kbd>1–5</kbd>·<kbd>⌃</kbd> <kbd>Tab</kbd> 탭 전환, <kbd>Esc</kbd> 한 단계 뒤로
- **버전 확인**
  - 메뉴 막대 메뉴의 `Jeppareu에 관하여`와 버전 표시(<kbd>⌥</kbd>를 누르고 있으면 버전 복사), 설정 정보 탭(<kbd>⌘</kbd> <kbd>5</kbd>)의 `버전 정보 복사`, `릴리스 노트`, `업데이트 확인`
  - 런처 전체 모드에서 `version`, `about`, `버전`을 입력하면 버전 행 표시 (<kbd>Return</kbd>: 복사 후 닫기, <kbd>⌘</kbd> <kbd>C</kbd>: 복사)
- **Local-First & 프라이버시 보호**
  - 모든 클립보드 이력과 사전·번역·경로 기록은 사용자 Mac 내 로컬에만 안전하게 저장됩니다. 파일 검색용 홈 폴더 파일명 목록은 메모리에만 있고 디스크에 쓰지 않습니다.
  - 인라인 계산기, 사전, 클립보드, 파일 검색 등 모든 기능은 외부 통신, 클라우드 동기화, 사용자 분석 텔레메트리 SDK를 일체 포함하지 않습니다. 앱은 어떤 서버로도 요청을 보내지 않으며(업데이트도 스스로 확인하지 않습니다), 위키백과, 외부 검색, `업데이트 확인`은 기본 웹 브라우저가 열어 처리합니다.

---

## ⌨️ 주요 단축키 (Keyboard Shortcuts)

> 💡 앱 내 어느 화면에서든 <kbd>⌘</kbd> <kbd>/</kbd>를 누르면 현재 화면에서 사용할 수 있는 단축키 치트시트가 표시됩니다.

### 전역 단축키

| 키 | 동작 |
|---|---|
| <kbd>⌥</kbd> <kbd>Space</kbd> | 런처 열기 / 닫기 (설정 → 일반에서 변경) |
| <kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>P</kbd> | 프로젝트 선택기 열기 (설정 → 프로젝트에서 변경, 해제) |
| <kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>T</kbd> | 선택 영역 번역 패널 열기 (설정 → 일반에서 변경, 해제) |
| <kbd>⌘</kbd> <kbd>,</kbd> | 설정 창 열기 |
| <kbd>⌘</kbd> <kbd>/</kbd> | 현재 화면 단축키 도움말 |

### 런처 (<kbd>⌥</kbd> <kbd>Space</kbd>)

| 키 | 동작 |
|---|---|
| <kbd>↑</kbd> / <kbd>↓</kbd> | 결과 선택 이동 |
| <kbd>?</kbd> | 사전 접두어 (단독 입력 시 최근 사전 기록 표시, ?단어 로 검색) |
| `경로:` 또는 `path:` | 경로 기록 (단독 입력 시 연 경로 목록, 뒤에 글자를 이어 치면 경로 기록 안에서 검색; 파일 모드 빈 검색어도 같은 목록) |
| <kbd>Return</kbd> | 선택한 결과 실행 (기본 동작: 앱 실행 / 파일 열기 / 클립보드·사전 뜻풀이 붙여넣기) |
| <kbd>⌘</kbd> <kbd>1–9</kbd> | 상위 1~9번째 결과 즉시 실행 |
| <kbd>⌘</kbd> <kbd>[</kbd> 또는 <kbd>⌘</kbd> <kbd>]</kbd> | 검색 모드 순환 (전체 ⇄ 클립보드 ⇄ 파일 ⇄ 번역) |
| <kbd>⌘</kbd> <kbd>P</kbd> | 클립보드 / 번역 항목 고정(Pin) 전환 |
| <kbd>⌥</kbd> <kbd>↑</kbd> 또는 <kbd>⌥</kbd> <kbd>↓</kbd> | 섹션 이동 (고정된 항목 ⇄ 클립보드 기록, 검색어가 비어 있을 때) |
| <kbd>⌘</kbd> <kbd>Y</kbd> | 이미지 미리보기 창 열기 |
| <kbd>⌘</kbd> <kbd>K</kbd> | 선택 항목 추가 액션 메뉴 |
| <kbd>⌘</kbd> <kbd>R</kbd> | Finder에서 보기 (Reveal in Finder) |
| <kbd>⌥</kbd> <kbd>↵</kbd> | 터미널에서 열기 (선택한 파일/폴더 위치를 터미널에서 열기; 클립보드 행에서는 동작 없음) |
| <kbd>⌃</kbd> <kbd>↵</kbd> | 클립보드 항목 모으기 / 빼기 (모아 붙이기) |
| <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>↵</kbd> | 모은 항목을 고른 순서대로 한 번에 붙여넣기 |
| <kbd>⌘</kbd> <kbd>C</kbd> | 텍스트 복사 / 경로 복사 / 사전 뜻풀이 복사 / 계산 결과 복사 |
| <kbd>⌥</kbd> <kbd>Return</kbd> 또는 <kbd>⌘</kbd> <kbd>O</kbd> | 사전 결과 항목을 macOS Dictionary.app에서 열기 |
| <kbd>⇧</kbd> <kbd>↵</kbd> | 텍스트 클립보드 항목을 서식 없이 붙여넣기 |
| <kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>⌫</kbd> | 선택한 클립보드 / 번역 / 사전 기록 / 경로 기록 항목 삭제 |
| <kbd>Tab</kbd> | 경로 자동완성 (경로 입력 시) / 웹 세션 진입 (일반 검색어 입력 시) |
| <kbd>Esc</kbd> | 한 단계 뒤로 / 액션 메뉴 닫기 / 런처 닫기 |
| <kbd>⌘</kbd> <kbd>Q</kbd> | Jeppareu 종료 |

### 클립보드 미리보기 편집 및 검색 (미리보기 포커스 시)

| 키 | 동작 |
|---|---|
| <kbd>⌘</kbd> <kbd>F</kbd> | 미리보기 텍스트 안에서 찾기 |
| <kbd>⌘</kbd> <kbd>E</kbd> | 미리보기 텍스트 인라인 편집 |
| <kbd>⌘</kbd> <kbd>Enter</kbd> | 편집한 텍스트를 새 클립보드 값으로 확정 복사 |
| <kbd>Esc</kbd> | 찾기 닫기 / 편집 취소 / 검색창으로 포커스 복귀 |

### 이미지 미리보기 (<kbd>⌘</kbd> <kbd>Y</kbd>)

| 키 | 동작 |
|---|---|
| <kbd>⌘</kbd> <kbd>+</kbd> 또는 <kbd>⌘</kbd> <kbd>-</kbd> | 확대 / 축소 |
| <kbd>⌘</kbd> <kbd>0</kbd> 또는 <kbd>⌘</kbd> <kbd>9</kbd> | 실제 크기 (100%) / 창 크기에 맞춤 |
| <kbd>←</kbd> 또는 <kbd>→</kbd> | 이전 / 다음 이미지 (여러 장 복사 시) |
| `드래그` | 외부 앱으로 이미지 파일 드래그 앤 드롭 |
| <kbd>Space</kbd> 또는 <kbd>Esc</kbd> | 미리보기 창 닫기 |

### 번역 패널 (<kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>T</kbd>)

| 키 | 동작 |
|---|---|
| <kbd>⌘</kbd> <kbd>S</kbd> | 원문 언어와 번역 언어 방향 바꾸고 다시 번역 |
| <kbd>⌘</kbd> <kbd>C</kbd> | 번역된 텍스트를 클립보드에 복사 |
| <kbd>Esc</kbd> 또는 <kbd>⌘</kbd> <kbd>W</kbd> | 번역 패널 닫고 이전 작업 앱으로 복귀 |

---

## 📥 다운로드 및 설치 (Download & Installation)

1. [GitHub Releases](https://github.com/sjstudio-app/jeppareu/releases)에서 최신 버전의 `Jeppareu-<VERSION>.zip`을 다운로드합니다.
2. 압축을 풀고 `Jeppareu.app`을 `/Applications` (응용 프로그램) 폴더로 이동합니다.
3. 앱을 실행하고 화면의 안내에 따라 **시스템 설정 > 개인정보 보호 및 보안 > 기기 제어 및 데이터 접근** (Device Control and Data Access) 권한을 허용합니다. macOS 15–26에서는 이 항목의 이름이 **손쉬운 사용** (Accessibility)입니다. (런처 항목 선택 시 직전 작업 앱으로 자동 붙여넣기를 실행하는 데 필요합니다.)
4. <kbd>⌥</kbd> <kbd>Space</kbd>를 눌러 런처를 실행합니다.
5. 처음 실행할 때(또는 업데이트 후 처음 실행할 때) macOS가 데스크탑, 문서, 다운로드 폴더나 클라우드 저장소 접근을 물을 수 있습니다. 창에는 "파일 검색을 위해 이 폴더에 있는 파일과 폴더의 이름을 읽습니다. 미리보기는 선택한 파일을 읽습니다."라는 이유가 나옵니다. 허용하면 그 폴더의 파일도 이름으로 검색됩니다. 파일 내용은 색인하지 않습니다.

새 버전은 앱이 스스로 확인하지 않습니다. 설정 정보 탭의 `업데이트 확인`으로 최신 릴리스 페이지를 열어 확인합니다. 업데이트는 새 zip의 `Jeppareu.app`으로 기존 앱을 바꾸면 되며, 클립보드 기록과 설정은 그대로 이어집니다.

> **시스템 요구사항**:
> - Apple Silicon Mac (M1 / M2 / M3 / M4)
> - macOS 15.0 (Sequoia) 이상
> - Apple Developer ID 정식 코드 서명 및 Apple Notarization(공증) 완료

---

## 📖 문서 및 정책 (Documentation & Policies)

- [사용자 가이드 및 지원 안내 (SUPPORT.md)](SUPPORT.md)
- [개인정보 처리방침 (PRIVACY.md)](PRIVACY.md)
- [최종 사용자 사용권 계약 (EULA.md)](EULA.md)
