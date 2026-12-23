# superapp-cdn — 9대 슈퍼앱 CDN v3.30.1 (Part 1 / 5)

- 이 사이트는 5분할 배포의 **Part 1** 입니다: 01_자격의정석 548팩, 04_CertAtlas_US 204팩 (합계 752팩 · 3,028,454문항 · gzip 799.6MB)
- Part 2: https://kwangmin88.github.io/superapp-cdn-b/ — 01 555팩, 04 200팩 · 799.6MB
- Part 3: https://kwangmin88.github.io/superapp-cdn-c/ — 01 539팩, 04 213팩 · 799.6MB
- Part 4: https://kwangmin88.github.io/superapp-cdn-d/ — 01 318팩, 02 38팩, 03 34팩, 04 27팩, 05 147팩, 06 124팩, 07 156팩, 08 126팩, 09 56팩 · 799.6MB
- Part 5: https://kwangmin88.github.io/superapp-cdn-e/ — 01 551팩, 04 202팩 · 799.6MB
- 배치: 01_자격의정석 · 04_CertAtlas_US 는 5개 사이트에 팩 단위로 분산(LPT), 02·03·05~09 는 Part 4(D) 고정
- 루트 매니페스트: `manifest_part1.json` / 라우팅 표: `cdn_route.json`
- 전체: v3.30.1 (2026-12-23) · 9카테고리 4,038팩 · 15,053,659문항 · 26,839과목 · gzip 3,998.1MB
- 기존 설치본(v1.5.0) 호환을 위해 각 카테고리 경로의 `manifest.json`은 새 사이트 절대 URL을 담은 C안 스텁입니다. 01_자격의정석의 전체 목록은 `01_자격의정석/manifest-gz.json` 입니다.
