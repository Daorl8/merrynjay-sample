# STRUCTURE — merrynjay-sample (메리엔제이 MERRY&JAY)

배포: https://merrynjay-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · 방향성 A 「Typewriter Lash Studio」 | ✅ |
| mj-hero.webp | 히어로 560×700 (img 621442118… x170–730 · y0–700 · 워터마크 제외) | ✅ |
| mj-w1~w4.webp | 시술 사진 800×800 (624224086 네츄럴볼륨 · 624075768 러시안볼륨 2D 위 글자 크롭 · 570110311 · 622067758) | ✅ |
| mj-c1 · mj-c2.webp | 수강 사진 800×800 (631591848 일반과정 · 638294843 심화과정) | ✅ |
| mj-owner.webp | 원장 720×720 흑백 (526848425) | ✅ |
| mj-courier-v01.woff2 · mj-courier-b-v01.woff2 | Courier Prime 400 · 700 영문 서브셋 | ✅ |
| mj-pretendard-v01.woff2 | Pretendard 400–700 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-mj-v01.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-mj-v01.png | 파비콘 180×180 (먹색 바탕 분홍 &) | ✅ |
| wrangler.toml | name = merrynjay-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky · MERRY&JAY 워드마크 · 카톡 예약) → 히어로 → #lash → #perm → #wax → #academy(먹색) → #owner → #visit(정보표 · 구글 지도 좌표 핀) → 푸터 → 모바일 하단 바(카톡 예약 · 네이버 플레이스 · 전화)

## 토큰
paper #FAFAF8 · white · gray #F1EFEC · ink #1B1B1B · soft #5E5E5E · cherry #A3202F · blush #F2B8C0(먹색 위) · 모서리 2px
