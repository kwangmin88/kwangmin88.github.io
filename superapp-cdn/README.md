# superapp-cdn — 9대 슈퍼앱 CDN v3.32.1 (Part 1 / 5)

- 이 사이트는 5분할 배포의 **Part 1** 입니다: 01_자격의정석 596팩, 04_CertAtlas_US 235팩 (합계 831팩 · 3,343,496문항 · gzip 915.2MB)
- Part 2: https://kwangmin88.github.io/superapp-cdn-b/ — 01 628팩, 04 205팩 · 915.2MB
- Part 3: https://kwangmin88.github.io/superapp-cdn-c/ — 01 615팩, 04 218팩 · 915.2MB
- Part 4: https://kwangmin88.github.io/superapp-cdn-d/ — 01 318팩, 02 38팩, 03 34팩, 04 29팩, 05 156팩, 06 134팩, 07 168팩, 08 127팩, 09 56팩 · 915.2MB
- Part 5: https://kwangmin88.github.io/superapp-cdn-e/ — 01 600팩, 04 230팩 · 915.2MB
- 배치: 01_자격의정석 · 04_CertAtlas_US 는 5개 사이트에 팩 단위로 분산(LPT), 02·03·05~09 는 Part 4(D) 고정
- 루트 매니페스트: `manifest_part1.json` / 라우팅 표: `cdn_route.json`
- 전체: v3.32.1 (2026-12-24) · 9카테고리 4,387팩 · 16,545,609문항 · 28,806과목 · gzip 4,576.0MB
- 기존 설치본(v1.5.0) 호환을 위해 각 카테고리 경로의 `manifest.json`은 새 사이트 절대 URL을 담은 C안 스텁입니다. 01_자격의정석의 전체 목록은 `01_자격의정석/manifest-gz.json` 입니다.
