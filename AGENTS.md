# 9to6.github.io (`app.uniqbuild.co.kr`) 프로젝트 지침

## 프로젝트 개요

UniqBuild 앱 포트폴리오의 공식 정적 웹사이트 저장소입니다. GitHub Pages로 호스팅되며 커스텀 도메인 `app.uniqbuild.co.kr`(`CNAME`)을 사용합니다.

각 모바일·확장 앱의 **개인정보처리방침**, **지원(Support) 페이지**, **계정 삭제 안내**, **스토어 연결 링크**, 그리고 광고 검증용 **`app-ads.txt`**를 관리합니다.

## 배포 방식

- 별도 빌드 과정 없는 순수 정적 HTML/CSS/이미지 저장소입니다.
- `main` 브랜치에 push하면 GitHub Pages가 자동으로 배포합니다.

## 디렉터리 구조 및 앱 매핑

| 경로 | 대상 앱 / 용도 | 대응 저장소 |
|------|----------------|-------------|
| `index.html`, `index-ko.html`, `index-en.html` | 메인 포털 페이지 (다국어) | — |
| `about.html`, `about-en.html` | 회사/개발자 소개 | — |
| `app-ads.txt` | IAB 앱 광고 판매자 인증 파일 (Unity LevelPlay 등) | 전역 |
| `google-ads-api-use-case*.html` | Google Ads API 심사/설명 문서 | — |
| `assets/` | 공용 아이콘·이미지 등 정적 리소스 | — |
| `bottlelog/` | BottleLog (바틀로그) 정책·지원 | `projects/bottlelog` |
| `keyquest-typing/` | KeyQuest (키퀘스트) 정책·지원 | `projects/keyboard_treasure` |
| `mart-sale/` | 코코장보기 (마트 전단지) 정책·지원 | `projects/mart-flyer` |
| `loop-lingo/` | Loop Lingo Chrome 확장 정책·지원 | `projects/loop-lingo-extension` |
| `when-stars-light-up/` | When Stars Light Up 정책·지원 | `projects/when-stars-light-up` |
| `wallfit/` | WallFit 정책·지원 | — |
| `find-difference/` | 틀린그림찾기 정책·지원 | `private/findout_difference` |
| `cinema-one-plus/` | Cinema One Plus 정책·지원 | `projects/cinema-oneplus` |
| `meetphrase/` | MeetPhrase 정책·지원 | — |

## 수정 규칙

1. **한/영 쌍 동기화**:
   - 각 앱 폴더의 `privacy-policy-ko.html`과 `privacy-policy-en.html`은 항상 같은 정책 내용을 유지합니다. 한쪽만 수정하지 않습니다.
   - 지원 페이지도 `support.html` / `support-en.html` 쌍이 있는 앱은 함께 갱신합니다.
   - 메인 포털 수정 시 `index.html`과 `index-ko.html`(필요 시 `index-en.html`)의 앱 설명·스토어 링크를 일치시킵니다.
2. **광고·추적 정책 일치**:
   - 앱의 광고 SDK(Unity LevelPlay, Meta Audience Network 등)나 ATT/개인화 정책이 바뀌면 해당 앱의 개인정보처리방침과 `app-ads.txt`를 앱 심사 제출 전에 함께 갱신합니다.
3. **계정 삭제 및 데이터 보관 안내**:
   - 계정 기능이 있는 앱(예: BottleLog)은 App Store / Google Play 심사 요건에 맞춰 개인정보처리방침과 지원 페이지에 계정 삭제 경로를 명확히 유지합니다.
4. **URL 안정성**:
   - 스토어 콘솔(App Store Connect, Google Play Console, Chrome Web Store)에 이미 등록된 파일 경로(`/<app>/privacy-policy-ko.html`, `/<app>/support.html` 등)는 이름을 바꾸거나 삭제하지 않습니다.
