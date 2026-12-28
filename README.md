# BIOFARMER Global Website (https://bio-farmer.kr) — Deployment Releases

BIOFARMER 글로벌 홈페이지(https://bio-farmer.kr)의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 2단계면 끝)

1. 아래 **v2026.12.28-HD ZIP **19개**를 모두** 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다. (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀려서 겹치는 폴더 없이 `/www`가 곧바로 사이트 루트가 됩니다.)
2. `/www` 안의 **`MERGE-field-evidence.bat` · `MERGE-agri-truth.bat` 두 파일을 각각 더블클릭**(Windows) → `field-evidence-ko/en.mp4`(각 3조각)와 `agri-truth-docu.mp4`(2조각)가 원본 mp4로 합쳐지고 SHA256 확인까지 표시됩니다. (Mac/Linux는 `sh merge-field-evidence.sh` · `sh merge-agri-truth.sh`)

> 각 ZIP은 **단독으로 압축이 풀리는 정상 .zip** 이며 분할 조각(.z01/.part1)이 아닙니다. 업로드 한도(64 MiB) 때문에 `field-evidence-ko/en.mp4`는 3조각(`.mp4.part1~3`), `agri-truth-docu.mp4`는 2조각(`.mp4.part1~2`)으로 나뉘어 있고, `MERGE-field-evidence.bat` · `MERGE-agri-truth.bat`이 `copy /b`로 바이트 그대로 복원합니다.
> 병합 후 조각들(`assets/media/field-evidence-*.mp4.part1~3` 6개 · `assets/media/agri-truth-docu.mp4.part1~2` 2개)은 지워도 됩니다(배치 파일이 Y/N로 물어봅니다).
> **SEO 소유확인 파일 3종**은 HD-01 ZIP 루트에 들어 있어 `/www` 루트에 그대로 풀립니다 — `https://bio-farmer.kr/googlea01f797052bb2440.html` · `/BingSiteAuth.xml` · `/f65d46d4b3372d5f11ca562e2e2128c4.txt`.

## 릴리즈 v2026.12.28-HD (2026-12-28 최종 갱신 20:00 · v3.3) — 전체 23편 1920×1080 웹 HD

- Release 페이지: https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.28-HD
- ZIP 19개 합계: **947,875,845 B (904.0 MiB)** / 압축 해제 후 사이트 약 **904.6 MiB** (MP4 23편 887.0 MiB + 이미지·CSS·JS·자막 등 약 18 MiB)
- 최종 갱신 내용(20:00 · v3.3): **01 홍보관 2] 탐사 보고서 「땅이 굶고 있다」 신규 삽입 — 홍보관 4편 체제** (1] 글로벌 기후재난과 식량위기 → **2] 탐사 보고서 「땅이 굶고 있다」 (4:30 · KO · 100% 공식 통계)** → 3] 바이오파머는 가용화기술이다 → 4] 바이오파머 실무가이드). 선택 카드 **2×2 그리드** · 문구 “핵심 영상 4편” · `VideoObject` **23개** · 탐사 보고서 웹 HD **79,512,659 B (75.83 MiB) · 1920×1080 · 8,097f · bt709 · SSIM Y 0.9837** · **신규 ZIP HD-18~19**(agri-truth 2조각) + `MERGE-agri-truth.bat/sh` + **HD-01 재포장**(134파일) — HD-02~17은 내용·SHA256 그대로. 상세는 아래 표·릴리즈 노트.
- 최종 갱신 내용(19:30 · v3.2): **06 현장 실증 다큐 v3.2** — 새 사진 10장으로 **장산 배추 미처리구(반쪽 시들음병) vs 바이오파머 처리군** 대조 구간(+33.5초) · **“현장의 결과는 분명했습니다.”** 결론 카드 · 새 내레이션 5문장 · **KO 6:26.07(11,582f) / EN 6:35.83(11,875f)** · HD 2편 **bt709** 태그 명시 · **`06 현장 실증` 장산 배추밭 카드에 좌우 대조 블록 `#jangsan-compare`**(미처리구 사진 4장 vs 처리군 사진 4장 · 45% vs 90% 이상 · `VS`) · **SEO 소유확인 3종 사이트 루트 내장** · `sitemap.xml` lastmod **2026-12-28** · **재포장 ZIP: HD-01 · HD-12~17** (HD-02~11은 내용 동일 · SHA256 동일).
- 이전 갱신(15:20 · v3.1): 06 현장 실증 다큐 v3.1 — 저울 단위 kg 통일(4.5 kg대 · 4.04 kg) + TELTRON 계측 영상 → 결구 단면(ev-head).
- 이전 갱신(13:30 · v3): ① 06 현장 실증 다큐 v3 (10:50 풀HD 원본의 위쪽 건강한 배추밭 + 수확 배추 자르기·시식 장면, “현장의 결과는 분명했습니다.”) ② (현재 3]) 기업홍보영상 4개 국어 `현장 기록` 패널을 위쪽 건강한(우리 처리구) 배추밭(2.0~8.6초, 198f)으로 교체.
- 이전 갱신(오전): 전체 22편 720p 경량본 → **1920×1080 웹 HD** 재인코딩(마스터에서, 업스케일 없음 · H.264 High 30fps · AAC 128k 48kHz · `+faststart`) · 병든 밭 클립 제거 · `field-evidence-ko/en` CRF 20 · maxrate 4000k.
- `(주)보현 철학선언문 v2`는 별도 찬조 영상으로 분리 유지 — 이 릴리즈에 포함하지 않았습니다.

| # | ZIP 파일 | 크기 | SHA256 | 들어 있는 내용 |
|---|---|---|---|---|
| 01 | `BIOFARMER-HD-01-site-and-images.zip` | 17,732,987 B (16.91 MiB) | `d6630fb4941b6805d72f1a3df77a2057355d040ff4ef373d45b82aa80f950e0d` | `index.html`, `robots.txt`, `sitemap.xml`, `README.md`, `HD-검증기록-2026-12-28.md`, **SEO 소유확인 3종**(`googlea01f797052bb2440.html`·`BingSiteAuth.xml`·`f65d46d4b3372d5f11ca562e2e2128c4.txt`), `MERGE-field-evidence.bat`·`merge-field-evidence.sh`·`MERGE-agri-truth.bat`·`merge-agri-truth.sh`, `assets/css·js·img`(신규 `poster-agri-truth-docu.jpg`), `assets/media/subs`(신규 `agri-truth-docu.ko.srt/.vtt`) — **비영상 134개** (홍보관 4편 · 탐사 보고서 4:30 · VideoObject 23) |
| 02 | `BIOFARMER-HD-02-prologue-ko-en.zip` | 49,222,238 B (46.94 MiB) | `2d5d2a9b5a8d26cc4ba52c4b08be196e3653dc3ccd9217263ac1ce3a84e7dba1` | `prologue-crisis.mp4`(1:47) · `prologue-crisis-en.mp4`(1:46) — 홍보관 1] 0편 KO·EN |
| 03 | `BIOFARMER-HD-03-promo-ko.zip` | 41,700,732 B (39.77 MiB) | `1f284c4b652567afca60dcebbfcb057618363d4ec42a98e98b5b9c494eda30dc` | `promo-v3_2_1-ko.mp4`(4:12) — 홍보관 3] 기업홍보영상 KO (위쪽 건강한 배추밭 클립 2.0~8.6초) |
| 04 | `BIOFARMER-HD-04-promo-en.zip` | 55,478,411 B (52.91 MiB) | `6802d3a7ac47cfbb773ffbfc3b48b49934449892b68bb1dcb26bf357a859dd21` | `promo-v3_2-en.mp4`(4:32) — 3] EN (위쪽 건강한 배추밭 클립) |
| 05 | `BIOFARMER-HD-05-promo-es.zip` | 58,596,583 B (55.88 MiB) | `739462032b088da7596beee036647909b616cc66df0c1e74e5d49251848d4b15` | `promo-v3_2-es.mp4`(4:44) — 3] ES (위쪽 건강한 배추밭 클립) |
| 06 | `BIOFARMER-HD-06-promo-zh.zip` | 50,734,381 B (48.38 MiB) | `bf14821b9d4300e48401d67449f5459fb139aa3cb4eb95c65664d95541c3c745` | `promo-v3_2-zh.mp4`(4:07) — 3] ZH (위쪽 건강한 배추밭 클립) |
| 07 | `BIOFARMER-HD-07-field-guide-ko.zip` | 57,432,237 B (54.77 MiB) | `157974f17853fee25ca6b010b2bf7d9dbea131359d8fa34bbb9f6ee0b39608c1` | `field-guide-v2.mp4`(5:12) — 홍보관 4] 실무가이드 v3 KO |
| 08 | `BIOFARMER-HD-08-field-guide-en.zip` | 64,254,292 B (61.28 MiB) | `96d51bb68775f17424af25cfae7eb3c06e4959d7b0e389e02e46e3b7d0e97d1d` | `field-guide-en.mp4`(5:25) — 홍보관 4] 실무가이드 v3 EN |
| 09 | `BIOFARMER-HD-09-philosophy-ko-en.zip` | 60,100,191 B (57.32 MiB) | `7566b70b7b6de98b582a559e276bb60edd42786237043043a0035d51aa051af1` | `philosophy-ko.mp4`(2:12) · `philosophy-en.mp4`(2:12) — 03 철학·기술 매니페스토 KO·EN |
| 10 | `BIOFARMER-HD-10-products-a.zip` | 47,381,574 B (45.19 MiB) | `200507b4fdda591eba4f32980a87f8eac0138d787176aa85fffa9c3fad9bb609` | 제품 1분 영상 5편: `prod-acid` `prod-salt` `prod-water` `prod-guard` `prod-seed` |
| 11 | `BIOFARMER-HD-11-products-b.zip` | 48,505,200 B (46.26 MiB) | `4d639182b4b7f408a2ee86bc66d34749010c73f3f97c7fb8696159c5963a6b79` | 제품 1분 영상 5편: `prod-root` `prod-growth` `prod-leaf` `prod-heading` `prod-recovery` |
| 12 | `BIOFARMER-HD-12-field-evidence-ko-part1of3.zip` | 51,996,646 B (49.59 MiB) | `8a433b02a289fad3c333ef898b7b0215a4055748a38da4c489bb6bd86382f8b9` | `assets/media/field-evidence-ko.mp4.part1` — 06 현장 실증 다큐 v3.2 KO (6:26) **1/3 조각** |
| 13 | `BIOFARMER-HD-13-field-evidence-ko-part2of3.zip` | 51,996,646 B (49.59 MiB) | `f2a39fbeef8d7464a1f498e2afddd106934636c7ce8a4dff4f385fd4e7ac8b69` | `assets/media/field-evidence-ko.mp4.part2` — 06 현장 실증 다큐 v3.2 KO **2/3 조각** |
| 14 | `BIOFARMER-HD-14-field-evidence-ko-part3of3.zip` | 51,996,646 B (49.59 MiB) | `0d05495496083e91c4aad7c04be2032c5f630969a683e18da685132c185caf90` | `assets/media/field-evidence-ko.mp4.part3` — 06 현장 실증 다큐 v3.2 KO **3/3 조각** |
| 15 | `BIOFARMER-HD-15-field-evidence-en-part1of3.zip` | 53,744,692 B (51.25 MiB) | `c8218786f961ca2838657dd43387b16a18b28ec6513fe0fc82aeff78c3140fdc` | `assets/media/field-evidence-en.mp4.part1` — 06 현장 실증 다큐 v3.2 EN (6:35) **1/3 조각** |
| 16 | `BIOFARMER-HD-16-field-evidence-en-part2of3.zip` | 53,744,692 B (51.25 MiB) | `d6e7b5dddc680e978a602469cdd7f35659c840eeeb179eb550346316298f6a0b` | `assets/media/field-evidence-en.mp4.part2` — 06 현장 실증 다큐 v3.2 EN **2/3 조각** |
| 17 | `BIOFARMER-HD-17-field-evidence-en-part3of3.zip` | 53,744,690 B (51.25 MiB) | `feb1174b087bf4b5ac3741a12829f96282848a2c1afe25390a25d29c128bf6c9` | `assets/media/field-evidence-en.mp4.part3` — 06 현장 실증 다큐 v3.2 EN **3/3 조각** |
| 18 | `BIOFARMER-HD-18-agri-truth-part1of2.zip` | 39,756,504 B (37.91 MiB) | `8020705005494899e9987e1c117d6730e17e5609af1199f61463120f83ab4291` | `assets/media/agri-truth-docu.mp4.part1` — **01 홍보관 2] 탐사 보고서 「땅이 굶고 있다」 (4:30 · KO)** **1/2 조각** |
| 19 | `BIOFARMER-HD-19-agri-truth-part2of2.zip` | 39,756,503 B (37.91 MiB) | `2bf9e3ee19f9535477a7474e224547429e6001fd890c88183cf7ba0c974ce5e9` | `assets/media/agri-truth-docu.mp4.part2` — **01 홍보관 2] 탐사 보고서 「땅이 굶고 있다」** **2/2 조각** |

다운로드 직링크 (전부 같은 규칙): `https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.28-HD/<ZIP 파일명>`

### field-evidence 병합 후 결과 (원본 사이트 파일과 동일)

| 병합 결과 파일 | 크기 | SHA256 |
|---|---|---|
| `assets/media/field-evidence-ko.mp4` | 155,989,404 B (148.76 MiB) | `73ba0cc2eafb8b95225c5282e084c01cfdf6b29fdbd104cae7773722efa604e2` |
| `assets/media/field-evidence-en.mp4` | 161,233,540 B (153.76 MiB) | `fdab0213811aa75ae7742876e3f7695beba0476153908956fed9ccabc9551418` |

조각 SHA256: ko p1 `323706291709c92f4ce49f71818e2bf77589c1bc5369c8fa1b7310cca37fe934` · p2 `bdf6b3494313ec8317d6abf15d8b9e7e2d40dc6c1cdbfeb10838b33520b2130d` · p3 `6d7ecd2fb09ed30c141447e837a5dc07a9bf4faaac2751d19c3246978bcf1be6` / en p1 `40c7eb211113e0f0c36cf8edd5caef60c08cef82d015a8819b2062f6b99ea8b9` · p2 `e579405ccb7d4e35d156a108d9f6f5ad6e0f12d1f8305952c9678a66485ec469` · p3 `4425812644046d2cf2640aa16c170ad1e4481afcfaf05ac9069355f304977514`

### agri-truth-docu 병합 후 결과 (원본 사이트 파일과 동일)

| 병합 결과 파일 | 크기 | SHA256 |
|---|---|---|
| `assets/media/agri-truth-docu.mp4` | 79,512,659 B (75.83 MiB) | `c4d7a764d98a783b178a1ee5c9f05ef2cd2193fc50366fb683e20cd21f80761b` |

조각 SHA256: p1 `7ec8023d8a26a900ce30218dc7f71f6209343d93889b3b44afe89fcc6e635ae3` · p2 `015a2fa50c8eb42dc5c655668aad62f9fa2d2cfda1af5ad681d5e9eaab1ab723`

### 압축을 풀면 생기는 구조 (`/www` 기준)

```
/www/
  index.html                                  ← 01 ZIP
  robots.txt · sitemap.xml · README.md · HD-검증기록-2026-12-28.md
  googlea01f797052bb2440.html                 ← Google Search Console 소유확인 (01 ZIP)
  BingSiteAuth.xml                            ← Bing Webmaster 소유확인 (01 ZIP)
  f65d46d4b3372d5f11ca562e2e2128c4.txt        ← IndexNow 키 (01 ZIP)
  MERGE-field-evidence.bat · merge-field-evidence.sh · MERGE-agri-truth.bat · merge-agri-truth.sh
  assets/css·js·img·media/subs                ← 01 ZIP
  assets/media/*.mp4                          ← 02~11 ZIP
  assets/media/products/prod-*.mp4            ← 10·11 ZIP
  assets/media/field-evidence-ko.mp4.part1~3 ← 12~14 ZIP → bat 실행 후 field-evidence-ko.mp4
  assets/media/field-evidence-en.mp4.part1~3 ← 15~17 ZIP → bat 실행 후 field-evidence-en.mp4
  assets/media/agri-truth-docu.mp4.part1~2 ← 18~19 ZIP → MERGE-agri-truth 실행 후 agri-truth-docu.mp4
```

## 이전 릴리즈 (백업 — 그대로 보존)

- **v2026.12.27** (720p 경량본 6 ZIP · 263.7 MiB): https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.27 — 롤백용으로 손대지 않았습니다.
