# LectureTranslate Releases

LectureTranslate는 Udemy 강의 영상의 자막을 DeepL·OpenAI 호환 API·Google Gemini로 번역해
영상 위에 보여주고, 번역 기록을 브라우저에 쌓아 두는 Chrome 확장 프로그램입니다.
Google Drive를 연결하면 번역 기록을 자동으로 백업하고 다른 PC에서 불러옵니다.

![번역 자막이 표시된 강의 화면](docs/lecture-overlay.png)

![LectureTranslate 팝업](docs/popup.png)

> 이 저장소에는 설치용 빌드만 있습니다. 소스 코드는 비공개 저장소에서 관리합니다.  
> Udemy, DeepL과 제휴하거나 공식 승인을 받은 프로젝트가 아닙니다.

## 설치

**[최신 버전 ZIP 내려받기](https://github.com/lakP44/lingodock_releases/releases/latest/download/lingodock-extension.zip)**

1. ZIP을 내려받아 원하는 폴더에 풉니다. (예: `문서\LectureTranslate\extension`)
2. Chrome 주소창에 `chrome://extensions`를 입력하고 오른쪽 위 **개발자 모드**를 켭니다.
3. **압축 해제된 확장 프로그램을 로드**를 눌러 방금 푼 폴더를 선택합니다.
4. 툴바의 LectureTranslate 아이콘을 열어 DeepL API 키를 입력하고 **저장**을 누릅니다.
   키를 여러 개 쓰려면 **TXT 불러오기**로 한 줄에 키 하나씩 적은 `.txt`/`.ini`
   파일을 불러오거나 입력칸에 여러 줄을 붙여넣습니다. 한 키가 한도에 도달하면 다음
   키로 자동으로 넘어갑니다.
5. Udemy 강의에서 **CC(자막)를 켜고 재생**합니다.

Chrome/Chromium 111 이상에서 동작하도록 만들었습니다. 한국어 Windows 기준 안내입니다.

## 업데이트

1. 새 ZIP을 내려받습니다.
2. 처음 설치 때 사용한 **같은 폴더**에 덮어씁니다.
3. `chrome://extensions`의 LectureTranslate 카드에서 **새로고침(↻)**을 누릅니다.
4. 열려 있던 Udemy 강의 탭을 새로고침합니다.

같은 폴더를 유지해야 저장된 번역과 설정이 남습니다. 이 방법은 수동 업데이트입니다.
Chrome Web Store에 등록되면 Chrome이 자동으로 업데이트합니다.

## 사용 전에 알아두세요

- 자막 카드의 ★ 버튼(또는 `Alt+B`)으로 현재 문장을 북마크하고, **내 보관함**의 ★ 북마크 필터에서 모아 해당 시각으로 이동할 수 있습니다.
- 자막 카드의 ↻ 버튼(또는 `Alt+R`)으로 현재 문장을 다시 듣고, `Alt+L` 또는 설정의 `현재 문장 반복`으로 반복 재생할 수 있습니다.
- DeepL API 키가 필요합니다. Free/Pro 키를 자동으로 구분하며, 번역할 자막 문장은 선택한 번역 API로 전송됩니다.
- 강의 자막(CC)이 WebVTT로 로드되어야 합니다. Udemy 자동 생성 자막과 Google Drive 자동 백업을 지원합니다.
- API 키는 브라우저에만 저장됩니다. 번역은 사용자의 API 키로 요청하며 LectureTranslate 서버는 없습니다. Google Drive를 연결하면 번역 기록이 내 Drive에도 자동 백업됩니다.
- DeepL API 카드 아래에서 문자 사용량(여러 키면 합계)을 표시합니다. DeepL API Pro는 다음 리셋 날짜도 함께 표시하고, API Free·Pro Classic은 DeepL API가 리셋 날짜를 제공하지 않습니다.
- 원문·번역 기록은 `내 보관함`에서 확인하고 JSON으로 백업할 수 있습니다. JSON에는 API 키가 들어가지 않습니다.
- 바뀐 내용과 이전 버전은 [Releases](https://github.com/lakP44/lingodock_releases/releases)에서 볼 수 있습니다.

## 릴리스 파일

| 파일 | 설명 |
| --- | --- |
| `lingodock-extension.zip` | 설치용 ZIP. 최신 릴리스 다운로드 링크가 이 파일을 가리킵니다. |
| `lingodock-extension-<버전>.zip` | 버전별 보관용 ZIP |
| `lingodock-extension.sha256` | 설치용 ZIP의 SHA-256 |
| `lingodock-release.json` | 버전·다운로드 URL·SHA-256 메타데이터 |

## 라이선스

MIT License. 이 저장소에는 소스 코드가 포함되어 있지 않지만, 확장 ZIP 안에는 브라우저에서 실행되는 JavaScript가 들어 있습니다.
