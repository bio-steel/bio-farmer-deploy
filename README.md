# BIOFARMER Global Website (https://bio-farmer.kr) — Deployment Releases

BIOFARMER 글로벌 홈페이지(https://bio-farmer.kr)의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 2단계면 끝)

1. 아래 **v2026.12.28-HD ZIP 17개를 모두** 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다. (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀려서 겹치는 폴더 없이 `/www`가 곧바로 사이트 루트가 됩니다.)
2. `/www` 안의 **`MERGE-field-evidence.bat`을 더블클릭**(Windows) 한 번 → field-evidence 영상 2편(각 3조각)이 원본 mp4로 합쳐지고 SHA256 확인까지 표시됩니다. (Mac/Linux는 `sh merge-field-evidence.sh`)

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 이며 분할 조각(.z01/.part1)이 아닙니다. `field-evidence-ko/en.mp4`만 업로드 한도(64 MiB) 때문에 3조각(`.mp4.part1~3`)으로 나뉘어 있고, `MERGE-field-evidence.bat`이 `copy /b`로 바이트 그대로 복원합니다.
> 병합 후 조각 6개(`assets/media/field-evidence-*.mp4.part1~3`)는 지워도 됩니다(배치 파일이 Y/N로 물어봅니다).

## 릴리즈 v2026.12.28-HD (2026-12-28 최종 갱신 13:30) — 전체 22편 1920×1080 웹 HD

- Release 페이지: https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.28-HD
- ZIP 17개 합계: **830,916,641 B (792.4 MiB)** / 압축 해제 후 사이트 **793.1 MiB** (MP4 22편 778.1 MiB + 이미지·CSS·JS·자막 15.0 MiB)
- 최종 갱신 내용: ① **06 현장 실증 다큐 v3** (KO 5:52.57 · EN 5:58.63 — 10:50 풀HD 원본의 위쪽 건강한 배추밭 + 수확 배추 자르기·시식 장면, “현장의 결과는 분명했습니다.”) ② **2] 기업홍보영상 4개 국어 `현장 기록` 패널을 10:50 풀HD 원본의 위쪽 건강한(우리 처리구) 배추밭(2.0~8.6초, 198f)으로 최종 교체** — 오디오·자막·타이밍·길이 100% 동일(오디오 스트림 MD5 일치), 옛 아래쪽 노란 밭 클립 0프레임 ③ HD-01 · HD-03~06 · HD-12~17 · MERGE 스크립트만 변경(HD-02·07·08·09·10·11은 동일 SHA256).
- 이전 갱신(오전): 전체 22편 720p 경량본 → **1920×1080 웹 HD** 재인코딩(마스터에서, 업스케일 없음 · H.264 High 30fps · AAC 128k 48kHz · `+faststart`) · 병든 밭 클립 제거 · `field-evidence-ko/en` CRF 20 · maxrate 4000k.
- `(주)보현 철학선언문 v2`는 별도 찬조 영상으로 분리 유지 — 이 릴리즈에 포함하지 않았습니다.

| # | ZIP 파일 | 크기 | SHA256 | 들어 있는 내용 |
|---|---|---|---|---|
| 01 | `BIOFARMER-HD-01-site-and-images.zip` | 15,037,489 B (14.34 MiB) | `4c1e79e4428c928c66caedd7349028b9e4191c019553e39769351f7905972f99` | `index.html`, `robots.txt`, `sitemap.xml`, `README.md`, `HD-검증기록-2026-12-28.md`, `MERGE-field-evidence.bat`, `merge-field-evidence.sh`, `assets/css·js·img`, `assets/media/subs` — **비영상 118개** (06 v3 자막·포스터·최신 문서 반영) |
| 02 | `BIOFARMER-HD-02-prologue-ko-en.zip` | 49,222,238 B (46.94 MiB) | `2d5d2a9b5a8d26cc4ba52c4b08be196e3653dc3ccd9217263ac1ce3a84e7dba1` | `prologue-crisis.mp4`(1:47) · `prologue-crisis-en.mp4`(1:46) — 홍보관 1] 0편 KO·EN |
| 03 | `BIOFARMER-HD-03-promo-ko.zip` | 41,700,732 B (39.77 MiB) | `1f284c4b652567afca60dcebbfcb057618363d4ec42a98e98b5b9c494eda30dc` | `promo-v3_2_1-ko.mp4`(4:12) — 홍보관 2] 기업홍보영상 KO (위쪽 건강한 배추밭 클립 2.0~8.6초) |
| 04 | `BIOFARMER-HD-04-promo-en.zip` | 55,478,411 B (52.91 MiB) | `6802d3a7ac47cfbb773ffbfc3b48b49934449892b68bb1dcb26bf357a859dd21` | `promo-v3_2-en.mp4`(4:32) — 2] EN (위쪽 건강한 배추밭 클립) |
| 05 | `BIOFARMER-HD-05-promo-es.zip` | 58,596,583 B (55.88 MiB) | `739462032b088da7596beee036647909b616cc66df0c1e74e5d49251848d4b15` | `promo-v3_2-es.mp4`(4:44) — 2] ES (위쪽 건강한 배추밭 클립) |
| 06 | `BIOFARMER-HD-06-promo-zh.zip` | 50,734,381 B (48.38 MiB) | `bf14821b9d4300e48401d67449f5459fb139aa3cb4eb95c65664d95541c3c745` | `promo-v3_2-zh.mp4`(4:07) — 2] ZH (위쪽 건강한 배추밭 클립) |
| 07 | `BIOFARMER-HD-07-field-guide-ko.zip` | 57,432,237 B (54.77 MiB) | `157974f17853fee25ca6b010b2bf7d9dbea131359d8fa34bbb9f6ee0b39608c1` | `field-guide-v2.mp4`(5:12) — 홍보관 3] 실무가이드 v3 KO |
| 08 | `BIOFARMER-HD-08-field-guide-en.zip` | 64,254,292 B (61.28 MiB) | `96d51bb68775f17424af25cfae7eb3c06e4959d7b0e389e02e46e3b7d0e97d1d` | `field-guide-en.mp4`(5:25) — 홍보관 3] 실무가이드 v3 EN |
| 09 | `BIOFARMER-HD-09-philosophy-ko-en.zip` | 60,100,191 B (57.32 MiB) | `7566b70b7b6de98b582a559e276bb60edd42786237043043a0035d51aa051af1` | `philosophy-ko.mp4`(2:12) · `philosophy-en.mp4`(2:12) — 03 철학·기술 매니페스토 KO·EN |
| 10 | `BIOFARMER-HD-10-products-a.zip` | 47,381,574 B (45.19 MiB) | `200507b4fdda591eba4f32980a87f8eac0138d787176aa85fffa9c3fad9bb609` | 제품 1분 영상 5편: `prod-acid` `prod-salt` `prod-water` `prod-guard` `prod-seed` |
| 11 | `BIOFARMER-HD-11-products-b.zip` | 48,505,200 B (46.26 MiB) | `4d639182b4b7f408a2ee86bc66d34749010c73f3f97c7fb8696159c5963a6b79` | 제품 1분 영상 5편: `prod-root` `prod-growth` `prod-leaf` `prod-heading` `prod-recovery` |
| 12 | `BIOFARMER-HD-12-field-evidence-ko-part1of3.zip` | 46,490,411 B (44.34 MiB) | `13d9c612386c26da1543830c91f791fcba57d9750b3966808a00655bb3577069` | `assets/media/field-evidence-ko.mp4.part1` — 06 현장 실증 다큐 v3 KO (5:52) **1/3 조각** |
| 13 | `BIOFARMER-HD-13-field-evidence-ko-part2of3.zip` | 46,490,411 B (44.34 MiB) | `bf9b5410c7c6cfc154f4dcde8be77da064d060ba766a2f187832e8fe4e40625e` | `assets/media/field-evidence-ko.mp4.part2` — 06 현장 실증 다큐 v3 KO **2/3 조각** |
| 14 | `BIOFARMER-HD-14-field-evidence-ko-part3of3.zip` | 46,490,409 B (44.34 MiB) | `198c8a65ab119babaf898823cad078d3da7cbb4b8f60f153ea31dfaaba14a5c4` | `assets/media/field-evidence-ko.mp4.part3` — 06 현장 실증 다큐 v3 KO **3/3 조각** |
| 15 | `BIOFARMER-HD-15-field-evidence-en-part1of3.zip` | 47,667,361 B (45.46 MiB) | `d43c7802e1962100c00e551224b4062b289c09854d2514222e40c025786332a2` | `assets/media/field-evidence-en.mp4.part1` — 06 현장 실증 다큐 v3 EN (5:58) **1/3 조각** |
| 16 | `BIOFARMER-HD-16-field-evidence-en-part2of3.zip` | 47,667,361 B (45.46 MiB) | `a2d9969394e2a3136fa6a4eaffc1f3c57b313311f063b76603d9ae546c23fad8` | `assets/media/field-evidence-en.mp4.part2` — 06 현장 실증 다큐 v3 EN **2/3 조각** |
| 17 | `BIOFARMER-HD-17-field-evidence-en-part3of3.zip` | 47,667,360 B (45.46 MiB) | `40b3b6a6df0068ed43591cd1aaedcfb6e64d4a19c6b8f32d9c21942d20c17a40` | `assets/media/field-evidence-en.mp4.part3` — 06 현장 실증 다큐 v3 EN **3/3 조각** |

다운로드 직링크 (전부 같은 규칙): `https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.28-HD/<ZIP 파일명>`

### field-evidence 병합 후 결과 (원본 사이트 파일과 동일)

| 병합 결과 파일 | 크기 | SHA256 |
|---|---|---|
| `assets/media/field-evidence-ko.mp4` | 139,470,697 B (133.01 MiB) | `65571c2cbc6fc2d5415359a744b86adc39b1ed27343950f6173dab0f317404e1` |
| `assets/media/field-evidence-en.mp4` | 143,001,548 B (136.38 MiB) | `c79f9fec790054b71479bf40a0d58a3c43e8a0b3a0662e6f3e06f76b99cdb8e8` |

조각 SHA256: ko p1 `b596c84b4e5241ee8507fe8436c410050d4a92a53bdaf5229e5d94740baacd80` · p2 `70194251dee1598ce642b323f7fc6c4356c1dcde5470f48bd29e0698b23b714f` · p3 `213059e05224bb6c69b973af616515de13b8b114e0b2818af1ad374f7aa1ca23` / en p1 `bd83efe6dc89025406bc2c63814ca82eaf513e86d5f2950875be7e42ca7ab913` · p2 `49de349c746cd8f2814bc3d6c51f2e238a3aeeae49a495eb68bbe1deef1944ea` · p3 `48820678b022732ba417184b05d373a678fef4e38c0da8e8a32c0261dcce2ffb`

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
