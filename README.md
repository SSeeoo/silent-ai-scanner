# 원키 무음 AI 스캐너 (PWA)

조용한 독서실에서 안드로이드 폰(Chrome/Brave) + 블루투스 키보드·마우스 조합으로 **100% 무음·초저지연** 문제 스캔 및 풀이를 실행하는 정적 웹 앱입니다.

## 주요 기능
- **100% 무음 구조**: 카메라 앱 호출 없이 `getUserMedia(audio: false)` -> `<canvas>` 캡처 + 저자극 블루 플래시
- **최신 Gemini SSE 스트리밍**:
  - `1`: `gemini-3.5-flash-lite` (`thinkingLevel: "MINIMAL"`) — 초고속 정답
  - `2`: `gemini-3.8-flash` (`thinkingLevel: "LOW"`) — 고정밀 풀이
  - `3`: `gemini-3.8-flash` (`thinkingLevel: "MEDIUM"`) — 고난도 심층 추론
  - 설정 패널의 **연결 테스트** 버튼으로 API 키 및 모델 가용성 즉시 확인
- **독서실 거치 최적화**: `navigator.wakeLock`으로 화면 꺼짐 방지 (백그라운드 복귀 시 자동 재획득)
- **카메라 제어 강화**: 광학/디지털 줌 슬라이더, 화면 탭 초점, 문제 영역만 잘라 보내는 드래그 크롭 박스, 직전 캡처 재전송(`R`)
- **경량 Markdown + KaTeX 수식 렌더링**: 스트리밍 중 프레임 저하 없이 수식과 풀이를 깔끔하게 표시
- **PWA 설치 지원**: `manifest.json` + `sw.js`로 홈 화면에 앱처럼 추가

## 단축키 모음 (블루투스 키보드)
| 키 | 동작 |
|---|---|
| `Space` | 즉시 무음 캡처 및 AI 전송 |
| `R` | 방금 찍은 이미지로 모델/프롬프트만 바꿔 재요청 |
| `1` / `2` / `3` | 초고속 / 고정밀 / 심층 추론 모델 전환 |
| `C` (`Shift+C`) | 문제 영역 크롭 박스 ON/OFF (위치 초기화) |
| `F` | 중앙 자동 초점 다시 맞추기 |
| `+` / `-` / `0` | 줌 확대 / 축소 / 1.0x 초기화 |
| `V` | 카메라 영역 축소/복원 (긴 풀이 읽기용) |
| `[` / `]` | 최근 풀이 기록(최대 12개) 탐색 |
| `Y` | 현재 답변 클립보드 복사 |
| `S` | 설정 패널(API 키·프롬프트·렌즈) 열기/닫기 |
| `Esc` | 진행 중단 및 화면 초기화 |

## GitHub Pages로 3분 HTTPS 배포하기 (안드로이드 카메라 권한 필수)
안드로이드 브라우저는 보안상 **HTTPS** 주소에서만 후면 카메라(`getUserMedia`)와 화면 꺼짐 방지(`Wake Lock`)를 허용합니다.

1. GitHub에서 새 저장소(예: `silent-ai-scanner`)를 생성합니다. (Public 또는 GitHub Pro Private)
2. 이 폴더의 파일(`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`)을 저장소 최상단에 업로드(Push)합니다.
3. 저장소 상단 **Settings → Pages**로 이동합니다.
4. **Build and deployment → Branch**에서 `main` / `/ (root)`를 선택하고 **Save**를 누릅니다.
5. 1~2분 뒤 생성되는 `https://<본인아이디>.github.io/silent-ai-scanner/` 주소로 안드로이드 Chrome/Brave에서 접속합니다.
6. 브라우저 메뉴(⋮) → **홈 화면에 추가 / 앱 설치**를 누르면 주소창 없는 전체화면 앱으로 바로 사용할 수 있습니다.
7. 앱 실행 후 우측 상단 **설정**에서 Gemini API 키를 입력하고 **연결 테스트**를 눌러 확인합니다. (API 키는 브라우저 `localStorage`에만 저장되며 코드나 서버로 전송되지 않습니다.)
