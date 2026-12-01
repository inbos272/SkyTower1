# Google Play 출시 가이드 (Sky Tower)

## 0. 먼저 정할 것: 포장 방법

| 방법 | 장점 |
| --- | --- |
| **A. PWABuilder (Trusted Web Activity)** | 지금 GitHub Pages 주소를 그대로 앱으로 포장합니다. 업데이트는 웹에 올리면 바로 반영됩니다. |
| **B. Capacitor (Android Studio)** | 네이티브 앱으로 빌드합니다(README의 "Android / iOS 앱 빌드"). |

이 판에는 광고가 없으므로 더 간단한 **A**로 시작하는 것을 추천합니다. 나중에 B로 바꿀 때는 패키지 이름을 같게 유지하세요.

두 방법 모두 앱과 웹 주소 어디서나 게임이 그대로 실행됩니다.

## 1. PWABuilder로 Android 패키지 만들기 (방법 A)

1. GitHub Pages에 올린 주소 `https://<아이디>.github.io/<저장소>/SkyTower/www/`를 [pwabuilder.com](https://www.pwabuilder.com)에 넣습니다.
2. **Package For Stores → Android → Google Play**에서 아래처럼 설정합니다.

| 항목 | 값 |
| --- | --- |
| Package ID | `com.polardino.skytower` (한 번 정하면 바꿀 수 없음) |
| App name / Launcher name | `Sky Tower` |
| App version / version code | `1.0.0` / `1` (업데이트마다 version code +1) |
| Host, Start URL | PWABuilder가 매니페스트에서 채움 (`./index.html`) |
| Theme color / Nav color / Background | `#0A1626` |
| Splash fade out | 300 ms |
| Display mode | Fullscreen |
| Orientation | Portrait |
| Notifications | 끔 |
| Location delegation | 끔 |
| Google Play billing | 끔 |
| Signing key | **New** — 받은 `.keystore`와 비밀번호를 **반드시 따로 백업**하세요. 잃어버리면 업데이트할 수 없습니다. |

3. 다운로드한 zip 안의 파일은 다음과 같이 씁니다.
   - `.aab`: Play Console에 올립니다.
   - `.apk`: 내 휴대폰에서 시험해 봅니다.
   - `assetlinks.json`: 주소창 없이 실행되게 하는 파일입니다. 4번에서 사용합니다.
4. `assetlinks.json`은 **도메인 맨 위**의 `/.well-known/assetlinks.json`에 있어야 합니다.
   - GitHub Pages라면 `<아이디>.github.io` 이름의 저장소(사용자 사이트)에 `.well-known/assetlinks.json`을 올립니다.
   - 사용자 사이트 저장소에는 `_config.yml`에 `include: [".well-known"]` 한 줄이 필요합니다.
   - 이 파일이 없으면 앱 위쪽에 주소창이 보입니다.
5. Play Console의 **앱 서명**을 쓰면 Google이 발급한 SHA-256 지문도 `assetlinks.json`에 추가해야 합니다(PWABuilder 안내 참고).

### 매니페스트 (`www/manifest.webmanifest`) — 이미 맞춰 둔 항목
- `id`, `name`, `short_name`, `description`
- 아이콘: 일반 96·192·512, 마스커블 192·512
- 스크린샷: 세로 3장, 가로 1장
- `display`: fullscreen, `orientation`: portrait
- 배경·테마 색: #0A1626 (스튜디오 스플래시와 같은 색)
- `categories`: games
- 홈 화면 바로가기 2개: 타임 어택, AI 대전
- `launch_handler`
- 서비스 워커(`sw.js`)는 오프라인 실행을 지원합니다.

## 2. Play Console 등록 정보

- **앱 이름:** Sky Tower
- **짧은 설명(80자):** 끝없이 솟은 탑을 올라라! 용암보다 빠르게, 한 층 더 높이.
- **자세한 설명:** README의 기능 목록을 참고해 작성합니다.
  - 9개 세계
  - 캐릭터 43종과 능력
  - 타임 어택
  - AI·온라인 대전과 랭크전
  - 일일 미션과 명예의 전당
- **카테고리:** 게임 → 아케이드
- **그래픽 자료:**
  - 아이콘 512×512: `www/icons/icon-512.png`
  - 그래픽 이미지 1024×500: 별도로 만들어야 합니다.
  - 휴대폰 스크린샷: 최소 2장. `www/screenshots/*.jpg`를 쓸 수 있습니다.
- **개인정보처리방침 URL:** `https://<아이디>.github.io/<저장소>/SkyTower/www/privacy.html`. 파일 안의 **연락처 이메일**은 직접 채워 주세요.
- **광고 포함:** 아니요
- **콘텐츠 등급(IARC) 설문:**
  - 폭력: 만화풍, 캐릭터가 용암에 빠지는 정도
  - 사용자 간 상호작용: 닉네임만 공개, 채팅 없음
  - 예상 등급: 전체이용가 또는 3+
- **타깃 연령층:** 13세 이상을 권장합니다. 아동 대상으로 지정하면 "가족 정책"이 적용됩니다.

### 데이터 보안 설문 답변 예시

| 질문 | 답 |
| --- | --- |
| 데이터 수집 | 예: 기기 또는 기타 ID(게임이 만든 무작위 ID), 앱 활동(게임 기록), 닉네임 |
| 광고 | 없음 (광고 ID 수집 안 함) |
| 전송 중 암호화 | 예 (HTTPS / WSS) |
| 삭제 요청 방법 | 앱의 **설정 → 진행 데이터 초기화**로 서버 기록까지 삭제 |
| 판매·공유 | 판매하지 않음 |
