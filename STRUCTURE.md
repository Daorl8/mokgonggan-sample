# STRUCTURE · mokgonggan-sample (v0.1 · 원페이지 · Quiet Atelier)

```
mokgonggan-sample/
├─ index.html                 단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml              name = mokgonggan-sample → mokgonggan-sample.lgt3232.workers.dev
├─ .assetsignore              img/ · _old/ · 문서 · _deploy 배포 제외
├─ mk-batang-v01.woff2        Gowun Batang 400(제목 · 히어로 · 페이지 글자만)
├─ mk-batang-bold-v01.woff2   Gowun Batang 700
├─ mk-pretendard-v01.woff2    본문(Pretendard 300–700)
├─ mk-mark-v01.webp           로고 마크만(img #1 획 추출 · 짙은 색 · 헤더 · 전체 로고 짙은 색은 img/_build/)
├─ mk-logo-light-v01.webp     로고 베이지(히어로 · 푸터)
├─ mk-wood.webp               히어로 오른쪽 우드 패널(img #47 월넛 결 · 회전 · 어둡게)
├─ mk-sp1~6.webp              시공(img #14 · 15 · 17 · 18 · 19 · 16 · 4:5)
├─ mk-f01~12.webp             맞춤가구(img #4 · 11 · 8 · 13 · 12 · 26 · 28 · 29 · 33 · 53 · 61 · 91 · 4:5)
├─ mk-ws1~4.webp              공방(img #35 · 37 · 70 · 46 · 4:3)
├─ mk-b1~4.webp               도마(img #48 · 68 · 81 · 47 · 1:1)
├─ og-mokgonggan.jpg · favicon.png
├─ img/                       원본 98장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(토프 벽 + `.panel` 우드 + `.shelf`) → `#about` → `#projects`(띠 · 사례 6) → `#interior`(6) → `#furniture`(12) → `#workshop`(띠 · 4 + 스토어 도마 4) → `#visit` → 푸터 + `.quick`.

## 규칙
- 색: 아이보리 #F7F3EC · 띠 #EFE8DC · 짙은 우드 #4A3426 · 히어로 토프 #7C7065 · 베이지 글자 #E2D6C6.
- Gowun Batang 400/700(정적 · 굵기 명시 R-58) · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 메뉴 nowrap · 899.98(R-70) · 카드 수 열 맞춤(R-69) · 모서리 2px.

## 링크
- 전화 031-571-2954 · 인스타 @woodwork_mokgonggan · 스마트스토어 mkt.shopping.naver.com/link/6b0513f4a213b24247b61006 · 네이버 지도 1444595843
