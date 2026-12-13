# superapp-cdn 스테이징 (GitHub Pages 1GB 최적화)

생성: 2026-12-14T06:33:19+09:00 · 소스: `products/superapp-packs`

## 용량 실측

| 카테고리 | 팩 | .json | .json.gz |
|---|---:|---:|---:|
| 01_자격의정석 | 912 | 5,023.6 MB | 479.9 MB |
| 02_공시의정석 | 38 | 80.2 MB | 6.5 MB |
| 03_수능논술의정석 | 34 | 89.0 MB | 7.7 MB |
| 04_CertAtlas_US | 196 | 2,056.9 MB | 157.8 MB |
| 05_ExamPass_Asia | 72 | 333.7 MB | 35.0 MB |
| 06_EuroCert_Master | 66 | 228.7 MB | 20.7 MB |
| 07_GlobalPass | 64 | 240.2 MB | 24.4 MB |
| 08_TechCert_Pro | 93 | 605.4 MB | 49.8 MB |
| 09_LinguaPass_Global | 51 | 145.8 MB | 14.1 MB |
| **합계** | **1526** | **8,803.5 MB** | **795.9 MB** |

- 평문 .json 전체 8,803.5 MB → GitHub Pages 1GB 한도 **초과**(fits=False)
- gzip 전체 795.9 MB (압축률 9.0%)
- 평문 스테이징(수정 반영 팩) 0.0 MB · 배포 합계 **795.9 MB** → 1GB **이내**
- 남는 여유 204.1 MB

## 프로파일

### A. gzip (권장, 전 팩 615개)
- 파일: `<카테고리>/packs/<팩>.json.gz`, `manifest-gz.json`, `<카테고리>/manifest-gz.json`
- 각 팩 항목에 `encoding: "gzip"`, `bytesRaw`, `bytes`(gz), `sha256Gz` 가 들어 있다.
- **전제**: 앱 셸이 `.gz` 를 내려받아 해제해야 한다(DecompressionStream 등). 현재 셸은 평문 `.json` 만 읽는다.

### B. 평문 (현재 셸 그대로)
- 파일: `<카테고리>/packs/<팩>.json`, `manifest.json`, `<카테고리>/manifest.json`
- 평문으로 올린 팩: (없음)
- 목록에 그 팩만 남기 때문에 카탈로그도 그 범위만 보인다. 나머지 팩을 함께 서비스하려면 R2(`tools/superapp-ingest/sync_r2_cdn.sh`)처럼 1GB 제한이 없는 호스트를 쓴다.

## 배포 (실제 push 는 사람이 결정)

```bash
cd products/superapp-cdn-stage
git init && git add -A
git commit -m "superapp CDN: 과목명 수정 + gzip 스테이징"
git branch -M main
git remote add origin https://github.com/kwangmin88/superapp-cdn.git
git push -u origin main
```

Pages 설정: Settings → Pages → Branch `main` / root.

## 검증

```bash
python3 - <<'PY'
import gzip, json, pathlib
idx = json.load(open('GZ_INDEX.json'))
for key, row in list(idx['files'].items())[:3]:
    cat, name = key.split('/', 1)
    raw = gzip.decompress(pathlib.Path(cat, 'packs', name + '.gz').read_bytes())
    print(name, len(raw) == row['rawBytes'])
PY
```
