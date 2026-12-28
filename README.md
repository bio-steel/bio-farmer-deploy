# BIOFARMER Global Website (https://bio-farmer.kr) — Deployment Releases

BIOFARMER 글로벌 홈페이지(https://bio-farmer.kr)의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 2단계면 끝)

1. 아래 **v2026.12.28-HD ZIP 17개를 모두** 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다. (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀려서 겹치는 폴더 없이 `/www`가 곧바로 사이트 루트가 됩니다.)
2. `/www` 안의 **`MERGE-field-evidence.bat`을 더블클릭**(Windows) 한 번 → field-evidence 영상 2편(각 3조각)이 원본 mp4로 합쳐지고 SHA256 확인까지 표시됩니다. (Mac/Linux는 `sh merge-field-evidence.sh`)

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 이며 분할 조각(.z01/.part1)이 아닙니다. `field-evidence-ko/en.mp4`만 업로드 한도(64 MiB) 때문에 3조각(`.mp4.part1~3`)으로 나뉘어 있고, `MERGE-field-evidence.bat`이 `copy /b`로 바이트 그대로 복원합니다.
> 병합 후 조각 6개(`assets/media/field-evidence-*.mp4.part1~3`)는 지워도 됩니다(배치 파일이 Y/N로 물어봅니다).

## 릴리즈 v2026.12.28-HD (2026-12-28) — 전체 22편 1920×1080 웹 HD

- Release 페이지: https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.28-HD
- ZIP 17개 합계: **825,159,434 B (786.9 MiB)** / 압축 해제 후 사이트 **772.6 MiB** (MP4 22편 + 이미지·CSS·JS·자막)
- 변경: ① 전체 22편을 720p 경량본 → **1920×1080 웹 HD**로 재인코딩(마스터에서, 업스케일 없음 · H.264 High 30fps · AAC 128k 48kHz · `+faststart`) ② 2] 기업홍보영상 4개 국어의 `현장 기록` 패널에 쓰이던 병든 밭 클립 제거 → **건강한 장산 배추 현장 클립**으로 교체(오디오·자막·타이밍 동일) ③ `field-evidence-ko/en`은 **CRF 20 · maxrate 4000k**로 0:00~1:00 구간 화질 보강

| # | ZIP 파일 | 크기 | SHA256 | 들어 있는 내용 |
|---|---|---|---|---|
| 01 | `BIOFARMER-HD-01-site-and-images.zip` | 15,039,779 B (14.34 MiB) | `3f49e36ac82957598db6748c327ee5650ceec6740658462ed25f43c1b4f09b06` | `index.html`, `robots.txt`, `sitemap.xml`, `README.md`, `HD-검증기록-2026-12-28.md`, `MERGE-field-evidence.bat`, `merge-field-evidence.sh`, `assets/css·js·img`, `assets/media/subs` — **비영상 118개** |
| 02 | `BIOFARMER-HD-02-prologue-ko-en.zip` | 49,222,238 B (46.94 MiB) | `2d5d2a9b5a8d26cc4ba52c4b08be196e3653dc3ccd9217263ac1ce3a84e7dba1` | `prologue-crisis.mp4`(1:47) · `prologue-crisis-en.mp4`(1:46) — 홍보관 1] 0편 KO·EN |
| 03 | `BIOFARMER-HD-03-promo-ko.zip` | 41,871,314 B (39.93 MiB) | `d39c4fe3df2e243b73fe2b33c0cd6179d29b1586acc52e9ba13b6f7c33206737` | `promo-v3_2_1-ko.mp4`(4:12) — 홍보관 2] 기업홍보영상 KO (병든 밭 클립 교체본) |
| 04 | `BIOFARMER-HD-04-promo-en.zip` | 55,524,721 B (52.95 MiB) | `2c2103f417d52ef96ae1a781408eb2f7e600b10d3480cfe2c719526236051676` | `promo-v3_2-en.mp4`(4:32) — 2] EN (교체본) |
| 05 | `BIOFARMER-HD-05-promo-es.zip` | 58,588,020 B (55.87 MiB) | `2d941a3ee1e83bce7ad92eeef9a63213ea7650fc413aefc6a6c02029f9a625c7` | `promo-v3_2-es.mp4`(4:44) — 2] ES (교체본) |
| 06 | `BIOFARMER-HD-06-promo-zh.zip` | 50,817,750 B (48.46 MiB) | `3865c2463f3724e91350a343c0c9cb553ee85f6eb9667b3970e4f297f5f8d1ff` | `promo-v3_2-zh.mp4`(4:07) — 2] ZH (교체본) |
| 07 | `BIOFARMER-HD-07-field-guide-ko.zip` | 57,432,237 B (54.77 MiB) | `157974f17853fee25ca6b010b2bf7d9dbea131359d8fa34bbb9f6ee0b39608c1` | `field-guide-v2.mp4`(5:12) — 홍보관 3] 실무가이드 v3 KO |
| 08 | `BIOFARMER-HD-08-field-guide-en.zip` | 64,254,292 B (61.28 MiB) | `96d51bb68775f17424af25cfae7eb3c06e4959d7b0e389e02e46e3b7d0e97d1d` | `field-guide-en.mp4`(5:25) — 홍보관 3] 실무가이드 v3 EN |
| 09 | `BIOFARMER-HD-09-philosophy-ko-en.zip` | 60,100,191 B (57.32 MiB) | `7566b70b7b6de98b582a559e276bb60edd42786237043043a0035d51aa051af1` | `philosophy-ko.mp4`(2:12) · `philosophy-en.mp4`(2:12) — 03 철학·기술 매니페스토 KO·EN |
| 10 | `BIOFARMER-HD-10-products-a.zip` | 47,381,574 B (45.19 MiB) | `200507b4fdda591eba4f32980a87f8eac0138d787176aa85fffa9c3fad9bb609` | 제품 1분 영상 5편: `prod-acid` `prod-salt` `prod-water` `prod-guard` `prod-seed` |
| 11 | `BIOFARMER-HD-11-products-b.zip` | 48,505,200 B (46.26 MiB) | `4d639182b4b7f408a2ee86bc66d34749010c73f3f97c7fb8696159c5963a6b79` | 제품 1분 영상 5편: `prod-root` `prod-growth` `prod-leaf` `prod-heading` `prod-recovery` |
| 12 | `BIOFARMER-HD-12-field-evidence-ko-part1of3.zip` | 45,613,717 B (43.50 MiB) | `975ee395da3a9b8b570f5cd8752cd3c21b646002c661cab800f36c1fa5adec82` | `assets/media/field-evidence-ko.mp4.part1` — 06 현장 실증 다큐 KO **1/3 조각** |
| 13 | `BIOFARMER-HD-13-field-evidence-ko-part2of3.zip` | 45,613,717 B (43.50 MiB) | `c1c0d4f5969aaf5ce5016e69e3a53c5e56887cd28406cd29947edc65aa7b7ef7` | `assets/media/field-evidence-ko.mp4.part2` — 06 현장 실증 다큐 KO **2/3 조각** |
| 14 | `BIOFARMER-HD-14-field-evidence-ko-part3of3.zip` | 45,613,715 B (43.50 MiB) | `a655563ec7fdd1fa10d303239e016dbc37810e8de1ddde418327b9ec3c6698a7` | `assets/media/field-evidence-ko.mp4.part3` — 06 현장 실증 다큐 KO **3/3 조각** |
| 15 | `BIOFARMER-HD-15-field-evidence-en-part1of3.zip` | 46,526,990 B (44.37 MiB) | `7d47dc50b380f26f5dd2fa6a7e90c2874c8b06925c912d2d24c75b6adcb43701` | `assets/media/field-evidence-en.mp4.part1` — 06 현장 실증 다큐 EN **1/3 조각** |
| 16 | `BIOFARMER-HD-16-field-evidence-en-part2of3.zip` | 46,526,990 B (44.37 MiB) | `9bfca5d62d6c88b6b349faf9671ec5ed8878f7aa64edde19d5fa043ee10a5f02` | `assets/media/field-evidence-en.mp4.part2` — 06 현장 실증 다큐 EN **2/3 조각** |
| 17 | `BIOFARMER-HD-17-field-evidence-en-part3of3.zip` | 46,526,989 B (44.37 MiB) | `d62a7d296b27d9df4daaa1f18f7fd049cd675a50c604a73a766acb7144465751` | `assets/media/field-evidence-en.mp4.part3` — 06 현장 실증 다큐 EN **3/3 조각** |

다운로드 직링크 (전부 같은 규칙): `https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.28-HD/<ZIP 파일명>`

### field-evidence 병합 후 결과 (원본 사이트 파일과 동일)

| 병합 결과 파일 | 크기 | SHA256 |
|---|---|---|
| `assets/media/field-evidence-ko.mp4` | 136,840,615 B (130.50 MiB) | `69ca2c32cd8f975dc3750184ff66205eff66003a605348e7ccd74e660cdc0873` |
| `assets/media/field-evidence-en.mp4` | 139,580,435 B (133.11 MiB) | `9acc472022610974679352f31cb759695c7a1867d5a04e2cb34d43f380be58e2` |

조각 SHA256: ko p1 `9b798f250f794441d20453af78ebf5615fb6133271fb6a22bde45dd249de3330` · p2 `b6d840c94334ab94b406505a62a8db00ef5822b676fe37ec73c8a75ee96096a9` · p3 `f5a170f4b9848975bd2742ac8c2ea19b1fe9ea80a099ef032b9f25ae52ce0dbd` / en p1 `9bb1dbaf623cc84f0925e499522c27c5d983f21d3bf0c4940f7866b6e10dfb53` · p2 `7531311f7736ef7c39786f66928bc8e2b6f5c028d71a8fb7b2ffbedd6a7f9c84` · p3 `1ef5fbf7f6d4fc0bacb7b638e62adf62574903f42dad60c8503d3ec642f3eaa6`

### 압축을 풀면 생기는 구조 (`/www` 기준)

```
/www/
  index.html                                  ← 01 ZIP
  robots.txt · sitemap.xml · README.md · HD-검증기록-2026-12-28.md
  MERGE-field-evidence.bat · merge-field-evidence.sh
  assets/css·js·img·media/subs                ← 01 ZIP
  assets/media/*.mp4                          ← 02~11 ZIP
  assets/media/products/prod-*.mp4            ← 10·11 ZIP
  assets/media/field-evidence-ko.mp4.part1~3 ← 12~14 ZIP → bat 실행 후 field-evidence-ko.mp4
  assets/media/field-evidence-en.mp4.part1~3 ← 15~17 ZIP → bat 실행 후 field-evidence-en.mp4
```

## 이전 릴리즈 (백업 — 그대로 보존)

- **v2026.12.27** (720p 경량본 6 ZIP · 263.7 MiB): https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.27 — 롤백용으로 손대지 않았습니다.

