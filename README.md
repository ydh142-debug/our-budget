# 우리집 가계부

윤동현·고수진 부부가 폰에서 같이 쓰는 실시간 공유 가계부(PWA)입니다.

- 앱: https://ydh142-debug.github.io/our-budget/
- 데이터: Firebase Cloud Firestore (`our-budget-ydh`, 서울 리전 `asia-northeast3`) — `households/ydh-sujin` 아래 컬렉션
  - `transactions` (내역)
  - `fixed_expenses` (고정비)
  - `budgets` (월 예산, 문서 ID = `YYYY-MM`)
  - `fixed_applied` (고정비 반영 표시, 문서 ID = `<고정비ID>_<YYYY-MM>`)
- 순수 HTML/CSS/JS 한 파일 + 서비스 워커(오프라인 캐시)
- 안드로이드 크롬에서 주소를 열고 "홈 화면에 추가"를 누르면 앱처럼 설치됩니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 가계부 앱 본체 (Firestore 실시간 연동) |
| `manifest.webmanifest` | 앱 이름·아이콘·시작 주소 설정 |
| `sw.js` | 오프라인 캐시 서비스 워커 |
| `icons/icon-192.png`, `icons/icon-512.png` | 홈 화면 아이콘 |

수정은 `index.html`을 고쳐 `main` 브랜치에 올리면 몇 분 뒤 사이트에 반영됩니다.
