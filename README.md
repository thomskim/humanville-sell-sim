# 휴먼빌 일산 클래스원 매도 의사결정 시뮬레이터

휴먼빌 일산 클래스원 분양권 보유자가 자신의 조건(분양가, 옵션, 계약금 비율, 희망 매도가, 중도금 이자 조건)에 맞춰 전매 정산금, 경쟁 매물 위치, 주변 11개 단지 시세, 안전 특약 및 중개소 발송 문자를 한 화면에서 시뮬레이션할 수 있는 모바일 퍼스트 단일 페이지 웹앱입니다.

## 구성 파일
- `index.html`: 외부 라이브러리 없이 동작하는 순수 HTML/CSS/JS 단일 웹앱 (개인 동·호수 및 개인 계좌 이자 정보 제거 완료)
- `vercel.json`: Vercel 정적 배포 설정
- `ANTIGRAVITY_TASK.md`: Antigravity 자동 배포 작업 지시서

## 배포 방법 (GitHub + Vercel)
1. 이 폴더를 새 GitHub 저장소(`humanville-sell-sim` 등)에 푸시합니다.
2. Vercel 대시보드(`Add New -> Project`)에서 해당 저장소를 Import 후 `Deploy`를 클릭합니다.
   (또는 CLI 사용 시 `vercel --prod`)
