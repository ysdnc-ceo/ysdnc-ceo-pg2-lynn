# 평택 고덕 우미 린 더 프리미어 분양 상담 페이지

주소: https://gd-lynn.co.kr/  (저장소 ysdnc-ceo/pg2-lynn, GitHub Pages)

모든 파일을 저장소 루트에 그대로 올립니다. 폴더는 없습니다.

## 자주 고치는 곳 (index.html)
| 항목 | 찾을 문구 |
|---|---|
| 대표번호 | `1688-4609`, `tel:16884609` (모두 바꾸기) |
| 히어로 상태 문구 | `class="status"` |
| 히어로 가격대·뱃지 | `class="prices"`, `class="badges"` |
| 분양 조건 | `id="terms"` |
| 타입별 분양가 | `id="price"` (자주 묻는 질문 `id="faq"`에도 같은 금액이 있음) |
| 입주자모집공고 | `notice_2026000515.pdf` 파일을 같은 이름으로 덮어쓰기 |
| 상담 폼 수신 | 맨 아래 `script.google.com` 주소 (기존 현장과 같은 시트, `[고덕우미린]` 태그) |
| 추적 코드 | `<head>` 끝의 "추적 코드" 주석 자리에 GA4·메타 픽셀 코드 넣기 |
| 색상 | `:root`의 `--main`(차콜) · `--point`(오렌지) |

## 이미지
logo.svg / logo_w.svg(어두운 배경용), siteplan(배치도), dongho(동·호라인 배치도), map(입지도),
cg_balcony · cg_plaza(투시도), community(커뮤니티 배치도), homeniq, airclean,
u{타입}_{1 확장기본 | opt 유상옵션}.jpg (평면도, 타입: 84a 84b 84d 94at 94bt 94dt 101a 101b 111at 111bt)

## 도메인
CNAME 파일: gd-lynn.co.kr
DNS: A 레코드 @ → 185.199.108.153 / 109.153 / 110.153 / 111.153, CNAME `www` → `ysdnc-ceo.github.io`
