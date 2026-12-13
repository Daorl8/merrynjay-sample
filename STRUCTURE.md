# STRUCTURE — merrynjay-sample (메리엔제이 MERRY&JAY)

배포: https://merrynjay-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · v0.2 「Coral Notice」(사장님 공지 이미지 다홍 · 흰 카드) | ✅ |
| mj-hero.webp | 히어로 560×700 (img 621442118… x170–730 · y0–700 · 워터마크 제외) | ✅ |
| mj-w1~w4.webp | 시술 사진 800×800 (624224086 네츄럴볼륨 · 624075768 러시안볼륨 2D 위 글자 크롭 · 570110311 · 622067758) | ✅ |
| mj-c1 · mj-c2.webp | 수강 사진 800×800 (631591848 일반과정 · 638294843 심화과정) | ✅ |
| mj-owner.webp | 원장 720×720 흑백 (526848425) | ✅ |
| mj-playfair-i-v01.woff2 | Playfair Display Italic 500 영문 서브셋(영어 제목 전부) | ✅ |
| mj-pretendard-v02.woff2 | Pretendard 400–700 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-mj-v02.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-mj-v02.png | 파비콘 180×180 (흰 바탕 다홍 &) | ✅ |
| _old/ | v0.1 파일 보관(index-v010 · courier · pretendard-v01 · og/favicon-v01 · 배포 제외) | ❌ |
| wrangler.toml | name = merrynjay-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky · Merry & Jay 이탤릭 · 카톡 예약) → 히어로(흰 카드) → #lash → #perm → #wax → #academy → #owner(섹션마다 흰 카드 · 가운데 영어 제목) → #visit(정보표 · 구글 지도 좌표 핀) → 푸터 → 모바일 하단 바(카톡 예약 · 네이버 플레이스 · 전화)

## 토큰
mist #F4F2F0 · white · peach #FBE3DB · salmon #D49C8D(장식) · coral #BC7563(큰 제목) · coral-d #A65E4E(버튼 · 작은 글자) · ink #3F3F3F · body #555 · soft #6B6B6B · --monogram(「&」 + 마름모 SVG 무늬 · body · 히어로 배경) · 모서리 2px(히어로 배지만 원형)
