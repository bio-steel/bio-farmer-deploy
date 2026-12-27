# BIOFARMER Global Website (https://bio-farmer.kr) Deployment Releases

BIOFARMER 글로벌 홈페이지(https://bio-farmer.kr)의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용)

1. 아래 v2026.12.27 ZIP 6개를 **모두** 내려받아 한 폴더에 차례로 압축을 풉니다. (각 ZIP은 따로 풀어도 되며, 풀면 모두 같은 `website/...` 상대 경로로 합쳐집니다.)
2. 완성된 `website/` 폴더의 **내용물을** 홈페이지 루트(`/www`)에 그대로 올리면 배포가 끝납니다.

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 파일입니다. 분할 조각(.z01/.part1)이나 합치기 프로그램이 필요 없습니다.

## 릴리즈 v2026.12.27 (2026-12-27)

- Release 페이지: https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.27
- 전체 크기 합계: 276,500,552 B (263.7 MiB), 파일 180개 / MP4 20편

| # | ZIP 파일 | 크기 | 들어 있는 내용 | 다운로드 직링크 |
|---|---|---|---|---|
| 01 | `BIOFARMER-01-site-and-images.zip` | 42,499,877 B (40.5 MiB) | `website/`의 HTML·CSS·JS·이미지·자막(107개), `captures/` 51개, `README.md`, `검증기록-v3.md` | https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.27/BIOFARMER-01-site-and-images.zip |
| 02 | `BIOFARMER-02-videos-main-01.zip` | 54,154,780 B (51.6 MiB) | 홍보관 핵심 영상 4편: `prologue-crisis.mp4`, `prologue-crisis-en.mp4`, `promo-v3_2_1-ko.mp4`, `promo-v3_2-en.mp4` | https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.27/BIOFARMER-02-videos-main-01.zip |
| 03 | `BIOFARMER-03-videos-main-02.zip` | 53,239,509 B (50.8 MiB) | 홍보관 핵심 영상 4편: `promo-v3_2-es.mp4`, `promo-v3_2-zh.mp4`, `field-guide-v2.mp4`, `field-guide-en.mp4` | https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.27/BIOFARMER-03-videos-main-02.zip |
| 04 | `BIOFARMER-04-videos-main-03.zip` | 26,242,682 B (25.0 MiB) | 홍보관 핵심 영상 2편: `field-evidence-ko.mp4`, `field-evidence-en.mp4` | https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.27/BIOFARMER-04-videos-main-03.zip |
| 05 | `BIOFARMER-05-videos-products-a.zip` | 50,326,232 B (48.0 MiB) | 제품 영상 5편: `prod-root.mp4`, `prod-leaf.mp4`, `prod-acid.mp4`, `prod-growth.mp4`, `prod-recovery.mp4` | https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.27/BIOFARMER-05-videos-products-a.zip |
| 06 | `BIOFARMER-06-videos-products-b.zip` | 50,037,472 B (47.7 MiB) | 제품 영상 5편: `prod-water.mp4`, `prod-salt.mp4`, `prod-guard.mp4`, `prod-seed.mp4`, `prod-heading.mp4` | https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.27/BIOFARMER-06-videos-products-b.zip |

모든 영상은 `website/assets/media/`(핵심 영상) 또는 `website/assets/media/products/`(제품 영상) 경로로 들어가며, 자막(`website/assets/media/subs/`)은 01번 ZIP에 들어 있습니다.

## 압축을 풀면 생기는 구조

```
website/
  index.html
  robots.txt
  sitemap.xml
  README.md
  assets/css, assets/js, assets/img, assets/media/subs
  assets/media/*.mp4            ← 02~04번 ZIP
  assets/media/products/*.mp4   ← 05~06번 ZIP
captures/                       ← 화면 캡처 51장 (검증용, 서버 업로드 불필요)
README.md
검증기록-v3.md
```

`captures/`, 최상위 `README.md`, `검증기록-v3.md`는 검증·인수인계용 기록이며 홈페이지 서비스에는 필요하지 않습니다.
