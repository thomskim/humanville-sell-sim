# Antigravity 배포 작업 지시서 (GitHub + Vercel)

## 목표
현재 폴더의 정적 웹앱(`index.html`, `vercel.json`)을 로컬에서 검증한 뒤, 새 GitHub 저장소에 올리고 Vercel 무료 플랜(Hobby)으로 공개 배포하여 공유 가능한 HTTPS URL을 반환한다.

## 작업 단계
1. **사전 점검**
   - `index.html`에 개인정보(특정 동·호수, 개인 계좌번호, 개인 이자 납부 내역, 전화번호)가 포함되어 있지 않은지 확인한다.
   - 로컬 정적 서버 또는 브라우저 미리보기로 모바일 뷰포트(`390x844`)에서 4개 탭(`정산·진단`, `경쟁·실거래`, `주변시세`, `특약·문자`) 전환, 슬라이더 계산, 초성 검색, 복사 버튼 오류 여부를 확인한다.
2. **Git 초기화 및 GitHub 저장소 생성**
   - `git init` 후 `main` 브랜치에 초기 커밋을 생성한다.
   - GitHub에 새 저장소(예: `humanville-sell-sim`, Public 또는 사용자 지정)를 생성하고 `origin main`으로 일반 푸시(`git push -u origin main`)한다.
3. **Vercel 배포**
   - 해당 GitHub 저장소를 Vercel 프로젝트로 연결해 정적 사이트(Framework Preset: Other)로 프로덕션 배포한다.
4. **배포 결과 검증 및 보고**
   - 배포된 `https://*.vercel.app` URL에 HTTP 200 응답으로 정상 접속되는지 확인한 뒤, 최종 공유 URL과 수정 사항을 간결하게 보고한다.

## 엄수할 가드레일
- `git push --force` (특히 `main` 브랜치 강제 푸시) 절대 금지
- 유료 API, 유료 호스팅 플랜 결제 또는 과금 유발 설정 절대 금지
- 외부 SNS, 네이버 카페, 카카오톡, 커뮤니티 자동 게시 절대 금지 (URL 생성 및 검증까지만 수행)
