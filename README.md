# 개인정보처리방침 (쏙재고 · 딱급여 · 깔끔문서 · 냥냥 블록 · 딱기한 · 딱소음 · 시그널 제로 · 딱한잔 · 딱붙어 · 딱누끼 · 딱쿠폰)

구글 플레이 스토어에 등록할 열한 앱의 개인정보처리방침 공개 페이지입니다.

- https://power33014431-cmyk.github.io/privacy-policy/ — 목록
- https://power33014431-cmyk.github.io/privacy-policy/ssok-jaego.html — 쏙재고 (kr.hjhapps.ssokjaego)
- https://power33014431-cmyk.github.io/privacy-policy/ttak-pay.html — 딱급여 (kr.hjhapps.ttakpay)
- https://power33014431-cmyk.github.io/privacy-policy/clean-viewer.html — 깔끔문서 (kr.hjhapps.cleanviewer)
- https://power33014431-cmyk.github.io/privacy-policy/nyang-block.html — 냥냥 블록 - 고양이 퍼즐 (com.nyangblock.app)
- https://power33014431-cmyk.github.io/privacy-policy/dakgihan.html — 딱기한 · 소비기한 관리 (kr.hjhapps.dakgihan)
- https://power33014431-cmyk.github.io/privacy-policy/ddaksoem.html — 딱소음 · 층간소음 증거 기록기 (kr.hjhapps.ddaksoem)
- https://power33014431-cmyk.github.io/privacy-policy/signal-zero.html — 시그널 제로 · 시즌 1 (kr.hjhapps.signalzero)
- https://power33014431-cmyk.github.io/privacy-policy/ddakhanjan.html — 딱한잔 · 술게임 · 파티 게임 (kr.hjhapps.ddakhanjan)
- https://power33014431-cmyk.github.io/privacy-policy/ttakduel.html — 딱붙어 · 2인용 게임 · 친구 대전 (kr.hjhapps.ttakduel)
- https://power33014431-cmyk.github.io/privacy-policy/snapbg.html — 딱누끼 · AI 누끼 · 배경 제거 (kr.hjhapps.snapbg)
- https://power33014431-cmyk.github.io/privacy-policy/ddakcoupon.html — 딱쿠폰 · 게임 쿠폰 · 게임톡 (kr.hjhapps.ddakcoupon)

## 고칠 때

GitHub Pages가 **`gh-pages` 브랜치**를 배포하도록 설정되어 있습니다(API 권한 때문에 `main`을 소스로 지정하지 못해, `gh-pages` 브랜치를 올리며 자동 활성화됨).

그래서 방침을 고칠 때는 같은 내용을 **`main`과 `gh-pages` 두 브랜치에 모두** 올려 주세요. `gh-pages`에 올린 것만 실제로 인터넷에 반영됩니다.

    git checkout main && git add -A && git commit -m "..." && git push origin main
    git checkout gh-pages && git merge main && git push origin gh-pages

`index.html`이 첫 페이지이고, 나머지 html 파일이 각 앱의 방침입니다. `.nojekyll`은 Jekyll 처리를 끄는 파일이라 지우지 마세요.

## 방침 원본

각 앱 저장소의 스토어 자산 폴더에 있는 `privacy-policy.html`이 원본입니다.

- 쏙재고: 시행일 2026-12-14 (팀 매장 공유 Supabase 동기화 · 인앱결제 · 오류 건의함 Web3Forms 반영)
- 딱급여: 시행일 2026-12-13
- 깔끔문서: 시행일 2026-12-13
- 냥냥 블록: 시행일 2026-12-16 (AdMob 광고 · 인앱결제 3종 · 주간 리그 Supabase 순위표 반영)
- 딱기한: 시행일 2026-12-18 (AdMob 광고 · 로컬 알림 · 카메라 바코드/날짜 OCR · 오류 건의함 Web3Forms 반영)
- 딱소음: 시행일 2026-12-27 (마이크 권한 · 100% 로컬 저장 · 통신비밀보호법 비공인 참고용 · 화면이 켜져 있는 동안만 측정(야간 감시 포그라운드 서비스·알림 제거) · AdMob · 평생 프로 · 오류 건의함 Web3Forms 반영)
- 딱한잔: 시행일 2026-12-28 (AdMob 광고 · 100% 로컬 저장 · 인앱결제 없음 · 술자리 19+ 모드 · 계정/서버 없음)
- 딱붙어: 시행일 2026-12-29 (AdMob 광고 — 13종 미니게임 플레이·결과 화면엔 광고 없음 · 100% 로컬 저장 · 인앱결제 없음 · 계정/서버 없음)
- 딱누끼: 시행일 2026-12-30 (AdMob 광고 — ‘저장 & 공유’ 화면 하단 배너 1개 · 사진은 기기 안에서만 처리 · 온디바이스 ML Kit · 인앱결제 없음 · 계정/서버 없음)
- 딱쿠폰: 시행일 2027-01-02 (원본 `downloads/ddakcoupon-playstore-prep/privacy-tapcoupon.html` → `ddakcoupon.html` · AdMob 배너 1개 · Supabase 실시간 게임톡·쿠폰 제보 · 앱 권한 7개(광고 SDK 내부 선언 포함) · 닉네임 최대 12자 · 쿠폰 코드 영문·숫자·-·_·! 대소문자 유지 · 인앱결제 없음)

문의: nambu3301@naver.com
