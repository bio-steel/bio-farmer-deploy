# BIOFARMER Global Website (https://bio-farmer.kr) — Deployment Releases

BIOFARMER 글로벌 홈페이지(https://bio-farmer.kr)의 배포용 완본 파일을 GitHub Release로 제공합니다.
사이트 소스 파일은 저장소 Git 트리에 두지 않고, 각 버전의 Release ZIP 자산으로만 배포합니다.

## 다운로드 방법 (김도원 과장님용 — 1단계면 끝 · MERGE 없음)

1. 아래 **v2026.12.28-720p ZIP 14개**를 모두 내려받아 **`/www` 폴더 안에 그대로 압축 해제**합니다. (각 ZIP은 사이트 루트 기준 상대 경로 — `index.html`, `assets/…` — 로 풀려서 겹치는 폴더 없이 `/www`가 곧바로 사이트 루트가 됩니다.)
2. **끝!** — 조각 분할 파일도, `MERGE-*.bat` 배치 파일도 **없습니다**. 압축 해제만 하면 바로 완료됩니다.

> - 모든 영상이 **단일 MP4 · 최대 49.68 MiB** — 23편 전부 50 MiB 이하라 합치기 작업이 필요 없습니다.
> - **2026-12-30 갱신**: 이미 12-29 이전 버전을 올리셨다면 **`ZIP-01` · `ZIP-12` · `ZIP-13` 3개만** 새로 받아 덮어쓰면 됩니다(`ZIP-02~11` · `ZIP-14`는 바이트 그대로 — SHA256 동일). 새로 배포하면 14개 전부를 `/www`에 풀면 됩니다.
> - **SEO 소유확인 파일 3종**은 01 ZIP 루트에 들어 있어 `/www` 루트에 그대로 풀립니다 — `https://bio-farmer.kr/googlea01f797052bb2440.html` · `/BingSiteAuth.xml` · `/f65d46d4b3372d5f11ca562e2e2128c4.txt`.
> - 1080p HD 판(904 MiB · 19 ZIP · MERGE 2개)은 백업 릴리즈 **`v2026.12.28-HD`** 에 그대로 보존되어 있습니다(손대지 않음).

## 2026-12-30 갱신 — 새 공식 병기형 `BIOFARMER®` 로고 전체 적용 + `field-evidence` KO/EN 엔딩 로고 교체

- **새 공식 병기형 `BIOFARMER®` 로고**(딥 포레스트 그린 `BIOFARMER®` + 하단 `보현채우미(주) 바이오파머 사업부`, 1895×431 투명 PNG): `assets/img/logo-biofarmer-official.png` **90,203 B** · `logo-biofarmer-official-white.png` **69,818 B**(짙은 초록 푸터용 화이트 녹아웃) — 헤더·푸터·모바일·JSON-LD `Organization.logo`·미니앱. 상위 `보현채우미(주) 환경의 약속 CIRCLE 100%` 공식 CI는 그대로.
- **`04 현장 실증` 대표 다큐 2편 엔딩 흰 카드 로고 교체**: `field-evidence-ko.mp4` 8:01.57 (481.57 s) · **52,026,924 B (49.62 MiB)** / `field-evidence-en.mp4` 8:13.73 (493.73 s) · **52,091,983 B (49.68 MiB)** — 본편 내용·내레이션·오디오(패킷 MD5 비트 단위 동일)·길이·자막 4개 파일·720p 규격은 그대로, 엔딩 구간만 재인코딩(구본 대비 PSNR 40.6~44.5 dB).
- **바뀐 ZIP은 3개**: `ZIP-01`(20,965,196 B · `f69e0e7f…ffc738`) · `ZIP-12`(52,027,090 B · `3a184184…e89f96`) · `ZIP-13`(52,092,149 B · `2b946b9b…78391e6a9`) · `ZIP-02~11` · `ZIP-14` 바이트 동일.
- 검증: 새 로고 Playwright **46/46 PASS**(7뷰포트 × KO/EN + 미니앱 · 콘솔 0 · HTTP 오류 0 · 깨진 이미지 0 · 구 로고 0 · 가로 넘침 0 · 5탭 유지 · `.vp-bar` 23개 겹침 0px) · ZIP 14개 `testzip` OK · GitHub 업로드 후 원격 자산 14/14 SHA256 일치.

## 릴리즈 v2026.12.28-720p (2026-12-28 · ZIP-01·12·13 2026-12-30 새 공식 병기형 로고 갱신) — 전체 23편 1280×720 웹 HD(720p) · 트래픽 −60% · 전 영상 외부 재생 바(안 겹침) · 이중 자막(CC 강제 켜짐) 수정 · 전 영상 포스터 23장 개별 교체(8K 마스터) · 공식 고정 워드마크 로고 BIOFARMER® · 5탭 다이어트 · 제품 공식 통 8편 교체 · 현장 실증 다큐 v4.1(KO 8:01 · EN 8:13)

- Release 페이지: https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.28-720p
- ZIP **14개** 합계: **403,530,491 B (384.84 MiB)** / 압축 해제 후 사이트 **404,230,779 B (385.50 MiB) · 155파일** (MP4 23편 382,561,717 B = 364.84 MiB + 이미지·CSS·JS·자막·문서 21,669,062 B = 20.67 MiB; 그중 포스터 23장 = 5.55 MiB · 8K 마스터 7680×4320에서 1280×720 q84로 내림 · 공식 병기형 로고 PNG 2장 160,021 B)
- 기존 1080p HD(930,138,358 B = 887.05 MiB) 대비 **−56.6%** · 파일별 최대 **52,091,983 B (49.68 MiB · `field-evidence-en.mp4`)** · 23편 전부 ≤ 50 MiB → **조각 분할·MERGE 스크립트 0개**
- **인코딩 사양**(각 1080p 마스터에서 재인코딩 · 업스케일 없음 · 기존 200 kbps 채팅본 아님):
  `libx264 preset slow · CRF 24 · maxrate 1200k · bufsize 2400k · High@L3.1 · yuv420p · g=60 · scale=1280:720:flags=lanczos · bt709 · color_range tv` + `AAC-LC 96k 48kHz 스테레오` + `+faststart`
- **화질**: 마스터(720p 환산) 대비 전체 구간 SSIM **Y 0.9734~0.9914** (field-evidence-ko 0.973561 · field-evidence-en 0.973390 · agri-truth-docu 0.976446) · 1:1 크롭 육안 대조 글씨 선명 확인.
- **내용은 HD 판(v3.3)과 동일**:
  - `01 홍보관` 4편 체제(사용자 확정 순서): **1] 글로벌 기후재난과 식량위기 (KO·EN) → 2] 탐사 보고서 「땅이 굶고 있다」 (4:30 · KO · 100% 공식 통계) → 3] 바이오파머는 가용화기술이다 (KO·EN·ES·ZH) → 4] 바이오파머 실무가이드 (KO·EN)** · 선택 카드 2×2 그리드 · `VideoObject` **23개** · `#jangsan-compare` 8장 대조 · SEO 소유확인 3종 · `sitemap.xml` lastmod **2026-12-28**
  - `06 현장 실증` 다큐 **v4.1** (2026-12-29 6차): KO 8:01.57(14,447f) / EN 8:13.73(14,812f) — v3.2 흐름 뼈대 그대로 + 장산 77일 성장 일지(5/20 첫 답사 → 7/6 정식 → 45·47·49일차 노란병·자가 치유·무름병 세균 측정 → 77일차 수확·시식) · 미처리구 vs 바이오파머 처리군 10장 대조 · 수확률 45%→90% 이상 · 2.8→3.6kg(최고 4.5kg) · 현장 저울 4.04 kg · 계량증명서 4장 4대 실중량 합계 31,530 kg(31.53톤)
  - (2026-12-28 기준) `index.html`·CSS·JS·이미지·자막·**SEO 소유확인 3종**·`sitemap.xml`(lastmod 2026-12-28)은 HD 판과 **바이트 동일**이었고, 바뀐 것은 MP4 23편과 문서뿐이었습니다. → **2026-12-29 갱신에서 `index.html`·`assets/css/style.css`·`assets/js/app.js` 만 외부 재생 바용으로 다시 바뀌었습니다**(이미지·자막·SEO 3종·sitemap·robots·MP4·ZIP-02~14 는 그대로).
- **2026-12-29 갱신 — ZIP-01 한 개만 재포장·재업로드(`--clobber`)**: 전 영상 **「안 겹치는」 외부 재생 바** 적용 — 크롬·엣지 네이티브 `<video controls>` 오버레이(하단 ~48px, 자막·하단 문구를 가리던 회색 바)를 없애고, 영상은 `.vp-stage`(`object-fit:contain` · 16:9) · 재생 바는 영상 **바로 아래** 별도 행 `.vp-bar`(재생/일시정지 · 경과/전체 시간 · 시킹 · 음소거 · CC · 전체화면)로 23편 전부 교체했습니다. 전체화면은 `.vp` 전체를 감쌉니다. 바뀐 파일은 `index.html`·`assets/css/style.css`·`assets/js/app.js`·`README.md`·`720p-검증기록-2026-12-28.md` 뿐이며 **MP4 23편 MD5 23/23 동일(재인코딩 0)** · **ZIP-02~14 SHA256 그대로** 입니다.
- **2026-12-29 2차 갱신(ZIP-01 한 개만 `--clobber`, 02~14 그대로) — 이중 자막(CC 강제 켜짐) 수정**: `initVideoPlayers()` 가 WebVTT `<track>` 이 있는 영상에 `ccTrack.mode="showing"` 을 강제로 걸어, 영상에 이미 새겨진(번인) 자막 위에 WebVTT 자막이 겹쳐 두 줄로 보이던 문제를 고쳤습니다(사용자 신고: 「파머·스틸 홈피 영상 모두 체크 자막이 하나만 나와야지」). 이제 `.vtt` 캡션은 **한 번에 한 트랙만** 표시되고, **기본값은 OFF**(번인 자막이 있는 23편 전부 `aria-pressed="false"` · CC 버튼 「자막 켜기」)이며 `<track default>` / `data-cc-default="on"` 인 영상만 기본 ON 입니다. 23편 모두 ffmpeg 프레임 확인 결과 번인 자막이 있어 **CC 기본 OFF 23/23**. 바뀐 파일은 `index.html`(CC 버튼 23개 aria 속성) · `assets/js/app.js` · `README.md` 뿐 — **MP4 23편 MD5 23/23 동일 · ZIP-02~14 SHA256 그대로**. Playwright 실측: 23편 자막 중간 시킹 재생 시 `textTracks` 23/23 `disabled`·activeCues 0 → 번인 자막 1줄만(사용자 캡처와 같은 3:12 / 4:29 포함) · CC 클릭 1트랙 OFF↔ON / 2트랙 ko→en→off(동시 표시 0회) · `.vp-bar` 겹침 0px · 네이티브 controls 0 · 콘솔·페이지 오류 0. 미니앱 `967d62a0-aabf-46c6-8ae8-eccbf395755f` 갱신 완료.
- **2026-12-29 3차 갱신(ZIP-01 한 개만 `--clobber`, 02~14 그대로) — 전 영상 스타트 배경(포스터) 23장 개별 교체**: 사용자 신고 「영상 스타트 배경화면이 ... 너무 써서 많이 보니깐 본거 또보는 느낌이야 · 영상 스타트 배경화면을 각각 내용에 맞게 다르게 만들어줘」. 23편 중 18편이 「어두운 초록·검정 + 큰 글씨 타이틀 카드」라 서로 비슷했던 것을, **영상마다 내용에 맞는 글자·로고·배지 없는 16:9 실사 포스터**로 전부 교체했습니다(8K 마스터 7680×4320 → 웹용 1280×720 JPEG q84 · 파일명 그대로 `assets/img/poster-*.jpg` 23장). 06 현장 실증 2장만은 실제 장산 배추밭 사진(KO `cmp-jangsan-treated-sky.jpg` 처리구 · EN `cmp-jangsan-untreated-people.jpg` 미처리구 16:9 크롭)입니다. 바뀐 파일은 **포스터 23장 · `README.md` 뿐** — `index.html`·CSS·JS·MP4 23편·자막·SEO 3종·sitemap·robots **바이트 동일** · **ZIP-02~14 SHA256 그대로**(포스터 중복 MD5 0 · 1280×720 23/23 · Playwright 7탭 이미지 깨짐 0 · 포스터 23/23 디코드 · 콘솔/페이지 오류 0 → `work/poster-audit-2026-12-29/poster-qa-report.json`). 전/후 콘택트 시트 `bf_posters_before.jpg` · `bf_posters_after.jpg`.
- **2026-12-29 4차 갱신(ZIP-01 한 개만 `--clobber`, 02~14 그대로) — 공식 고정 워드마크 로고 `BIOFARMER®`(딥 포레스트 그린 #015A3C) 반영**: 사용자가 2026-12-29 「파머도」와 함께 공식 로고 이미지(`KakaoTalk_20261229_171247940-…jpg`)를 영구 고정. 헤더의 `바이오·파머`/`BiO·FARMER` 로고 2장(KO/EN) → **공식 `BIOFARMER®` 워드마크 1장**(투명 PNG 1454×211 · `assets/img/logo-biofarmer-official.png`) · 짙은 초록 푸터의 흰색 로고 2장 → **흰색 녹아웃 1장**(`assets/img/logo-biofarmer-official-white.png`) · JSON-LD `Organization.logo` → `https://bio-farmer.kr/assets/img/logo-biofarmer-official.png`. 상위 본사 `보현채우미(주)` CI(`logo-bohyun-light.png`)는 그대로. 바뀐 파일은 `index.html` · 신규 로고 2장 · `README.md` 뿐이며 **CSS·JS·자막·이미지·MP4 23편 바이트 동일 · ZIP-02~14 SHA256 그대로**(Playwright 1440×900·390×844·KO/EN: 넘침 0 · 로고 정상 로드 · 콘솔/페이지 오류 0 · 이미지 깨짐 0 · 너비 스캔 320~1920px 0건 → `work/logo-update-2026-12-29/logo-qa-report.json` · 스크린샷 `work/logo-update-2026-12-29/shots/biofarmer_*`). 미니앱 `967d62a0-aabf-46c6-8ae8-eccbf395755f` 갱신 완료.
- **2026-12-29 5차 갱신(ZIP-01·10·11 만 `--clobber`, 02~09·12~14 그대로) — 5탭 다이어트 + 제품 공식 통 8편 교체**:
  - **5탭 다이어트**(사용자 확정): `01 홍보관`(4편 그대로) · `02 철학·기술` · `03 제품 10종` · `04 현장 실증` · `05 FAQ·문의` — **`개요` 탭 · `정책·경제성` 탭 · `6대 병목 해소 모듈(M1~M6)` 블록 삭제**, 탭 번호 01~05 빈칸 없음. `정책·경제성`의 핵심 한 줄 **`곡물자급률 22.2% · 식량자급률 49.0% (2023)`**(한국농촌경제연구원 자료 인용)만 `02 철학·기술` 상단에 작은 한 줄로 유지(`.statline`). `app.js` 라우터 `TAB_IDS = ['media','science','products','field','contact']`, 옛 앵커 호환(`#overview/{top,hero,vision}` → media · `#policy/{why}` → science · `#solutions` → products · `#projects/{evidence}` → field · `#faq` → contact). `sitemap.xml` lastmod · JSON-LD `dateModified` **2026-12-29**.
  - **제품 1분 영상 8편 공식 통 교체**(Part 1): `prod-acid` `prod-salt` `prod-seed` `prod-root` `prod-growth` `prod-leaf` `prod-heading` `prod-recovery` (ZIP-10: acid·salt·seed 변경 + water·guard 그대로 / ZIP-11: 5편 전부 변경). `prod-water.mp4`·`prod-guard.mp4` 바이트 그대로.
  - **보류(스티어링)**: 현장 실증 **v4**(11:40/11:48) MP4는 사용자 피드백(「맥락이 뚝뚝 끊기는 느낌」)으로 **v4.1 매끄러운 흐름 재제작 전까지 업로드 보류** — **ZIP-12/13 은 v3.2(6:26/6:35) 그대로**, `index.html`의 현장 실증 다큐 메타도 v3.2(6:26/6:35)로 유지. v4 스테이징은 `work/biofarmer/field-evidence-v4-2026-12-29/release_staging/`에 보관. → **2026-12-29 6차 갱신에서 v4.1(KO 8:01 · EN 8:13)로 최종 교체됨.** 04 현장 실증의 다큐 `<track>`/CC 버튼도 기존대로(CC 기본 OFF).
  - Playwright(1440×900 · 390×844 · KO/EN): 5탭 01~05 · 클릭 시 보이는 패널 1개 · 넘침 0 · 영상 23 · `.vp-bar` 23(겹침 0px · 네이티브 controls 0) · `<track>` 25 · CC 버튼 23(기본 ON 0) · 현장 실증 6:26/6:35 재생 시 textTracks `disabled`(번인 1줄) · 피로힘 1분 영상 새 공식 통 영상 0:55 재생 · 깨진 이미지 0 · 콘솔/페이지/HTTP 오류 0 → `work/biofarmer/_5tab-qa-2026-12-29/qa-report.json`.
- **2026-12-29 6차 갱신(ZIP-01·12·13 만 `--clobber`, 02~11·14 그대로) — `06 현장 실증` 다큐 v4.1(KO 8:01 · EN 8:13)**:
  - 사용자가 v4.1 전체 8:01 영상 확인 후 「반영」 승인. **ZIP-12/13**: `field-evidence-ko.mp4` 52,029,208 B (49.62 MiB · 481.57s · 14,447f · 864 kbps · MD5 `cccae1eea8c6880b3d7183bd8f3a399b`) · `field-evidence-en.mp4` 52,109,611 B (49.70 MiB · 493.73s · 14,812f · 844 kbps · MD5 `4ccb3b76960aa947807b1eaeb206aed4`) — 1280×720 High@3.1 · bt709 · AAC-LC 96k · faststart · 단일 파일(≤49.9 MiB).
  - **ZIP-01**: `index.html` 제목 `현장 실증 다큐 (약 8분 1초)` · 언어 버튼 `8:01` / `8:13` · JSON-LD `PT8M2S` / `PT8M14S` · 설명문에 77일 성장 일지·45·47·49일차 세균 측정·미처리 vs 처리군 10장 대조·시식·4.04 kg·계량증명서 4장 4대 실중량 합계 31,530 kg(31.53톤) 보강 · v4.1 자막 4개(62큐) · `README.md` · `720p-검증기록-2026-12-28.md`. **번인 자막이 있으므로 CC 기본 OFF 유지.**
  - Playwright(`work/biofarmer/_v41-qa-2026-12-29/qa_v41.py` → `qa-report.json` · 1440×900 · 390×844 · KO/EN): 5탭 01~05 정상(보이는 패널 1개) · 넘침 0 · 영상 23 · `.vp-bar` 23(겹침 **0.00px** · 네이티브 controls 0) · `<track>` 25 · CC 23(기본 ON 0) · **KO 481.57s / EN 493.73s 재생 로드(1280×720)** · 재생 0:30 `textTracks` `disabled`(번인 자막 1줄) → CC 클릭 1큐 → OFF · 깨진 이미지 0 · 콘솔/페이지/HTTP 오류 0.
  - 미니앱 `967d62a0-aabf-46c6-8ae8-eccbf395755f` 갱신 완료(v4.1 HTML + `field-evidence-ko/en.m4a` 20 kbps 재추출 · 481.57s / 493.73s · 79파일 27.97 MiB).
- **참고**: 김도원 과장님 통화(카페24 저용량 호스팅 트래픽)에 따라 1080p HD → 720p로 낮춘 판입니다. `(주)보현 철학선언문 v2`는 찬조 영상으로 분리 유지(이 릴리즈 비포함).

| # | ZIP 파일 | 크기 | SHA256 | 들어 있는 내용 |
|---|---|---|---|---|
| 01 | `BIOFARMER-720p-01-site-and-images.zip` | **20,965,196 B (19.99 MiB)** | `f69e0e7f499833774b51dd400f7ad56efc4e249a2618d9ebdb8b060340ffc738` | `index.html`, `robots.txt`, `sitemap.xml`, `README.md`, `720p-검증기록-2026-12-28.md`, **SEO 소유확인 3종**(`googlea01f797052bb2440.html`·`BingSiteAuth.xml`·`f65d46d4b3372d5f11ca562e2e2128c4.txt`), `assets/css·js·img`(포스터 23장 · **새 공식 병기형 로고 PNG 2장** · `#jangsan-compare` 8장 포함), `assets/media/subs` — **비영상 132개** · **2026-12-30: 새 공식 병기형 `BIOFARMER®` 로고(딥 포레스트 그린 + `보현채우미(주) 바이오파머 사업부`) 헤더·푸터·JSON-LD 전면 적용 + field-evidence KO/EN 엔딩 로고 교체 기록 갱신** |
| 02 | `BIOFARMER-720p-02-prologue-ko-en.zip` | 24,289,803 B (23.16 MiB) | `4626f116a49e8bbbeae01a0fd67bdf486848fb6d742f1f03182e0cb79c107f07` | `prologue-crisis.mp4`(1:47 · 11.66 MiB) · `prologue-crisis-en.mp4`(1:46 · 11.51 MiB) — 홍보관 1] 0편 KO·EN |
| 03 | `BIOFARMER-720p-03-promo-ko.zip` | 20,805,530 B (19.84 MiB) | `06f1c0399e4f7f5dbae9e65bbde66da055c57dd8747886dae1b09b4cde127de6` | `promo-v3_2_1-ko.mp4`(4:12 · 19.84 MiB) — 홍보관 3] 기업홍보영상 KO |
| 04 | `BIOFARMER-720p-04-promo-en.zip` | 25,290,652 B (24.12 MiB) | `0768813d20951421abc69c5bfa01f01468b5e1cb20bf581fcd3d420893136da1` | `promo-v3_2-en.mp4`(4:32 · 24.12 MiB) — 3] EN |
| 05 | `BIOFARMER-720p-05-promo-es.zip` | 26,830,645 B (25.59 MiB) | `6bfece02b7a0a827812b6d950dea5e5cc98c6d1959e3b068ef9f4974c51c4b8b` | `promo-v3_2-es.mp4`(4:44 · 25.59 MiB) — 3] ES |
| 06 | `BIOFARMER-720p-06-promo-zh.zip` | 22,898,595 B (21.84 MiB) | `85bd55185092a86433923961974192ad21763be7b5b16172c40abbadaca48254` | `promo-v3_2-zh.mp4`(4:07 · 21.84 MiB) — 3] ZH |
| 07 | `BIOFARMER-720p-07-field-guide-ko.zip` | 25,781,902 B (24.59 MiB) | `9cf4c6e511d7d6f1ccc9d5de30c58f103a5a494f15fdb23daab1bfbc2f4b4ada` | `field-guide-v2.mp4`(5:12 · 24.59 MiB) — 홍보관 4] 실무가이드 v3 KO |
| 08 | `BIOFARMER-720p-08-field-guide-en.zip` | 28,470,832 B (27.15 MiB) | `1e2f99e651ea943aebb411b1a0d020ccdbaeed6743b46a5937e66ca62dbf2cb5` | `field-guide-en.mp4`(5:25 · 27.15 MiB) — 홍보관 4] 실무가이드 v3 EN |
| 09 | `BIOFARMER-720p-09-philosophy-ko-en.zip` | 26,858,105 B (25.61 MiB) | `ef138c9b9ce74f541ae03014709b6a43b945bbb0acbe72be61f5b4c6798aad37` | `philosophy-ko.mp4`(2:12 · 12.60 MiB) · `philosophy-en.mp4`(2:12 · 13.02 MiB) — 02 철학·기술 매니페스토 KO·EN |
| 10 | `BIOFARMER-720p-10-products-a.zip` | 21,985,721 B (20.97 MiB) | `4cfd19a16a363ab3844ff26a88c5abd472ecfc88d1189316ce77aebc3489da5b` | 제품 1분 영상 5편: `prod-acid` `prod-salt` `prod-water` `prod-guard` `prod-seed` — **5차: 공식 통 교체본(acid·salt·seed) + water·guard 그대로** |
| 11 | `BIOFARMER-720p-11-products-b.zip` | 21,494,277 B (20.50 MiB) | `5dc6bdc4646c19f8a5e50d57ab5ed60f2c655e3804112889147af6a6e6b17ebd` | 제품 1분 영상 5편: `prod-root` `prod-growth` `prod-leaf` `prod-heading` `prod-recovery` — **5차: 5편 전부 공식 통 교체본** |
| 12 | `BIOFARMER-720p-12-field-evidence-ko.zip` | **52,027,090 B (49.62 MiB)** | `3a184184e3fd50e2a50dbd48f8d0c10e70776e8fa954f6f06eb55112e8d89f96` | `field-evidence-ko.mp4` — 04 현장 실증 다큐 **v4.1 KO** (8:01.57 · 14,447f · 49.62 MiB · **2026-12-30 엔딩 로고 새 공식 병기형으로 교체** · **단일 파일**) |
| 13 | `BIOFARMER-720p-13-field-evidence-en.zip` | **52,092,149 B (49.68 MiB)** | `2b946b9bc7e201c7901289809f594ca5b4b0e5e95fdb7f9d3ef26f738391e6a9` | `field-evidence-en.mp4` — 04 현장 실증 다큐 **v4.1 EN** (8:13.73 · 14,812f · 49.68 MiB · **2026-12-30 엔딩 로고 새 공식 병기형으로 교체** · **단일 파일**) |
| 14 | `BIOFARMER-720p-14-agri-truth-docu.zip` | 33,739,994 B (32.18 MiB) | `a469620c7c231ba5c227745877380989cd4d0439f1239e14f2c8e77ebb14ca87` | `agri-truth-docu.mp4` — **01 홍보관 2] 탐사 보고서 「땅이 굶고 있다」 (4:30 · KO · 8,097f · 32.18 MiB)** |

샘플 다운로드 직링크 (전부 같은 규칙): `https://github.com/bio-steel/bio-farmer-deploy/releases/download/v2026.12.28-720p/<ZIP 파일명>`

> 전체 23편의 파일별 크기·kbps·SSIM·MD5 표는 `720p-검증기록-2026-12-28.md`(01 ZIP 안 · 저장소 README에는 요약) 참조.

### 압축을 풀면 생기는 구조 (`/www` 기준)

```
/www/
  index.html                                  ← 01 ZIP
  robots.txt · sitemap.xml · README.md · 720p-검증기록-2026-12-28.md
  googlea01f797052bb2440.html                 ← Google Search Console 소유확인 (01 ZIP)
  BingSiteAuth.xml                            ← Bing Webmaster 소유확인 (01 ZIP)
  f65d46d4b3372d5f11ca562e2e2128c4.txt        ← IndexNow 키 (01 ZIP)
  assets/css·js·img·media/subs                ← 01 ZIP
  assets/media/*.mp4                          ← 02~09 ZIP (1280×720 · 단일 파일)
  assets/media/products/prod-*.mp4            ← 10·11 ZIP
  assets/media/field-evidence-ko.mp4          ← 12 ZIP
  assets/media/field-evidence-en.mp4          ← 13 ZIP
  assets/media/agri-truth-docu.mp4            ← 14 ZIP
```

### 검증 (2026-12-28)

- `site-work/verify_720p.py` → **27/27 PASS** (`website-captures-v3/720p-qa-report.json`) — 정적(참조 118개 존재 · 금지어 0 · `biofarmer.example` 0 · SEO 3파일 루트 일치 · `sitemap` lastmod 2026-12-28 · 홍보관 4카드 순서 1]~4] · `#jangsan-compare` · `VideoObject` 23 · MERGE/part 0 · MP4 23편 1280×720·30fps·bt709·yuv420p·AAC 48k 스테레오·faststart·프레임 일치·각 ≤50 MiB·합계 369,937,603 B) + Playwright(PC 1440 · 모바일 390 · KO/EN · 7탭 · 넘침 0 · 깨진 이미지 0 · 콘솔/페이지 에러 0 · KO↔EN · **`<video>` 92회 로드 모두 1280×720**).
- 14개 ZIP 추출 시뮬레이션 → **153파일 트리 = `website/`와 1:1 SHA256 일치**(누락·추가·불일치 0).
- 비로그인 다운로드: `curl -sI -L` 전 ZIP **HTTP 200 OK** + Content-Length 일치 · 익명 다운로드 **SHA256 14/14 일치**.
- 화질: 전 구간 SSIM Y 0.9734~0.9914 · 1:1 크롭 육안 대조 — `720p-crop-field-evidence-ko.png` · `720p-crop-agri-truth-docu.png`.

### 검증 (2026-12-29 갱신 — 외부 재생 바)

- `site-work/verify_videobar.py` → **PASS(실패 0)** (`website-captures-v3/videobar-qa-report.json`): `<video>` 23개 전부 네이티브 `controls` **0** · `.vp`/`.vp-bar`/`.vp-stage`/`.vp-seek`/`.vp-cc` 각 23 · 교차 브랜드 0 · MP4 23편 MD5 23/23 일치.
- Playwright **1440×900 · 1280×720 · 390×844 × 23영상 = 69회 측정 실패 0**: `object-fit:contain` · 16:9 · **`bar.top − video.bottom = 0px`** · **겹침 0px** · 오른쪽 잘림 0px · 영상 하단 48px 띠 `elementFromPoint` 전부 `VIDEO`(오버레이 0) · 가로 넘침 0 · 콘솔/페이지 에러 0. 재생 `0:08~0:09` 실측에서 하단 자막 완전 노출 · 프레임 클릭/버튼 재생·일시정지 · 시킹 · 음소거 · CC · 키보드 Enter · 전체화면 `.vp` · KO↔EN 라벨 정상.
- ZIP-01 재업로드 후 비로그인 `curl -sI -L` **HTTP/2 200 OK** · Content-Length 17,741,239 B 일치 · 익명 다운로드 **SHA256 `1557edc9…1de6` 일치** · 압축 해제 내용 = `website/` 비영상 130개 1:1 SHA256 일치. ZIP-02~14 13개는 SHA256 그대로(손대지 않음).
- 스크린샷: `website-captures-v3/PC1440_01_파머_재생중_안가림.png` · `MOBILE390_01_파머_재생중_안가림.png` · `MINIAPP390_01_파머_재생중_안가림.png` · `PC1440_05_제품_salt_재생중_안가림.png` · `PC1440_06_현장실증_재생중_안가림.png` · `PC1440_01_파머_전체화면_바.png`.


### 검증 (2026-12-29 3차 갱신 — 포스터 23장 교체)

- 정적: `assets/img/poster-*.jpg` 23/23 존재 · 전부 1280×720 · **중복 MD5 0** · 교차 브랜드 0 · 로컬 참조 119개 깨짐 0 · `index.html` 참조 46곳(포스터 23 + VideoObject thumbnailUrl 23) 전부 실재.
- Playwright(로컬 HTTP · Chromium 1440×950): 바이오파머 7탭 전부 보이는 이미지 깨짐 0 · 포스터 23/23 디코드(1280×720) · 콘솔 오류 0 · 페이지 오류 0 · HTTP 4xx/5xx 0 → `work/poster-audit-2026-12-29/poster-qa-report.json`.
- ZIP-01 재포장(130파일 · 20,812,565 B · SHA256 `6e51b6a9…7d28b`) · ZIP-02~14 SHA256 13/13 그대로.

### 검증 (2026-12-29 4차 갱신 — 공식 BIOFARMER® 워드마크 로고)

- 정적: `logo-biofarmer-official.png`(1454×211 · 44,861 B) · `logo-biofarmer-official-white.png`(44,845 B) 존재 · 헤더·푸터·JSON-LD 참조 3곳 · 구 로고(`logo-biofarmer-ko/en`)·타 브랜드 참조 **0**. ZIP-01 132파일 = `website/` 비영상 132파일 1:1 SHA256 일치 · ZIP-02~14 SHA256 13/13 그대로.
- Playwright(로컬 HTTP · 1440×900 · 390×844 · KO/EN): 가로 넘침 0 · 로고 정상 로드(헤더 207×30 / 모바일 186×27 · 푸터 276×40) · 콘솔 오류 0 · 페이지 오류 0 · HTTP 4xx/5xx 0 · 영상 23편 · `.vp-bar` 23개(네이티브 controls 0) · 포스터 23개 유지 → `work/logo-update-2026-12-29/logo-qa-report.json`.
- 너비 스캔(320~1920px · KO/EN · 7탭): 가로 넘침 **0** → `work/biofarmer/website-captures-v3/width-scan-v3.json`.
- GitHub `v2026.12.28-720p` ZIP-01 `--clobber` 재업로드 후 비로그인 `curl -sIL` **HTTP/2 200 OK** · Content-Length 20,902,924 B 일치 · 익명 다운로드 **SHA256 `a609439f…cd280` 일치**.

### 검증 (2026-12-29 5차 갱신 — 5탭 다이어트 + 제품 공식 통 8편)

- 정적(ZIP-01 132파일): 탭 `01 홍보관` `02 철학·기술` `03 제품 10종` `04 현장 실증` `05 FAQ·문의` · 패널 5개 · **`개요`·`정책·경제성`·`6대 병목`·`M1` 문자열 0** · `app.js` `TAB_IDS = ['media','science','products','field','contact']` · `.statline` = `곡물자급률 22.2% · 식량자급률 49.0% (2023)` · `<video>` 23 · `<track>` 25 · `.vp-bar` 23 · CC 버튼 23(기본 ON 0) · 현장 실증 다큐 v3.2(6:26/6:35) 유지 · ZIP-10/11/12/13 구성원 = `website/` 1:1 SHA256 일치 · ZIP-02~09·12~14 SHA256 10/10 그대로.
- Playwright(`work/biofarmer/_5tab-qa-2026-12-29/qa_5tab.py` → `qa-report.json`): 1440×900·390×844×KO/EN — 5탭 클릭 시 보이는 패널 1개, 가로 넘침 0, `.vp-bar` 겹침 **0px**, 네이티브 controls 0, 영상 23, CC 23(켜짐 0), 현장 실증 6:26(=386.07s)/6:35(=395.83s) 재생 0:30 지점 `textTracks` `disabled` → 번인 자막 1줄 · CC 클릭 시 showing 1큐 → 다시 OFF · 피로힘 새 공식 통 영상 `prod-recovery.mp4` 0:55 재생 · 깨진 이미지 0 · 콘솔/페이지/HTTP 오류 0.
- 스크린샷: `work/biofarmer/_5tab-qa-2026-12-29/shots/PC1440_파머_5탭_상단.png` · `PC1440_파머_04_현장실증_v3.2_유지.png` · `PC1440_파머_04_현장실증_재생중.png` · `PC1440_파머_03_제품10종_피로힘.png` · `MOB390_파머_5탭_상단.png` · `MOB390_파머_04_현장실증.png`.
- GitHub `v2026.12.28-720p` ZIP-01·10·11 `--clobber` 재업로드 후 비로그인 `curl -sL` **HTTP 200** · 익명 다운로드 **SHA256 3/3 일치** (`7100566c…76d98` · `4cfd19a1…a5b` · `5dc6bdc4…ebd`) · ZIP-12/13 은 v3.2 크기(44,629,587 / 46,707,155 B) 그대로. 미니앱 `967d62a0-aabf-46c6-8ae8-eccbf395755f` 갱신 완료.

### 검증 (2026-12-29 6차 갱신 — 현장 실증 다큐 v4.1)

- 정적(website/ 155파일 · ZIP-01 132파일): `index.html` 239,642 B · 5탭 `01 홍보관` `02 철학·기술` `03 제품 10종` `04 현장 실증` `05 FAQ·문의` · `<video>` 23 · `.vp-bar` 23 · 네이티브 controls 0 · `<track>` 25 · CC 23(기본 ON 0) · 제목 `현장 실증 다큐 (약 8분 1초)` · 언어 버튼 `8:01` / `8:13` · JSON-LD `PT8M2S` / `PT8M14S` · 자막 4개(62큐) · `sitemap.xml` lastmod **2026-12-29** · 교차 브랜드(`바이오스틸`·`쓰리고`·`페인트`)·`TELTRON`·`stay home` index.html **0건**.
- Playwright(`work/biofarmer/_v41-qa-2026-12-29/qa_v41.py` → `qa-report.json` · Chromium 1440×900 · 390×844 · KO/EN): 5탭 클릭 시 보이는 패널 1개 · 가로 넘침 0 · `.vp-bar` 겹침 **0.00px**(23/23) · 현장 실증 **KO 481.57s(8:01) · EN 493.73s(8:13)** 재생 로드 1280×720 · 재생 0:30 에서 `textTracks` `disabled`(번인 자막 1줄) → CC 클릭 1큐 표시 → OFF · 깨진 이미지 0 · 콘솔/페이지/HTTP 오류 0. 미니앱 390×844: 5탭 · `<audio>` 23 · `field-evidence-ko.m4a` 481.57s · 오류 0.
- 스크린샷: `work/biofarmer/_v41-qa-2026-12-29/shots/PC1440_파머_04_현장실증_v4.1.png` · `PC1440_파머_04_현장실증_v4.1_재생중.png` · `PC1440_파머_04_현장실증_v4.1_EN_8분13초.png` · `MOB390_파머_04_현장실증_v4.1.png` · `MINIAPP390_파머_04_현장실증.png`.
- GitHub `v2026.12.28-720p` ZIP-01·12·13 `--clobber` 재업로드 후 비로그인 `curl -sIL` **HTTP/2 200 OK** · Content-Length 20,894,295 / 52,029,374 / 52,109,777 B 일치 · 익명 다운로드 **SHA256 3/3 일치** (`f8e29579…d5b41` · `5d8e3e3c…29c8` · `5377bfe9…0903b`) · ZIP-01 132파일 = `website/` 비영상 132파일 1:1 SHA256 일치 · ZIP-12/13 구성원 = `website/` MP4 1:1 일치 · ZIP-02~11·14 11개 SHA256 그대로.

## 이전 릴리즈 (백업 — 그대로 보존 · 손대지 않음)

- **v2026.12.28-HD** (1080p HD 23편 · 19 ZIP · 904.0 MiB · `MERGE-field-evidence.bat` · `MERGE-agri-truth.bat`): https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.28-HD
- **v2026.12.27** (720p 경량본 6 ZIP · 263.7 MiB): https://github.com/bio-steel/bio-farmer-deploy/releases/tag/v2026.12.27
