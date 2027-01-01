# 배곳 「30초 영어 막힘 유형 진단」 v3.2 — Claude Code 이관 명세 (Production Deployment Spec)

> **이 문서 하나로 Claude Code가 실서비스 배포까지 끝낼 수 있게 쓴 명세서입니다.**
> 대상 산출물: `index.html` (단일 파일 SPA, HTML+CSS+JS 인라인) + `assets/` (이미지 4 + 폰트 1).
> 현재 스냅샷: v3.2 (로즈 아이보리·크림 매거진 톤, 실전 3문항 × 6상황 = 18문항, 2027-01-01 패키징).
> 프로덕션 도메인 예시는 `https://baegoat.com` — 사이트의 기존 i18n 규칙(`/kr/...`)이 있으면 경로를 그에 맞춘다.
>
> **절대 지우지 말 것**: v3.2 카피(찌르는 3줄 티저·DB 벽 헤드라인·결과 상단 위험 문장 훅), 18문항 데이터(`QUIZ`), 채점·해설 로직(`grade`, `ARCH`, `buildRoadmap`, `diagSectionHTML`, `pickHook`, `wallHTML`의 블러 티저), 390×844 모바일 여백(아트 `flex` 가변 포함). 이 문서에서 "바꿔라"고 명시한 것만 바꾼다.

---

## 0. 지금 상태 (한눈에)

| 구분 | 지금 동작 | 실서비스에서 해야 할 일 |
|---|---|---|
| 랜딩 → 8스텝 → 결과지 | **완전 동작** (상황 6택1 → 실전 3문항 → 자기 체감 → 이름 → 한 문장(선택) → DB 벽 → 결과지) | 그대로 유지 |
| 채점·해설·보너스·로드맵·해설 카드 | **완전 동작** (클라이언트 계산) | 그대로 유지 |
| DB 벽 카카오 버튼 `#btnKakao` | **스텁(stub)**: 클릭하면 520ms 뒤 `showResult()`만 호출 (`bindWall()` 안 `setTimeout(showResult, 520)`) | 진짜 카카오 로그인·동의 → `POST /api/diagnosis/submit` → 저장 성공 시 `showResult()` |
| 이메일 받기 `#btnEmailDemo` | **스텁**: 결과 화면만 열림, 메일 미발송 | 카카오 실패 시 fallback으로 서버 발송(Resend 등) |
| 참여 수 `2,286명` | HTML에 하드코딩(2곳) | DB 실측 `count(*)`로 치환(빌드 타임 또는 런타임) |
| 트래킹 | 없음 | GA4 + Meta Pixel + 내부 이벤트 4종 (§6) |
| UTM | 읽지 않음 | `utm_*`·`baegoat=baegoat-xxxxxx`·`fbclid` 캡처·영속화 (§4.5, §6) |
| 약관/방침 링크 | 텍스트만, 링크 없음 | `/terms`, `/privacy` 링크 + 개인정보 수집·이용 동의 표시 (§7) |
| OG/파비콘/robots/sitemap | 없음 | 추가 (§7) |
| 히어로 영상 | **포함 완료** (`assets/hero-coach-loop.mp4`, `assets/hero-coach-poster.jpg`) — `<video class="hero-media hero-video">` + `poster` + `<img>` 폴백, 하단 40% `#fff8f5` 페이드, reduced-motion 정지 이미지, AI 생성 인물 고지 footer 반영 | 그대로 유지 |
| 고정 CTA `.cta-bar` | **알려진 버그**: `.view`의 `animation ... both`가 `transform`을 잔존시켜 `position:fixed`가 뷰포트가 아닌 `#view-landing` 기준으로 잡힘(측정 y≈2320px) | CSS 2곳 `both` → `backwards` (§7.7) |

**이 패키지에 이미 들어 있는 TODO 주석 (grep `TODO`)** — 클로드 코드가 순서대로 처리할 지점:

| 위치 | 주석 | 처리 |
|---|---|---|
| ~~`index.html` 히어로 `<section class="hero">` 바로 위~~ | ~~`TODO: Higgsfield hero-coach-loop.mp4 교체 슬롯`~~ | **처리 완료** — 위 “히어로 영상” 참고 (§3) |
| 랜딩 후기 `.rev-sub` 위 | `TODO: 실서비스 후기 확보 후 REVIEWS 배열과 문구 교체` | 실후기 확보 시 |
| 랜딩 footer `.proto-note` 위 | `TODO: 카카오 OAuth 실연동 완료 후 베타 안내 문구 교체/제거` | §5 완료 후 제거 |
| `wallHTML()` 내 베타 안내 | `TODO: 카카오 OAuth 실연동 완료 후 아래 베타 안내 제거` | §5 완료 후 제거 |
| `wallHTML()` 이메일 버튼 위 | `TODO: 이메일 발송 백엔드 연동(현재는 결과 화면만 표시)` | §5.4 fallback |
| 결과지 footer `.proto-note` | `TODO: 카카오 OAuth 실연동 완료 후 베타 안내 제거` | §5 완료 후 제거 |

---

## 1. 파일 구조와 로컬 실행

```
baegoat-blocker-diagnosis-handoff-v32/
├── index.html                 # 단일 파일 SPA (약 129KB, UTF-8)
├── CLAUDE_HANDOFF.md          # 이 문서
└── assets/
    ├── coach-hero-v32.jpg     # 93,866 B · 864×1152 · 히어로(=영상 poster 겸용)
    ├── art-situation-v32.webp # 32,932 B · 900×900 · 상황/체감 스텝 아트
    ├── art-quiz-v32.webp      # 33,598 B · 900×900 · 실전 3문항 아트
    ├── art-wall-v32.webp      # 35,210 B · 900×900 · DB 벽 아트
    └── serif-kr.woff          # 170,760 B · "Baegoat Serif" (@font-face)
```

- **로컬 실행**: 패키지 폴더에서 `python3 -m http.server 8080` → `http://localhost:8080/` (또는 `npx serve .`).
- 외부 요청 0건으로 제작된 파일이다(폰트·이미지 모두 로컬). 단, 이제 카카오 SDK·GA4·Meta Pixel·Sentry를 붙이면 외부 호스트 요청이 생기므로 `<head>` 상단의 "외부 요청 0건" 주석을 실제와 맞게 고친다.
- `index.html` 구조 지도 (줄 번호는 이 스냅샷 기준, 편집 후 달라질 수 있으니 **검색어로 찾기**):

| 영역 | 찾을 문자열 | 비고 |
|---|---|---|
| CSS 시작/끝 | `<style>` ~ `</style>` | 1~530행 근처. 뷰 전환 `.view{...animation:viewIn .32s ease both}` (70행), `.hero-veil` (86행), `.quiz-body.enter .q-inner{animation:stepIn .34s ease both}` (224행) |
| 랜딩 | `<main id="view-landing"` | 히어로 `<section class="hero">` (532행 TODO 주석 바로 아래), `.proof-main strong` `2,286`, `.cta-proof` `2,286`, 고정 CTA `#ctaBar` |
| 퀴즈 | `<main id="view-quiz"` | `#quizBody`, `#btnPrimary`, `#btnBackChevron` |
| 결과 | `<main id="view-result"` | `renderResult()`가 innerHTML 주입 |
| 토스트 | `<div id="toast"` | |
| 스크립트(단일 IIFE) | `<script>` `(function(){ 'use strict';` | `var DRAFT_KEY` (669행) 이하 |
| 콘텐츠 데이터 | `MOMENTS` (671), `SENSES` (693), `QUIZ` (703), `ARCH` (1024), `STEPS` (1073), `REVIEWS` (1096) | **수정 금지** (카피·18문항) |
| 상태 | `var state = { view, step, draft, timer, reviewIdx }` (1108) | `state.draft`가 `sessionStorage` 저장본 (`DRAFT_KEY='baegoat-blocker-proto-draft-v32'`) |
| 채점 | `function grade(d)` (1145) | 반환 `{mk, items, correctCount, missCount, dims, firstMissDim, sense, senseLabel, archKey}` |
| 아트 경로 | `var ART = {...'assets/...'}` (1346) | |
| DB 벽 | `function wallHTML()` (1429) · `function bindWall()` (1609) | 요소 ID: `#agreeTerms`, `#agreeMarketing`, `#btnKakao`, `#btnKakaoLabel`, `#btnEmailDemo`, `#emailBox`, `#emailInput` |
| 스텝 렌더/선택 | `function renderStep()` (1512) · `function pickOption(step, value)` (1531) · `function goStep(i)` (1642) | |
| 결과 렌더 | `function showResult()` (2056) · `function renderResult()` (1858) · `function bindResult(c)` | `#btnTry`, `#btnUnlock`, `#weekStack`, `#btnRestart` |
| 초기화 | `function init()` (2065) | `#btnLandingCta` 클릭 핸들러 (2079) |

- `state.draft` 키: `moment`(situation), `q1`, `q2`, `q3`(각 `'a'|'b'|'c'|'x'`), `sense`, `name`, `wish`, `tried`.
- `MOMENTS` 키: `airport | cafe | smalltalk | work | shop | exam`.
- `SENSES` 값: `easy | unsure | translated | guessed`.
- `ARCH`(blocker_type) 키: `sentence(문장 시작형) | translator(머릿속 번역형) | freeze(순간 정지형) | shy(실전 낯가림형) | tuning(실전 튜닝형) | nuance(뉘앙스 한 끗형)`.

---

## 2. 추천 실배포 아키텍처

배곳은 이미 `https://baegoat.com` 서비스가 있으므로 **B(기존 배곳 라우트 이식)**가 기본 권장이고, 캠페인 전용 서브도메인·빠른 실험이면 **A(정적 호스팅)**가 가장 빠르다. 어느 쪽이든 백엔드 계약(§4)과 프런트 변경(§3·§5·§7)은 동일하다.

| 기준 | A. 정적 랜딩 (Vercel / Cloudflare Pages) | B. 기존 배곳(Next.js) 라우트 `/diagnosis` |
|---|---|---|
| 배포 속도 | 가장 빠름 (정적 + 서버리스 함수 1~2개) | 중간 (기존 CI/CD·리뷰 거침) |
| 도메인/SEO | 별도 도메인 또는 rewrite 필요 | 같은 도메인·쿠키·sitemap에 자연 통합, 강함 |
| 백엔드 | `/api/*` 서버리스 함수 별도 관리 | 같은 repo의 Route Handler·기존 DB 클라이언트 재사용 |
| 추천 상황 | 캠페인 전용 랜딩, 광고 소재 테스트 | **기본 권장** — 배곳 본서비스 안에 넣어 장기 운영 |
| 카카오 리다이렉트 URI | 해당 정적 도메인 등록 필요 | `https://baegoat.com/api/kakao/callback` 등록 |

### 2-A. 정적 랜딩으로 배포 (Vercel)

**파일 배치** (프로젝트 루트 = 이 패키지 폴더):

```
(project root)
├── index.html
├── assets/
│   ├── coach-hero-v32.jpg
│   ├── art-situation-v32.webp
│   ├── art-quiz-v32.webp
│   ├── art-wall-v32.webp
│   ├── hero-coach-loop.mp4        ← §3 (준비되면)
│   ├── og-diagnosis-1200x630.jpg  ← §7.1 (1200×630, ≤300KB)
│   └── serif-kr.woff
├── api/
│   └── diagnosis/
│       ├── submit.ts              # POST /api/diagnosis/submit
│       ├── result/[token].ts      # GET  /api/diagnosis/result/:token
│       ├── stats.ts               # GET  /api/diagnosis/stats (참여 수·완주율)
│       └── email-fallback.ts      # (선택) 카카오 실패 시 이메일 발송
├── api/kakao/callback.ts          # (B안: 리다이렉트 OAuth를 쓸 때만)
├── robots.txt
├── sitemap.xml
├── vercel.json
└── migrations/001_diagnosis.sql
```

- Vercel Functions는 `api/` 아래 파일 경로가 그대로 라우트가 된다(`api/diagnosis/submit.ts` → `POST /api/diagnosis/submit`). Web API 시그니처(`export default async function handler(req: Request): Promise<Response>`) 사용 가능, Node 런타임은 `export const config = { runtime: 'nodejs' }` 또는 기본값.
- `vercel.json` (rewrite·헤더·캐시):

```json
{
  "cleanUrls": true,
  "rewrites": [{ "source": "/diagnosis", "destination": "/index.html" }],
  "headers": [
    { "source": "/assets/(.*)", "headers": [
      { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
    ]},
    { "source": "/(.*)", "headers": [
      { "key": "X-Content-Type-Options", "value": "nosniff" },
      { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
      { "key": "Permissions-Policy", "value": "camera=(), microphone=(), geolocation=()" },
      { "key": "Strict-Transport-Security", "value": "max-age=63072000; includeSubDomains" }
    ]}
  ]
}
```

**환경변수 (Vercel Project Settings → Environment Variables)**

| 변수 | 용도 | 예/비고 |
|---|---|---|
| `DATABASE_URL` | Postgres(Neon/Supabase pooler) 접속 문자열 | 서버 전용. `?sslmode=require` |
| `SITE_URL` | 공개 기준 URL (OG·리다이렉트·메일 링크) | `https://baegoat.com` |
| `KAKAO_REST_API_KEY` | 카카오 REST API 키 (서버 토큰 교환·사용자 조회) | 카카오디벨로퍼스 |
| `KAKAO_CLIENT_SECRET` | 카카오 로그인 Client Secret (사용 시) | |
| `KAKAO_REDIRECT_URI` | `{SITE_URL}/api/kakao/callback` | 카카오디벨로퍼스에 동일 등록 |
| `KAKAO_CHANNEL_PUBLIC_ID` | 채널 추가용 프로필 ID | 예: `_xxxxxx` (채널 홈 URL에 있는 값) |
| `SESSION_SECRET` | `state`·서명 토큰 HMAC(32바이트 랜덤) | `openssl rand -hex 32` |
| `RESEND_API_KEY` / `RESEND_FROM` | (선택) 이메일 fallback 발송 | `배곳 <no-reply@baegoat.com>` |
| `SLACK_WEBHOOK_URL` | (선택) 5xx·제출 알림 | |
| `SENTRY_DSN` | 에러 모니터링 | |
| `IP_HASH_SALT` | IP 해시용 솔트(랜덤 32바이트) | `openssl rand -hex 32` — 원본 IP는 저장하지 않는다 |

> **프런트에 노출되는 공개 값**(HTML/스크립트에 삽입, 비밀 아님): `KAKAO_JS_KEY`(JavaScript 키), `GA4_ID`(G-XXXX), `META_PIXEL_ID`, `SENTRY_DSN`(public DSN). `NEXT_PUBLIC_`/`VITE_` 접두사 규칙은 프레임워크에 맞춘다. **REST 키·시크릿·DB URL은 절대 HTML에 넣지 않는다.**

### 2-A′. Cloudflare Pages로 배포 (대안)

```
functions/api/diagnosis/submit.ts      # export async function onRequestPost({ request, env }) { ... }
functions/api/diagnosis/result/[token].ts
functions/api/diagnosis/stats.ts
_headers
_redirects      # /diagnosis /index.html 200
```
- `_headers`:
```
/assets/*
  Cache-Control: public, max-age=31536000, immutable
/*
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```
- DB: Cloudflare **D1**(SQLite)이면 `env.DB` 바인딩(`wrangler d1 migrations apply`), 외부 Postgres면 **Hyperdrive** 바인딩 또는 `postgres` 드라이버로 `DATABASE_URL`. 스키마(§4.2)의 `bigserial`은 D1에서 `INTEGER PRIMARY KEY AUTOINCREMENT`로 바꾸고, `timestamptz`는 ISO8601 `TEXT`, `uuid`는 `TEXT`로 매핑한다.
- 시크릿: `wrangler secret put KAKAO_REST_API_KEY` 등. 공개 값은 `wrangler.toml` `[vars]` 또는 빌드 치환.

### 2-B. 기존 배곳(Next.js App Router) 라우트로 이식 — **기본 권장**

**제안 파일 배치** (배곳 repo가 Next.js App Router 기준; Pages Router면 `pages/diagnosis.tsx` + `pages/api/...`로 같은 원리):

```
app/diagnosis/
├── page.tsx                     # 서버 컴포넌트: metadata(OG·canonical) export + 클라이언트 마운트
└── r/[token]/page.tsx           # (선택) 공유·재진입 결과 페이지 (noindex)
components/diagnosis/
├── DiagnosisApp.tsx             # index.html의 마크업 + 인라인 IIFE를 이관한 'use client' 컴포넌트
└── diagnosis.css                # <style> 내용 그대로(스코프는 .baegoat-diagnosis 래퍼 등으로)
public/diagnosis/
├── assets/...                   # 4 이미지 + 폰트 (+ hero-coach-loop.mp4, og 이미지)
app/api/diagnosis/
├── submit/route.ts              # POST /api/diagnosis/submit  (§4.3)
├── result/[token]/route.ts      # GET  /api/diagnosis/result/:token
├── stats/route.ts               # GET  /api/diagnosis/stats
└── email-fallback/route.ts      # (선택)
app/api/kakao/callback/route.ts  # (리다이렉트 OAuth 방식)
app/robots.ts, app/sitemap.ts    # 또는 public/robots.txt, public/sitemap.xml
app/diagnosis/opengraph-image.tsx # 또는 public OG 이미지 1200×630
migrations/001_diagnosis.sql
```

- **이관 방법(권장)**: `index.html`의 `<style>`을 `diagnosis.css`로, `<main>` 3개 + 토스트 마크업을 JSX로 옮기고, `<script>` IIFE는 그대로 `useEffect(() => { (function(){ ... })(); }, [])` 안에 넣거나 모듈 스크립트로 분리한다. 인라인 `<script>`를 JSX에 `dangerouslySetInnerHTML`로 넣는 방식은 피한다(Next.js에서 권장 안 함).
- 경로 치환: `assets/...` → `/diagnosis/assets/...` (`@font-face url()`, `<img src>`, `var ART = {...}` 세 곳).
- `page.tsx`에서 `export const metadata: Metadata = {...}`로 §7.1 OG/트위터 메타를 넣는다. `opengraph-image`는 정적 파일로 대체 가능.
- 로케일 규칙이 `/kr/...`이면 라우트를 `app/[locale]/diagnosis/page.tsx`로 두고 `generateMetadata`에서 로케일별 title/description을 반환한다. 리다이렉트 URI도 그 경로에 맞춘다.
- 기존 배곳 DB 클라이언트(Prisma/Supabase/Neon 등)가 있으면 `app/api/diagnosis/submit/route.ts`에서 그대로 재사용한다. 새 테이블 마이그레이션만 추가.
- Env: 위 표와 동일 + Next 공개 변수는 `NEXT_PUBLIC_KAKAO_JS_KEY`, `NEXT_PUBLIC_GA4_ID`, `NEXT_PUBLIC_META_PIXEL_ID`, `NEXT_PUBLIC_SENTRY_DSN`, `SITE_URL`.

---

## 3. Higgsfield 히어로 영상(`<video>`) 실장 스펙

현재 `index.html`에는 히어로에 `<img class="hero-img" src="assets/coach-hero-v32.jpg">`가 있고, 바로 위에 교체용 주석(`TODO: Higgsfield hero-coach-loop.mp4 교체 슬롯`)이 있다. 영상 파일이 준비되면 **주석에 적힌 스니펫대로 교체**하고 아래를 적용한다. 영상이 아직 없으면 `<img>`를 그대로 둔다(그대로도 정상 동작).

### 3.1 영상 규격·인코딩

| 항목 | 권장값 |
|---|---|
| 파일명/경로 | `assets/hero-coach-loop.mp4` |
| 코덱/컨테이너 | H.264 High, `yuv420p`, MP4 (`+faststart`) |
| 해상도/화면비 | 세로 3:4 또는 9:16 — **720×960** 권장(현재 이미지 864×1152와 같은 비). 864×1152 유지 가능 |
| 길이/프레임 | 6~10초 무한 루프, 24~30fps, **오디오 트랙 제거(무음)** — `muted` autoplay 필수라 오디오는 불필요 |
| 용량 | **3~5MB 이하** (하드 상한 8MB). LCP/모바일 데이터 고려 |
| poster | `assets/coach-hero-v32.jpg` 그대로 사용(또는 영상 첫 프레임에서 추출해 100KB 이하로) |

**ffmpeg 압축 명령 (마스터 → 배포용)**:

```bash
# 720×960 · 8초 · 무음 · faststart · 3~5MB 목표
ffmpeg -i hero-coach-loop-master.mov \
  -an -t 8 \
  -vf "scale=720:-2:flags=lanczos,fps=24" \
  -c:v libx264 -profile:v high -level 4.0 -pix_fmt yuv420p \
  -crf 26 -preset slow -movflags +faststart \
  assets/hero-coach-loop.mp4

# 용량 확인 (3~5MB 이하인지) — 초과 시 CRF 27~28 또는 -t 6
ls -lh assets/hero-coach-loop.mp4

# poster를 영상 첫 프레임에서 뽑을 경우(선택, 기존 이미지와 톤이 다를 때만)
ffmpeg -ss 0 -i assets/hero-coach-loop.mp4 -frames:v 1 -q:v 4 assets/hero-poster.jpg
```

### 3.2 마크업 — `<img>` 유지 + `<video>` 덮어씌우기(자동재생 실패 대비, 권장)

가장 안전한 방식은 **`<img>`를 바닥 레이어로 남기고 `<video>`를 그 위에 겹치는 것**이다. 자동재생이 실패하거나 `prefers-reduced-motion`이면 `<video>`를 숨기면 `<img>`(poster와 동일 이미지)가 그대로 보인다.

```html
<section class="hero" aria-label="배곳 영어 코치">
  <!-- 베이스 레이어: 자동재생 실패·reduced-motion 시 이 이미지가 그대로 보인다 -->
  <img class="hero-img" src="assets/coach-hero-v32.jpg" width="864" height="1152"
       alt="AI로 생성한 가상의 배곳 영어 코치 일러스트 — 밝은 로즈 아이보리 아침 햇살 속 미소">
  <!-- 영상 레이어 (준비되면 추가). poster는 베이스 이미지와 같은 톤 -->
  <video class="hero-img hero-video" id="heroVideo"
         autoplay loop muted playsinline preload="metadata"
         poster="assets/coach-hero-v32.jpg" width="864" height="1152"
         aria-hidden="true" tabindex="-1">
    <source src="assets/hero-coach-loop.mp4" type="video/mp4">
  </video>
  <div class="hero-veil" aria-hidden="true"></div>
  <button type="button" class="round-back hero-back" id="btnLandingReset" aria-label="처음부터 다시 시작">‹</button>
  <div class="hero-copy">…</div>
</section>
```

- 최소 형태(영상만 단독으로 쓸 때): `<video autoplay loop muted playsinline poster="assets/coach-hero-v32.jpg">` — `index.html` 히어로 TODO 주석에도 같은 스니펫이 적혀 있다.
- `<img>`의 `alt`는 AI 생성 안내를 포함하게 갱신(§7.8). `<video>`는 장식 레이어(`aria-hidden="true"`)로 두면 스크린리더가 중복 읽지 않는다.
- **`preload="metadata"`**: 첫 프레임·길이만 먼저 받아 LCP를 막지 않는다. `poster`가 먼저 그려진다.
- CSS 추가 (`.hero-img` 규칙은 이미 `position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:50% 16%` 이라 `<video>`에도 그대로 적용된다):

```css
.hero-video{z-index:0;pointer-events:none}
/* 자동재생 실패·reduced-motion·로드 실패 시 영상 레이어를 내려 베이스 이미지를 보이게 한다 */
.hero-video.is-off,.hero-video[data-off="1"]{display:none}
```

### 3.3 하단 35% `#fff8f5` 페이드 오버레이 CSS

현재 `.hero-veil`(86행)은 위쪽 베일 + 좌우 베일 + 하단 페이드(46%→92%에서 `#fff8f5`)의 3겹 그라데이션이다. 영상이면 움직이는 피사체가 제목(`영어막힘진단`)·블러 티저를 가리지 않도록 **하단 35%를 확실히 덮는 레이어**로 바꾼다. `.hero-veil`의 세 번째 레이어만 아래로 교체한다(또는 그대로 둬도 동작하지만 권장).

```css
/* 하단 35% 페이드 — 영상 위에서 제목·티저 영역을 #fff8f5로 안전하게 덮는다 */
.hero-veil{
  background:
    linear-gradient(180deg, rgba(255,248,245,.60) 0%, rgba(255,248,245,.22) 7%, rgba(255,248,245,0) 16%),
    linear-gradient(90deg, rgba(255,248,245,.45) 0%, rgba(255,248,245,0) 9%, rgba(255,248,245,0) 91%, rgba(255,248,245,.45) 100%),
    linear-gradient(180deg, rgba(255,248,245,0) 65%, rgba(255,248,245,.55) 82%, rgba(255,248,245,.92) 93%, #fff8f5 100%);
}
```

- 레이어 순서 주의: `.hero-veil`은 `<video>` **뒤에** 오는 형제라 z-index 없이도 위에 그려진다. `.hero-copy`는 `z-index:2`, 뒤로가기 버튼 `.hero-back`은 `z-index:3` → 페이드 위에 올라간다. (`<video>`에 `z-index:0`을 줘도 페이드가 DOM 순서상 뒤라 덮인다.)

### 3.4 자동재생 실패·`prefers-reduced-motion` 대응 스크립트

`<script>` IIFE 안 `init()` 끝(또는 별도 IIFE)에 추가한다. iOS 저전력 모드·데이터 절약 모드·구형 웹뷰에서는 `autoplay`가 거부되므로 Promise rejection을 잡아 영상 레이어를 내리고 베이스 `<img>` poster를 유지한다.

```js
/* ── 히어로 영상: reduced-motion / 자동재생 실패 시 poster(img)로 폴백 ── */
(function heroVideoFallback(){
  var v = document.getElementById('heroVideo');
  if (!v) return;
  var rm = window.matchMedia ? window.matchMedia('(prefers-reduced-motion: reduce)') : null;
  function off(){ try { v.pause(); } catch(e){} v.classList.add('is-off'); }
  function on(){
    v.classList.remove('is-off');
    var p = v.play();
    if (p && typeof p.catch === 'function') p.catch(function(){ off(); });
  }
  v.addEventListener('error', off, true);
  v.querySelector('source') && v.querySelector('source').addEventListener('error', off);
  if (rm && rm.matches){ off(); }
  else on();
  if (rm && rm.addEventListener){
    rm.addEventListener('change', function(){ if (rm.matches) off(); else on(); });
  }
})();
```

- `document.addEventListener('visibilitychange')`로 탭이 숨을 때 `v.pause()`, 돌아오면 재생 — 배터리 절약(선택).
- iOS 저전력 모드: `play()`가 reject → `catch`에서 `off()` → `<img>` 표시. (poster 속성만으로도 첫 프레임이 보인다.)

### 3.5 `AI 생성 이미지/영상` 표기 검토

- 히어로 인물(이미지·영상)은 **AI가 생성한 가상 인물**이다. 실제 영어 코치·강사처럼 오인되지 않게 한다:
  1. `<img>`의 `alt`에 "AI로 생성한 가상의 배곳 영어 코치" 명시(§3.2 스니펫).
  2. 랜딩 하단 footer에 한 줄 고지(§7.8): "본 화면의 인물 이미지·영상은 AI로 생성한 가상 인물이며 실제 인물과 무관합니다."
  3. `og:image:alt`에도 동일 취지.
  4. 영상에 실제 사람 얼굴/목소리를 합성하지 않는다. 영상에 자막·텍스트를 넣지 않는다(현재 카피와 겹침 방지).
- 법적 검토 포인트: 표시광고법상 기만적 표시 여부, AI 기본법(국내 AI 생성물 고지) 취지, 플랫폼(메타·구글) 광고 정책의 합성 인물 고지 요건. 확정 문구는 법무 검토 후 최종.

---

## 4. DB 스키마 · 백엔드 API 스펙

### 4.1 제출 페이로드 (클라이언트 → `POST /api/diagnosis/submit`)

```json
{
  "submission_id": "b1f0c1a2-3d4e-4f5a-8b6c-7d8e9f0a1b2c",
  "nickname": "민지",
  "situation": "airport",
  "q1": "c",
  "q2": "c",
  "q3": "a",
  "score": 2,
  "blocker_type": "sentence",
  "self_sense": "unsure",
  "wish_sentence": "공항에서 창가 자리를 부탁하고 싶어요",
  "terms_agreed": true,
  "marketing_agreed": true,
  "kakao": { "access_token": "<Kakao JS SDK access token>" },
  "email": null,
  "utm": {
    "source": "instagram",
    "medium": "cpc",
    "campaign": "2027_newyear",
    "content": "baegoat-7xk2m9",
    "term": null,
    "baegoat": "baegoat-7xk2m9"
  },
  "fbclid": "IwAR...",
  "referrer": "https://www.instagram.com/",
  "landing_path": "/diagnosis",
  "session_id": "s_9f2c..."
}
```

**필드 매핑 (클라이언트 소스 → 페이로드)**

| 페이로드 필드 | 소스 | 규칙 |
|---|---|---|
| `submission_id` | `sessionStorage`의 세션 UUID(`crypto.randomUUID()`, 최초 1회 생성) | 멱등키(중복 제출 방지). 새로고침해도 유지, `#btnRestart`/진단 재시작 시 새 UUID 발급 |
| `nickname` | `state.draft.name` (`#nameInput`) | trim, 1~12자 |
| `situation` | `grade(state.draft).mk` | enum 6종 |
| `q1` `q2` `q3` | `state.draft.q1~q3` | `'a'|'b'|'c'|'x'` (x = 모르겠어요) |
| `score` | `grade(state.draft).correctCount` | 0~3 정수 |
| `blocker_type` | `grade(state.draft).archKey` | enum 6종 (§1) |
| `self_sense` | `state.draft.sense` | enum 4종 |
| `wish_sentence` | `state.draft.wish` (빈 문자열 허용) | ≤200자 |
| `terms_agreed` | `#agreeTerms.checked` | **항상 true** (false면 제출 차단) |
| `marketing_agreed` | `#agreeMarketing.checked` | 선택 항목 — false여도 정상 저장·결과 노출 |
| `kakao.access_token` | 카카오 JS SDK 로그인 결과 | 서버가 `kapi.kakao.com/v2/user/me`로 검증 → `kakao_user_id`, `kakao_nickname` 저장. 카카오 실패 fallback에선 `null` |
| `email` | `#emailInput` (fallback 시) | `null` 또는 형식 검증된 이메일 |
| `utm.*` | `sessionStorage['baegoat-attrib-v1']` (§4.5) | 각 ≤200자 |
| `fbclid` | 위 저장소 | |
| `referrer` | `document.referrer` 최초 캡처 | ≤500자 |
| `landing_path` | 최초 진입 `location.pathname` | 쿼리 제외(UTM은 utm.*) |

**클라이언트 헬퍼 초안** — `index.html`의 `var DRAFT_KEY = ...` 아래, `grade` 정의 뒤쯤에 넣는다:

```js
var SID_KEY = 'baegoat-sid-v1';
function getSid(){
  try {
    var s = sessionStorage.getItem(SID_KEY);
    if (!s) { s = (crypto.randomUUID ? crypto.randomUUID() : 'sid-' + Date.now() + '-' + Math.random().toString(36).slice(2)); sessionStorage.setItem(SID_KEY, s); }
    return s;
  } catch(e){ return 'sid-' + Date.now(); }
}
function resetSid(){ try { sessionStorage.removeItem(SID_KEY); } catch(e){} }

function buildSubmitPayload(kakao){
  var d = state.draft, g = grade(d), a = {};
  try { a = JSON.parse(sessionStorage.getItem('baegoat-attrib-v1') || '{}'); } catch(e){}
  return {
    submission_id: getSid(),
    nickname: String(d.name || '').trim(),
    situation: g.mk,
    q1: d.q1 || 'x', q2: d.q2 || 'x', q3: d.q3 || 'x',
    score: g.correctCount,
    blocker_type: g.archKey,
    self_sense: d.sense || 'unsure',
    wish_sentence: String(d.wish || '').trim().slice(0, 200),
    terms_agreed: true,
    marketing_agreed: !!($('#agreeMarketing') && $('#agreeMarketing').checked),
    kakao: kakao || null,
    email: null,
    utm: {
      source: a.utm_source || null, medium: a.utm_medium || null, campaign: a.utm_campaign || null,
      content: a.utm_content || null, term: a.utm_term || null, baegoat: a.baegoat || null
    },
    fbclid: a.fbclid || null,
    referrer: a.referrer || null,
    landing_path: a.landing_path || location.pathname,
    session_id: getSid()
  };
}
```

> `#btnRestart`(결과지 "처음부터 다시 체험하기")와 랜딩 `#btnLandingReset` 클릭 시 `resetSid()`를 함께 호출해 **같은 사람이 두 번 진단해도 새 제출로 저장**되게 한다(리셋 함수 `clearDraft()` 안에 넣으면 편하다).

### 4.2 SQL 스키마 (Postgres 15+ / Supabase·Neon 호환)

```sql
-- migrations/001_diagnosis.sql
create table if not exists diagnosis_submissions (
  submission_id    uuid primary key,                              -- 클라이언트 멱등키
  created_at       timestamptz not null default now(),
  nickname         text not null check (char_length(btrim(nickname)) between 1 and 12),
  situation        text not null check (situation in ('airport','cafe','smalltalk','work','shop','exam')),
  q1               text not null check (q1 in ('a','b','c','x')),
  q2               text not null check (q2 in ('a','b','c','x')),
  q3               text not null check (q3 in ('a','b','c','x')),
  score            smallint not null check (score between 0 and 3),
  blocker_type     text not null check (blocker_type in ('sentence','translator','freeze','shy','tuning','nuance')),
  self_sense       text not null check (self_sense in ('easy','unsure','translated','guessed')),
  wish_sentence    text not null default '' check (char_length(wish_sentence) <= 200),
  terms_agreed     boolean not null check (terms_agreed = true),  -- 필수 동의는 true만 허용
  marketing_agreed boolean not null default false,                -- 선택 동의: 분리 저장
  kakao_user_id    text,
  kakao_nickname   text,
  email            text,
  utm_source       text,
  utm_medium       text,
  utm_campaign     text,
  utm_content      text,
  utm_term         text,
  utm_baegoat      text,                                          -- baegoat-xxxxxx 캠페인 코드
  fbclid           text,
  referrer         text,
  landing_path     text,
  user_agent       text,
  ip_hash          text,                                          -- SHA-256(ip + IP_HASH_SALT)
  share_token      text not null unique,                          -- 결과 조회·재진입·공유 토큰
  status           text not null default 'submitted' check (status in ('submitted','result_sent','failed'))
);

create index if not exists idx_diag_created_at   on diagnosis_submissions (created_at desc);
create index if not exists idx_diag_blocker      on diagnosis_submissions (blocker_type);
create index if not exists idx_diag_campaign     on diagnosis_submissions (utm_baegoat, utm_campaign);
create index if not exists idx_diag_kakao_user   on diagnosis_submissions (kakao_user_id);
create index if not exists idx_diag_marketing    on diagnosis_submissions (marketing_agreed) where marketing_agreed = true;

-- 동의 이력(약관 개정·철회 대응). 현재 선택은 본 테이블에 append만 한다.
create table if not exists diagnosis_consent_logs (
  id              bigserial primary key,
  submission_id   uuid not null references diagnosis_submissions(submission_id) on delete cascade,
  policy_version  text not null default '2027-01-01',
  terms_agreed    boolean not null,
  marketing_agreed boolean not null,
  agreed_at       timestamptz not null default now()
);
create index if not exists idx_consent_submission on diagnosis_consent_logs (submission_id);

-- Supabase를 쓰면: RLS 켜고 anon/authenticated 정책을 만들지 않는다(서비스 롤 키로만 접근).
-- alter table diagnosis_submissions enable row level security;
-- alter table diagnosis_consent_logs enable row level security;
```

- **보존 기간**: 예 12개월 후 파기(`delete from diagnosis_submissions where created_at < now() - interval '12 months'`), 파기 cron 또는 Edge Function. 개인정보처리방침에 기재.
- `wish_sentence`는 자유 입력(개인정보가 섞일 수 있음) → 암호화·접근 제한·파기 정책 대상에 포함. 장기 보관 시 `wish_sentence`만 별도 컬럼 암호화 고려.
- D1(SQLite) 매핑은 §2-A′ 참고.

### 4.3 `POST /api/diagnosis/submit` — 요청·응답 스펙

**요청**
- `Content-Type: application/json`
- Body: §4.1. (선택 헤더 `Idempotency-Key: <submission_id>` — Body의 `submission_id`와 동일하게 취급)

**서버 검증 규칙**

| 필드 | 규칙 | 실패 시 |
|---|---|---|
| `submission_id` | UUID v4/형식 검사 | 400 `INVALID_SUBMISSION_ID` |
| `nickname` | trim 후 1~12자, 제어문자 제거 | 400 `INVALID_NICKNAME` |
| `situation` | enum 6종 | 400 `INVALID_SITUATION` |
| `q1,q2,q3` | `^[abcx]$` | 400 `INVALID_ANSWER` |
| `score` | 0~3 정수. **서버 재계산 값과 다르면 서버 계산값을 신뢰**(아래 정답표) 또는 400 | `score` 보정 |
| `blocker_type` | enum 6종 | 400 `INVALID_BLOCKER_TYPE` |
| `self_sense` | enum 4종 | 400 `INVALID_SENSE` |
| `wish_sentence` | ≤200자(초과 시 400 또는 절단) | 400 `WISH_TOO_LONG` |
| `terms_agreed` | 반드시 `true` | 400 `TERMS_REQUIRED` |
| `marketing_agreed` | boolean (없으면 false) | — |
| `kakao.access_token` | 있으면 `GET https://kapi.kakao.com/v2/user/me`로 검증. 실패 시 401 `KAKAO_TOKEN_INVALID` (클라이언트는 fallback 안내) | 401 |
| `email` | 선택. 있으면 형식 검사 | 400 `INVALID_EMAIL` |
| `utm.*`, `fbclid`, `referrer`, `landing_path` | 각 문자열 ≤200/500자로 절단 저장 | — |

**서버 정답표(점수 재검증용, `QUIZ`의 `ok:true` 값 미러링)**
| situation | q1 | q2 | q3 |
|---|---|---|---|
| airport | b | c | a |
| cafe | b | a | b |
| smalltalk | b | c | a |
| work | a | b | c |
| shop | c | a | a |
| exam | b | c | c |

> `blocker_type`은 클라이언트 `grade()`와 동일 로직(점수·첫 오답·자기 체감 가중치)으로 재계산할 수 있지만, 클라이언트 계산값을 그대로 받되 enum 검증만 해도 실서비스에는 충분하다. `score`만 위 표로 재계산해 저장하는 것을 권장(감사·통계 신뢰도).

**성공 응답 (200)** — 신규·중복 모두 200, `duplicate` 플래그로 구분:

```json
{
  "ok": true,
  "submission_id": "b1f0c1a2-3d4e-4f5a-8b6c-7d8e9f0a1b2c",
  "duplicate": false,
  "share_token": "st_3f9c2a7e1b4d8a6c0e2f5b7d",
  "result_url": "https://baegoat.com/diagnosis/r/st_3f9c2a7e1b4d8a6c0e2f5b7d",
  "marketing_agreed": true,
  "received_at": "2027-01-01T12:00:00.000Z"
}
```

**중복 제출 방지 (idempotency)**
- `insert into diagnosis_submissions (...) values (...) on conflict (submission_id) do nothing returning share_token` → 0행이면 기존 행 조회해 `duplicate: true`로 같은 `share_token` 반환. **새 행·새 토큰을 만들지 않는다.**
- 클라이언트: 제출 중 `#btnKakao`는 이미 `disabled` 처리됨(`bindWall()`). 성공 후에는 버튼을 다시 활성화하지 않고 `showResult()`로 이동.
- 추가 방어: 같은 `kakao_user_id`가 10분 내 동일 payload로 재요청해도 `submission_id`가 같으면 동일 결과. `submission_id`가 다르면 새 제출(사람이 다시 진단한 것)로 본다.
- Rate limit: IP(해시)당 10회/분, 100회/시간 (Vercel KV/Upstash 또는 Cloudflare Rate Limiting). 초과 시 429 `{ok:false, error:"RATE_LIMITED"}`.

**실패 응답 형식**

```json
{ "ok": false, "error": "TERMS_REQUIRED", "message": "필수 약관 동의가 필요합니다." }
```

| 코드 | HTTP | 의미 |
|---|---|---|
| `INVALID_*` | 400 | 필드 검증 실패 |
| `TERMS_REQUIRED` | 400 | `terms_agreed !== true` |
| `KAKAO_TOKEN_INVALID` | 401 | 카카오 토큰 검증 실패 → 클라이언트 fallback |
| `RATE_LIMITED` | 429 | 호출 제한 |
| `INTERNAL` | 500 | DB 오류 등 (Sentry 기록) |

**참조 구현 — Next.js App Router `app/api/diagnosis/submit/route.ts`** (같은 로직을 Vercel `api/diagnosis/submit.ts`의 `handler(req: Request)`로 그대로 옮길 수 있다):

```ts
import { NextResponse } from 'next/server';
import { randomBytes, createHash } from 'node:crypto';
import { z } from 'zod';
import { sql } from '@/lib/db';          // 기존 배곳 DB 클라이언트(예: @neondatabase/serverless)

const ANSWER_KEY: Record<string, [string, string, string]> = {
  airport: ['b','c','a'], cafe: ['b','a','b'], smalltalk: ['b','c','a'],
  work: ['a','b','c'], shop: ['c','a','a'], exam: ['b','c','c'],
};

const Schema = z.object({
  submission_id: z.string().uuid(),
  nickname: z.string().trim().min(1).max(12),
  situation: z.enum(['airport','cafe','smalltalk','work','shop','exam']),
  q1: z.enum(['a','b','c','x']), q2: z.enum(['a','b','c','x']), q3: z.enum(['a','b','c','x']),
  score: z.number().int().min(0).max(3),
  blocker_type: z.enum(['sentence','translator','freeze','shy','tuning','nuance']),
  self_sense: z.enum(['easy','unsure','translated','guessed']),
  wish_sentence: z.string().max(200).default(''),
  terms_agreed: z.literal(true),
  marketing_agreed: z.boolean().default(false),
  kakao: z.object({ access_token: z.string().min(10) }).nullable().optional(),
  email: z.string().email().nullable().optional(),
  utm: z.object({
    source: z.string().max(200).nullable().optional(), medium: z.string().max(200).nullable().optional(),
    campaign: z.string().max(200).nullable().optional(), content: z.string().max(200).nullable().optional(),
    term: z.string().max(200).nullable().optional(), baegoat: z.string().max(200).nullable().optional(),
  }).default({}),
  fbclid: z.string().max(500).nullable().optional(),
  referrer: z.string().max(500).nullable().optional(),
  landing_path: z.string().max(200).nullable().optional(),
  session_id: z.string().max(64).optional(),
});

function newShareToken() { return 'st_' + randomBytes(16).toString('hex'); }

async function verifyKakao(token?: string | null) {
  if (!token) return null;
  const r = await fetch('https://kapi.kakao.com/v2/user/me', { headers: { Authorization: `Bearer ${token}` } });
  if (!r.ok) return undefined;                    // undefined = 토큰 오류
  const j = await r.json();
  return { id: String(j.id), nickname: j?.properties?.nickname || j?.kakao_account?.profile?.nickname || null };
}

export async function POST(req: Request) {
  try {
    const body = await req.json();
    const p = Schema.safeParse(body);
    if (!p.success) return NextResponse.json({ ok:false, error:'INVALID_INPUT', message:p.error.issues[0]?.message }, { status:400 });
    const d = p.data;

    const kakao = await verifyKakao(d.kakao?.access_token);
    if (kakao === undefined) return NextResponse.json({ ok:false, error:'KAKAO_TOKEN_INVALID' }, { status:401 });

    const key = ANSWER_KEY[d.situation];
    const score = [d.q1, d.q2, d.q3].filter((v, i) => v === key[i]).length;  // 서버 재계산(권장)
    const ip = req.headers.get('x-forwarded-for')?.split(',')[0]?.trim() || '';
    const ipHash = createHash('sha256').update(ip + (process.env.IP_HASH_SALT || '')).digest('hex');
    const shareToken = newShareToken();

    const inserted = await sql`
      insert into diagnosis_submissions (
        submission_id, nickname, situation, q1, q2, q3, score, blocker_type, self_sense, wish_sentence,
        terms_agreed, marketing_agreed, kakao_user_id, kakao_nickname, email,
        utm_source, utm_medium, utm_campaign, utm_content, utm_term, utm_baegoat,
        fbclid, referrer, landing_path, user_agent, ip_hash, share_token
      ) values (
        ${d.submission_id}, ${d.nickname}, ${d.situation}, ${d.q1}, ${d.q2}, ${d.q3}, ${score},
        ${d.blocker_type}, ${d.self_sense}, ${d.wish_sentence}, true, ${d.marketing_agreed},
        ${kakao?.id ?? null}, ${kakao?.nickname ?? null}, ${d.email ?? null},
        ${d.utm.source ?? null}, ${d.utm.medium ?? null}, ${d.utm.campaign ?? null},
        ${d.utm.content ?? null}, ${d.utm.term ?? null}, ${d.utm.baegoat ?? null},
        ${d.fbclid ?? null}, ${d.referrer ?? null}, ${d.landing_path ?? null},
        ${req.headers.get('user-agent') || null}, ${ipHash}, ${shareToken}
      )
      on conflict (submission_id) do nothing
      returning share_token, marketing_agreed
    `;

    let token = shareToken, duplicate = false, marketing = d.marketing_agreed;
    if (inserted.length === 0) {
      const rows = await sql`select share_token, marketing_agreed from diagnosis_submissions where submission_id = ${d.submission_id}`;
      token = rows[0].share_token; marketing = rows[0].marketing_agreed; duplicate = true;
    } else {
      await sql`insert into diagnosis_consent_logs (submission_id, terms_agreed, marketing_agreed) values (${d.submission_id}, true, ${d.marketing_agreed})`;
    }

    const site = process.env.SITE_URL || 'https://baegoat.com';
    return NextResponse.json({
      ok: true, submission_id: d.submission_id, duplicate, share_token: token,
      result_url: `${site}/diagnosis/r/${token}`, marketing_agreed: marketing,
      received_at: new Date().toISOString(),
    });
  } catch (e) {
    console.error('[diagnosis/submit]', e);
    return NextResponse.json({ ok:false, error:'INTERNAL' }, { status:500 });
  }
}
```

> Vercel 정적 배포용 `api/diagnosis/submit.ts`: 위 `POST` 함수 본문을 `export default async function handler(req: Request) { if (req.method !== 'POST') return new Response('Method Not Allowed', { status: 405 }); ... }`로 감싸고 `NextResponse.json(...)` → `Response.json(...)`로 바꾼다. `zod`는 Vercel Functions에서 바로 import 가능(의존성 추가).

### 4.4 결과 조회·공유·재진입 토큰

- **토큰**: `share_token = 'st_' + 16바이트 랜덤 hex` (128비트, 추측 불가). bearer성 토큰이므로 링크를 아는 사람은 결과를 볼 수 있다(닉네임·응답·유형 정도만 노출, PII 최소화). 결과 페이지는 `robots noindex` + `Referrer-Policy: no-referrer`.
- **재진입(알림톡/이메일 링크)**: `GET /api/diagnosis/result/:token` →
  ```json
  {
    "ok": true,
    "submission_id": "b1f0c1a2-…",
    "created_at": "2027-01-01T03:00:00Z",
    "draft": { "moment": "airport", "q1": "c", "q2": "c", "q3": "a", "sense": "unsure", "name": "민지", "wish": "공항에서 창가 자리를 부탁하고 싶어요" },
    "score": 2, "blocker_type": "sentence", "share_token": "st_…"
  }
  ```
  존재하지 않으면 404 `{ok:false,error:'NOT_FOUND'}`.
- **클라이언트 재진입**: 랜딩 `init()` 첫머리에서 `location.pathname`이 `/diagnosis/r/<token>`이거나 쿼리 `?r=<token>`이면 fetch → 성공 시:
  ```js
  state.draft = { moment: r.draft.moment, q1: r.draft.q1, q2: r.draft.q2, q3: r.draft.q3,
                  sense: r.draft.sense, name: r.draft.name, wish: r.draft.wish || '' };
  saveDraft(); state.step = STEPS.length - 1; showResult();
  ```
  결과지의 결과는 `renderResult()`가 `state.draft`만으로 그리므로 추가 렌더 코드가 필요 없다. (실패 시 랜딩으로 부드럽게 안내: "결과지를 찾을 수 없어요. 다시 진단해 볼까요?")
- 공유 버튼(선택): 결과지에 "결과지 링크 복사"를 추가하려면 `navigator.share`/`clipboard.writeText(result_url)` — 카피 추가는 이번 범위 밖(필요 시 별도 승인).
- 만료: 예 90일(`created_at + interval '90 days'` 이후 410). 정책에 맞게 선택.
- **알림톡/메일 발송에 `result_url` 사용** → Day 0 결과지 링크로 재진입.

### 4.5 UTM·`baegoat-xxxxxx`·`fbclid` 캡처 (클라이언트)

`index.html` `init()` 맨 처음에 `captureAttrib()`을 호출하고, 함수는 `var DRAFT_KEY` 아래에 둔다.

```js
var ATTRIB_KEY = 'baegoat-attrib-v1';
function captureAttrib(){
  try {
    var cur = {};
    try { cur = JSON.parse(sessionStorage.getItem(ATTRIB_KEY) || '{}') || {}; } catch(e){ cur = {}; }
    var qs = new URLSearchParams(location.search);
    ['utm_source','utm_medium','utm_campaign','utm_content','utm_term','baegoat','fbclid','gclid'].forEach(function(k){
      var v = qs.get(k);
      if (v) cur[k] = String(v).slice(0, 200);
    });
    if (!cur.referrer && document.referrer) cur.referrer = document.referrer.slice(0, 500);
    if (!cur.landing_path) cur.landing_path = location.pathname;
    if (!cur.ts) cur.ts = Date.now();
    sessionStorage.setItem(ATTRIB_KEY, JSON.stringify(cur));
  } catch(e){}
}
```

- `?baegoat=baegoat-7xk2m9` 처럼 캠페인 코드가 오면 `utm.baegoat`으로 저장(`utm_content`에 함께 들어오면 둘 다 보존). `baegoat-xxxxxx`는 리타깃팅·콘텐츠별 성과 분석용 키이므로 **광고 URL·리다이렉트·카카오 `state`에서 절대 떼지 않는다.**
- 카카오 **리다이렉트 방식**이면 `state = base64url(JSON.stringify({ sid: getSid(), b: attrib.baegoat }))`를 `Kakao.Auth.authorize`에 넘기고 콜백에서 복원·검증(HMAC `SESSION_SECRET` 서명 권장: `state = sid + '.' + hmac(sid + '.' + b)`). 같은 오리진 리다이렉트라 `sessionStorage`는 유지되지만, 다른 도메인 콜백이면 state로 복원한다.
- `history.replaceState`로 쿼리를 지우더라도 **캡처 이후에만** 지운다. (지우지 말고 그대로 두는 것을 권장.)
- GTM을 쓴다면 GTM의 URL 파라미터 변수로도 읽히므로 UTM을 유지해야 한다.

**선택: 서버 `GET /api/diagnosis/stats` 응답(참여 수 갱신용, §7.3)**

```json
{ "ok": true, "participants": 2286, "completion_rate": 0.71, "as_of": "2026-12-31" }
```

```sql
-- participants: DB 벽 제출(=행) 수
select count(*)::int as participants from diagnosis_submissions;
-- completion_rate("10명 중 7명(71%) 끝까지 완주")의 정의는 팀 확정 필요:
--   예) 완주 = 제출(submitted) / 시작 = diagnosis_start 이벤트 수  → GA4에서 계산해 stats API가 반환
--   또는 간단히 '결과지까지 본 비율' 등으로 정의를 고정하고 stats API 응답에 명시
```

---

## 5. 카카오 1탭(로그인·채널 추가·수신 동의) · DB 벽 실연동

### 5.1 현재 코드(스텁) 위치

- 마크업: `wallHTML()` (1429행~) — `#agreeTerms`([필수] 서비스 이용약관), `#agreeMarketing`([선택] 마케팅·카카오톡 채널 수신 동의), `#btnKakao`(초기 disabled), `#btnKakaoLabel`, `#btnEmailDemo`/`#emailBox`/`#emailInput`.
- 동작: `bindWall()` (1609행) — `#agreeTerms` change → `btn.disabled = !terms.checked` / `.ready` 토글. `#btnKakao` click → label "카카오 연결 중…" → **`setTimeout(function(){ showResult(); }, 520)` 스텁**. 이 520ms 스텁을 실제 제출 흐름으로 교체한다.

### 5.2 동의 항목 ID 매핑 (카카오디벨로퍼스 기준)

| 화면 체크박스 | 처리 | 카카오 동의항목 ID / API | 필수 여부 | 비고 |
|---|---|---|---|---|
| `[필수] 서비스 이용약관 동의` (`#agreeTerms`) | 서비스 자체 약관(카카오 동의 아님) | — (약관 링크 `/terms`, `/privacy` §7.2) | 필수 | 체크돼야 `#btnKakao` 활성화(현재 로직 유지) |
| 카카오 로그인(닉네임) | 카카오 로그인 scope | `profile_nickname` | **필수 동의**로 설정 | 응답 `properties.nickname` → `nickname`(닉네임을 비워뒀을 때만 채움, 사용자가 입력한 이름 우선) |
| `[선택] 마케팅·카카오톡 채널 수신 동의` (`#agreeMarketing`) — 알림톡/메시지 수신 | 카카오 로그인 scope `talk_message` ("카카오톡 메시지 전송") | `talk_message` | **선택 동의** | **[선택] 체크 시에만 scope에 포함**. 카카오 콘솔에서 [선택 동의]·사용 권한 신청(비멤버 제공) 필요. 미동의 시 scope에서 제외하고 마케팅 발송 대상에서 제외 |
| `[선택]` — 카카오톡 채널 추가(친구) | 카카오톡 채널 간편 추가 `Kakao.Channel.followChannel({ channelPublicId })` | JS SDK `Kakao.Channel.followChannel` (또는 `addChannel` 브리지) | 선택 | 로그인 서비스이므로 호출 전 `Kakao.Auth.setAccessToken(accessToken)` 필요. **호출 결과가 없으면** `GET https://kapi.kakao.com/v2/api/talk/channels`(JS: `Kakao.API.request({url:'/v1/api/talk/channels'})`, 동의항목 `plusfriends`)로 실제 친구 여부 확인 → `channel_friend boolean` 저장. `plusfriends`는 [필수 동의]만 가능(앱에 카카오톡 채널 연결). |
| (대안) 카카오싱크 동의 화면에 채널 추가 노출 | 앱의 대표 채널 설정 + 카카오싱크 | 동의 화면의 [카카오톡 채널 추가] 항목(선택) | 선택(강제 불가) | 카카오싱크를 쓰면 로그인 동의 화면에서 약관·채널 추가를 함께 받는다. 채널 추가는 필수 동의로 강제할 수 없다. |

> 정확한 동의항목 ID·동의 단계는 카카오디벨로퍼스 콘솔 `[카카오 로그인] > [동의항목]`에 표시되는 **ID**를 기준으로 한다. `talk_message`는 쿼터/권한 신청 전에는 멤버 대상 제한이 있을 수 있다.

### 5.3 연동 흐름 (권장: JS SDK 팝업 로그인 — 정적·Next 모두 적용 쉬움)

1. **SDK 로드** (`</body>` 앞 또는 `<head>` `defer`):
   ```html
   <script src="https://t1.kakaocdn.net/kakao_js_sdk/2.7.4/kakao.min.js"
           integrity="sha384-<콘솔에서 받은 해시>" crossorigin="anonymous"></script>
   ```
   `init()`에서 `Kakao.init(KAKAO_JS_KEY)` (`Kakao.isInitialized()` 확인). JavaScript 키·SDK 도메인(`https://baegoat.com`, 로컬 `http://localhost:8080`)을 카카오 콘솔에 등록한다.
2. **사용자 클릭** (`#btnKakao`, `bindWall()` 안):
   ```js
   btn.addEventListener('click', function(){
     if (btn.disabled) return;
     var marketing = !!(document.querySelector('#agreeMarketing') && document.querySelector('#agreeMarketing').checked);
     btn.disabled = true; btn.classList.remove('ready'); btn.classList.add('connecting');
     document.querySelector('#btnKakaoLabel').textContent = '카카오 연결 중…';
     var scope = 'profile_nickname' + (marketing ? ', talk_message' : '');   // [선택] 미동의면 talk_message 제외
     Kakao.Auth.login({
       scope: scope,
       success: function(auth){
         var token = auth.accessToken;
         Kakao.API.request({ url: '/v2/user/me' })
           .then(function(me){ return submitDiagnosis({ access_token: token }, me); })
           .catch(function(){ return submitDiagnosis({ access_token: token }, null); });
         if (marketing) {
           // 채널 간편 추가(선택). 실패해도 결과지엔 영향 없음
           Kakao.Auth.setAccessToken(token);
           Kakao.Channel.followChannel({ channelPublicId: KAKAO_CHANNEL_PUBLIC_ID }).catch(function(){});
         }
       },
       fail: function(err){ onKakaoFail(err); }   // 아래 5.4
     });
   });
   ```
   - `submitDiagnosis(kakao, me)`:
     ```js
     function submitDiagnosis(kakao, me){
       var payload = buildSubmitPayload(kakao);
       if (me && me.properties && me.properties.nickname && !String(state.draft.name||'').trim()) {
         state.draft.name = String(me.properties.nickname).slice(0, 12); saveDraft();
       }
       return fetch('/api/diagnosis/submit', {
         method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(payload)
       }).then(function(res){ return res.json().then(function(j){ return { status: res.status, body: j }; }); })
         .then(function(r){
           if (r.status === 200 && r.body && r.body.ok) {
             state.resultMeta = r.body;            // share_token / result_url 저장(선택)
             track('db_submit', {                    // §6 — 성공 시에만
               situation: payload.situation, score: payload.score, blocker_type: payload.blocker_type,
               marketing_agreed: payload.marketing_agreed, duplicate: !!r.body.duplicate
             });
             clearTimeout(state.timer);
             showResult();
             return;
           }
           throw new Error((r.body && r.body.error) || ('HTTP ' + r.status));
         })
         .catch(onKakaoFail);
     }
     ```
   - **리다이렉트 방식**(서버 콜백 `/api/kakao/callback`으로 토큰 교환):
     `Kakao.Auth.authorize({ redirectUri: SITE_URL + '/api/kakao/callback', scope: 'profile_nickname[, talk_message]', state: signedState })` → 콜백에서 `POST https://kauth.kakao.com/oauth/token`(grant_type=authorization_code, client_id=KAKAO_REST_API_KEY, redirect_uri, code, client_secret) → `GET https://kapi.kakao.com/v2/user/me` → 사용자 정보를 1회용 코드(예: `kakao_pending` 서명 토큰, 5분 만료)에 담아 `{SITE_URL}/diagnosis?kakao_pending=<token>&r=…`로 리다이렉트 → 클라이언트는 `kakao_pending`을 `POST /api/diagnosis/submit`에 `kakao_pending`으로 보내고 서버가 검증 후 저장. (state에는 `sid`·`baegoat` 코드를 서명해 복원.) Next.js 기존 백엔드가 있으면 이 방식이 보안·서버 검증에 유리하다.
3. **서버**: `kakao.access_token`을 `https://kapi.kakao.com/v2/user/me`로 검증 → `id`(회원번호)와 `properties.nickname` 획득 → `kakao_user_id`, `kakao_nickname` 저장. 토큰은 **저장하지 않는다**(필요 시 `kakao_user_id`만).
4. **응답 200** → 클라이언트 `track('db_submit')` → `showResult()`. 결과지는 `state.draft`로 즉시 렌더(서버 응답 대기 아님).
5. **성공 후**: `#agreeMarketing` 체크값과 카카오 `talk_message` 동의 여부는 `marketing_agreed`로 저장. 알림톡 시퀀스(Day 0~5)는 `marketing_agreed=true`이고 카카오 연결이 확보된 행만 발송 대상으로 한다.

### 5.4 `[선택]` 미동의 보장 · 실패 fallback

- **`[선택]` 미동의여도 결과지 정상 노출**:
  - scope에서 `talk_message`를 빼고 `profile_nickname`만 요청 → 로그인·제출 정상 진행 → `showResult()`.
  - 서버는 `marketing_agreed=false`를 그대로 저장하고 200을 반환(로직 분기 없음).
  - `Kakao.Channel.followChannel()`도 호출하지 않는다.
  - `[선택]` 체크를 풀어도 `#btnKakao`는 활성화 상태 유지(현재 `bindWall()`은 `#agreeTerms`만 본다 — 유지).
  - 문구(`consent-help`): "[필수]에 동의하면 카카오로 결과를 받을 수 있어요. [선택]에 동의하지 않아도 결과는 그대로 보내드려요." — 그대로 유효.
- **실패 fallback** (`onKakaoFail(err)`):
  1. `#btnKakaoLabel`을 원래 문구("카카오로 1초 만에 리포트 받기")로 되돌리고 `btn.disabled=false`, `.connecting` 제거(재시도 가능).
  2. `#emailBox`를 열고(`#btnEmailDemo` 클릭과 같은 상태) `#emailInput` 포커스 + 안내 토스트: "카카오 연결에 실패했어요. 이메일로 결과지를 받아보세요."
  3. `#emailBox` 제출 → 이메일 형식 검증 → `POST /api/diagnosis/email-fallback` (또는 `/api/diagnosis/submit`에 `kakao:null, email` 포함) → 서버 저장·메일 발송(Resend) → 성공 시 `track('db_submit')` 후 `showResult()`. 이메일 fallback은 `marketing_agreed`와 무관하게 허용하되 `kakao_user_id`는 null.
  4. 사용자가 이메일도 거부하면 결과 화면은 "화면에서만" 볼 수 있는 선택지를 남긴다(현재 `showResult()` 유지). 단, DB 저장 없는 결과는 이후 알림톡·재진입 불가임을 문구로 안내.
  5. 카카오 외 장애(네트워크·500)도 같은 fallback으로 수렴. 429 `RATE_LIMITED`는 "잠시 후 다시 시도해 주세요" 토스트.
  6. Sentry에 `onKakaoFail`/`submitDiagnosis` 예외를 `captureException`(§7.5).

---

## 6. 트래킹 — GA4 + Meta Pixel + 내부 이벤트 4종

### 6.1 공통 `track()` 헬퍼

`var DRAFT_KEY = ...` 아래에 추가:

```js
function track(name, params){
  params = params || {};
  try { if (window.gtag) window.gtag('event', name, params); } catch(e){}
  try {
    if (window.fbq) {
      if (name === 'db_submit') window.fbq('track', 'Lead', params);
      else window.fbq('trackCustom', name, params);
    }
  } catch(e){}
  try { (window.dataLayer = window.dataLayer || []).push({ event: name, ...params }); } catch(e){}
  if (window.__diagDebug) console.log('[track]', name, params);
}
```

- `track()`은 **GA4 이벤트** + **Meta**(`db_submit`만 표준 `Lead`, 나머지 커스텀) + `dataLayer`에 동시에 쏜다.
- GA4 커스텀 파라미터는 관리 → 맞춤 정의 → 맞춤 측정기준에 등록해야 보고서에 나온다: `situation`, `blocker_type`, `score`, `self_sense`, `marketing_agreed`, `entry_point`, `resumed`, `has_wish`, `duplicate`, `utm_source`, `utm_campaign`.
- **동의/프라이버시**: Meta Pixel은 마케팅 목적이므로 `[필수] 약관` 동의 전에는 초기화하지 않는 것을 권장(또는 Consent Mode로 `ad_storage=denied` 후 동의 시 update). GA4는 페이지뷰까지만 기본. `[선택] 마케팅 수신 동의`는 알림톡 수신 동의이므로 트래킹 쿠키 동의와 구분해 문서화한다.

### 6.2 GA4 / Meta Pixel 삽입 (베이스)

`<head>` 상단(혹은 `</body>` 앞)에:

```html
<!-- GA4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX', { send_page_view: true });
</script>

<!-- Meta Pixel -->
<script>
  !function(f,b,e,v,n,t,s){if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};if(!f._fbq)f._fbq=n;
  n.push=n;n.loaded=!0;n.version='2.0';n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];s.parentNode.insertBefore(t,s)}(window,
  document,'script','https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'XXXXXXXXXXXXXXX');
  fbq('track', 'PageView');
</script>
```

(Vercel/CF 정적이면 위 그대로, Next.js면 `next/script`(`strategy="afterInteractive"`)로 같은 코드 삽입 + `NEXT_PUBLIC_GA4_ID`, `NEXT_PUBLIC_META_PIXEL_ID` 환경변수 치환.)

### 6.3 이벤트 4종 — 정확한 트리거·삽입 위치·파라미터

| 이벤트 | 언제(정확한 위치) | 삽입 코드 | 파라미터 |
|---|---|---|---|
| `diagnosis_start` | 랜딩 CTA 클릭. `init()` → `$('#btnLandingCta').addEventListener('click', function(){ ... })` **핸들러 첫 줄**(`clearTimeout(revealAutoTimer); goStep(resumeIndex());` 앞). (참고: 랜딩 후기/티저 클릭은 아님) | `track('diagnosis_start', { entry_point: 'landing_cta', resumed: resumeIndex() > 0 });` | `entry_point`("landing_cta"), `resumed`(bool, 중간 이어하기 여부) |
| `quiz_q3_complete` | 실전 3문항 마지막 응답. `pickOption(step, value)` 안 — `state.draft[step.key] = value; saveDraft();` 직후, `if (step.key === 'q3')`일 때. (자동 진행 2,100ms 타이머 `if (step.auto){...}`보다 먼저) | `if (step.key === 'q3'){ var g3 = grade(state.draft); track('quiz_q3_complete', { situation: g3.mk, q1: state.draft.q1, q2: state.draft.q2, q3: state.draft.q3, score: g3.correctCount, blocker_type: g3.archKey }); }` | `situation`, `q1`, `q2`, `q3`, `score`(0~3), `blocker_type` |
| `wall_view` | DB 벽 렌더. `renderStep()` 안 `if (step.kind === 'wall'){ body.innerHTML = wallHTML(); bindWall(); }`의 `bindWall();` 다음 줄 | `var gw = grade(state.draft); track('wall_view', { situation: gw.mk, score: gw.correctCount, blocker_type: gw.archKey, self_sense: state.draft.sense || null, has_wish: !!String(state.draft.wish || '').trim() });` | `situation`, `score`, `blocker_type`, `self_sense`, `has_wish`(bool) |
| `db_submit` | **서버 저장 성공(200 `ok:true`) 직후**. `bindWall()`의 `#btnKakao` 클릭 핸들러 안 — `submitDiagnosis()`가 200을 받아 `showResult()`를 호출하기 **직전**(§5.3 코드 참조). 실패·스텁·이메일 실패에는 쏘지 않는다 | `track('db_submit', { situation: payload.situation, score: payload.score, blocker_type: payload.blocker_type, marketing_agreed: payload.marketing_agreed, duplicate: !!r.body.duplicate, utm_source: payload.utm.source || null, utm_campaign: payload.utm.campaign || null });` | `situation`, `score`, `blocker_type`, `marketing_agreed`, `duplicate`, `utm_source`, `utm_campaign` |

- **GA4 → Meta 매핑 요약**: `diagnosis_start` = Custom, `quiz_q3_complete` = Custom(또는 `view_item` 류 아님—커스텀 유지), `wall_view` = Custom(리타깃팅 쓰면 `ViewContent` 고려), `db_submit` = **`Lead`**(전환 최적화). GA4의 `generate_lead`와 Meta `Lead`를 같은 시점에 쏘려면 `track()`의 db_submit 분기에서 `gtag('event','generate_lead', params)`를 추가로 호출해도 좋다.
- **중복 발화 방지**: `diagnosis_start`는 CTA 클릭마다(재진입 포함) 발생이 의도된 정의. `quiz_q3_complete`는 답을 바꿔 다시 고를 때마다 호출될 수 있음 → `state.draft`에 `q3_tracked`를 두거나 `sessionStorage` 1회 플래그로 막고 싶으면 추가(정의는 팀 결정: 기본은 응답 확정 시마다).

---

## 7. 프로덕션 품질·보안·법무 체크리스트

### 7.1 메타태그 · OG · Twitter Card · canonical

현재 `<head>`에 `title`, `viewport`, `theme-color`, `color-scheme`만 있다. 아래를 추가한다(도메인·경로 확정 후):

```html
<link rel="canonical" href="https://baegoat.com/diagnosis">
<meta name="description" content="3문항이면 30초. 원어민이 들으면 표정이 굳는 순간을 짚어주는 배곳 영어 막힘 유형 진단.">
<meta property="og:type" content="website">
<meta property="og:site_name" content="배곳">
<meta property="og:locale" content="ko_KR">
<meta property="og:title" content="배곳 · 30초 영어 막힘 유형 진단">
<meta property="og:description" content="원어민이 들으면 표정이 굳는 순간을 짚어주는 3문항 진단. 30초면 내 영어 막힘 유형을 알 수 있어요.">
<meta property="og:url" content="https://baegoat.com/diagnosis">
<meta property="og:image" content="https://baegoat.com/diagnosis/assets/og-diagnosis-1200x630.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="배곳 30초 영어 막힘 유형 진단 — AI로 생성한 가상의 영어 코치와 제목">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="배곳 · 30초 영어 막힘 유형 진단">
<meta name="twitter:description" content="3문항 30초, 내 영어 막힘 유형 찾기">
<meta name="twitter:image" content="https://baegoat.com/diagnosis/assets/og-diagnosis-1200x630.jpg">
```

- **OG 이미지 생성**: `assets/og-diagnosis-1200x630.jpg` (1200×630, ≤300KB) — 히어로 이미지 + 타이틀 "영어막힘진단" 합성. 아직 없으므로 배포 전 만들어 넣는다(카카오톡·X 공유 썸네일).
- 결과지 공유 페이지(`/diagnosis/r/:token`)는 `<meta name="robots" content="noindex,nofollow">` + `og:title`에 개인 닉네임 노출 금지.

### 7.2 약관·개인정보처리방침 링크 (법무 필수)

현재 `wallHTML()`의 동의 라벨은 링크 없는 텍스트다. 배포 전 반드시 링크를 건다(새 탭, `rel="noopener"`).

```html
<label class="chk">
  <input type="checkbox" id="agreeTerms">
  <span class="chk-box" aria-hidden="true"></span>
  <span class="chk-text"><b>[필수]</b> <a class="terms-link" href="/terms" target="_blank" rel="noopener">서비스 이용약관</a> 및 <a class="terms-link" href="/privacy" target="_blank" rel="noopener">개인정보처리방침</a> 동의</span>
</label>
```

- `a.terms-link`에 기존 팔레트에 맞는 스타일(예: `color:var(--rose-2); text-decoration:underline; text-underline-offset:2px`) 추가. 링크 클릭이 체크박스 토글을 유발하지 않도록 `label` 클릭 핸들러에서 `e.target.closest('a')`면 `preventDefault` 하지 말고 체크 토글만 막는다(`label` 기본 동작은 링크 이동을 우선함 — 브라우저별 확인 필요, 필요하면 링크를 `label` 밖으로 이동).
- **개인정보보호법(PIPA) 포인트**: 필수(서비스 제공: 닉네임·진단응답·자기체감 등) / 선택(마케팅·카카오톡 채널 수신)을 **구분해 동의**받아야 한다. 현재 UI는 `[필수]` 1개 + `[선택]` 1개 구조라 요건을 충족하지만, **`[필수] 개인정보 수집·이용 동의`를 별도 체크 항목으로 두는 것이 가장 안전**하다(법무 검토 후 `#agreePrivacy` 추가 여부 결정; 추가 시 `#btnKakao.disabled = !(terms.checked && privacy.checked)`).
- 개인정보 수집 항목·목적·보존기간·파기·제3자 처리(카카오), 처리 위탁(Vercel/Cloudflare, Supabase/Neon, Resend, Sentry)을 `/privacy`에 기재하고 `.fine`(수집 항목·이용 목적 보기) 문구와 일치시킨다.
- 랜딩 footer(`.landing-foot`)에도 `이용약관 · 개인정보처리방침 · 문의(ceo@zeroxflow.com)` 링크 줄을 추가.
- **`[선택]` 미동의 시에도 서비스(결과지) 정상 제공** — 이미 UI·문구로 보장, 서버·프런트 로직도 유지.

### 7.3 실측 참여 수 `2,286명` 갱신 방식

현재 하드코딩 위치(2곳) + 파생 문구:
- `.proof-main strong` → `2,286`
- `.proof-sub strong` → `10명 중 7명(71%)`, `.proof-bar i { width:71% }`, `aria-label="완주율 71%"`, `.proof-src` → `배곳 실측 DB · 12.31`
- `.cta-proof` → `2,286명이 막힌 지점을 찾아갔어요` (pulse-dot span 뒤 텍스트)

**갱신 원칙**: 광고 문구를 위한 추정치 금지 — **DB 실측값만** 사용한다.
- (권장) **런타임**: `GET /api/diagnosis/stats` → `{participants, completion_rate, as_of}` → 아래 스크립트로 교체(값이 없거나 실패하면 HTML의 하드코딩 값 유지).
  ```js
  function renderLiveStats(s){
    if (!s || !s.participants) return;
    var txt = Number(s.participants).toLocaleString('ko-KR');
    $$('.proof-main strong').forEach(function(el){ el.textContent = txt; });
    var cta = document.querySelector('.cta-proof');
    if (cta) cta.innerHTML = '<span class="pulse-dot" aria-hidden="true"></span>' + txt + '명이 막힌 지점을 찾아갔어요';
    if (typeof s.completion_rate === 'number') {
      var pct = Math.round(s.completion_rate * 100);
      var sub = document.querySelector('.proof-sub strong');
      if (sub) sub.textContent = '10명 중 ' + Math.round(pct/10) + '명(' + pct + '%)';
      var bar = document.querySelector('.proof-bar'); var fill = document.querySelector('.proof-bar i');
      if (fill) fill.style.width = pct + '%';
      if (bar) bar.setAttribute('aria-label', '완주율 ' + pct + '%');
    }
    var src = document.querySelector('.proof-src');
    if (src && s.as_of) src.textContent = '배곳 실측 DB · ' + String(s.as_of).slice(5).replace('-', '.');
  }
  fetch('/api/diagnosis/stats').then(function(r){ return r.json(); }).then(renderLiveStats).catch(function(){});
  ```
- 또는 **빌드 타임** 치환: 배포 파이프라인에서 `select count(*)` 결과로 HTML의 `2,286`/`71%`/`12.31`을 일괄 치환(스냅샷 시점 고정).
- `as_of`(기준일)도 함께 갱신 — `12.31`을 그대로 두고 숫자만 바꾸면 안 된다.
- 참여 수 정의: `diagnosis_submissions` 행 수(=DB 벽 제출 완료)인지, `diagnosis_start` 이벤트 수인지 팀에서 확정. "막힌 지점을 찾아갔어요"는 제출 완료 수가 자연스러움.

### 7.4 `robots.txt` · `sitemap.xml`

`/diagnosis` 랜딩 공개, `/api/`·결과지(`/diagnosis/r/`) 비공개.

```txt
# robots.txt  (https://baegoat.com/robots.txt)
User-agent: *
Allow: /diagnosis
Allow: /diagnosis/
Disallow: /api/
Disallow: /diagnosis/r/

Sitemap: https://baegoat.com/sitemap.xml
```

```xml
<!-- sitemap.xml (해당 사이트맵에 /diagnosis 추가) -->
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://baegoat.com/diagnosis</loc>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
</urlset>
```

- 기존 배곳의 `robots.txt`/`sitemap`이 있으면 새 파일로 덮지 말고 **항목만 추가**한다. `/diagnosis/r/*` 페이지에는 `<meta name="robots" content="noindex">`.

### 7.5 에러 모니터링

- **Sentry** (정적: `https://js.sentry-cdn.com/<key>.min.js` 로더 + `Sentry.init({ dsn, environment, tracesSampleRate: 0.1 })`, Next.js: `@sentry/nextjs` `sentry.client.config.ts`/`sentry.server.config.ts`).
  - 프런트: `window.addEventListener('error')`, `unhandledrejection`, 그리고 `onKakaoFail`·`submitDiagnosis` catch에서 `Sentry.captureException(err, { tags: { flow: 'diagnosis' } })`.
  - 서버: Route Handler catch에서 `console.error` + Sentry capture. 5xx 발생 시 Slack webhook(`SLACK_WEBHOOK_URL`)으로 알림(선택).
  - 개인정보 주의: `sendDefaultPii: false`, nickname/이메일/토큰을 breadcrumb·extra에 넣지 않는다(`beforeSend`로 `access_token`·`email` 제거).
- Uptime: `/diagnosis` 200 + `/api/diagnosis/stats` 200 모니터링(예: Better Stack/Cloudflare Health Checks).
- `console.error` 잔존 0건(현재 없음). 배포 후 실패율·`db_submit` 수·`wall_view` 대비 전환율을 매일 확인.

### 7.6 보안 헤더 · CSP

- 헤더(§2-A `vercel.json` / `_headers`)에 `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`, HSTS. 결과지 페이지는 `Referrer-Policy: no-referrer`.
- **CSP 예시**(카카오 SDK·GA·Meta·Sentry 추가 후):
  ```
  Content-Security-Policy:
    default-src 'self';
    script-src 'self' 'unsafe-inline' https://t1.kakaocdn.net https://www.googletagmanager.com https://connect.facebook.net https://js.sentry-cdn.com https://browser.sentry-cdn.com;
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https://www.google-analytics.com https://www.facebook.com https://*.kakaocdn.net;
    font-src 'self';
    connect-src 'self' https://kauth.kakao.com https://kapi.kakao.com https://www.google-analytics.com https://region1.google-analytics.com https://www.facebook.com https://*.sentry.io;
    frame-src https://kauth.kakao.com https://www.facebook.com;
    media-src 'self';
    base-uri 'self'; form-action 'self'; object-src 'none'; upgrade-insecure-requests
  ```
  - 인라인 스크립트(`index.html`의 IIFE, gtag 등) 때문에 `'unsafe-inline'`이 필요 → 가능하면 nonce/hash로 조이거나 `script-src`의 인라인 허용 범위를 검토. 카카오 SDK가 동적으로 여는 창/iframe 도메인은 실제 테스트 후 조정.
- API 보안: `submit`은 인증 없는 공개 쓰기 엔드포인트 → 검증(zod)·크기 제한(`Content-Length` ≤ 16KB)·rate limit·`origin` 체크(허용 오리진 `https://baegoat.com`, 로컬 dev)·SQL 파라미터 바인딩(위 코드는 tagged template) 필수. `GET result`는 토큰 128비트 랜덤 + rate limit.
- 의존성: `zod`(Next.js 쪽), DB 드라이버만. `npm audit` 고위험 0.

### 7.7 `.view` / `.q-inner` animation `fill:both` — `transform` 잔존 이슈 (CSS 1줄 수정)

**현재 증상(측정 확인됨)**: `@keyframes viewIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}`에 `animation:viewIn .32s ease both`(70행)를 쓰면 애니메이션 종료 후에도 `getComputedStyle(#view-landing).transform`이 `matrix(1, 0, 0, 1, 0, 0)`으로 남는다. `transform`이 있는 조상은 `position:fixed` 자손의 **containing block**이 되므로, 랜딩 안의 고정 CTA `#ctaBar`(`.cta-bar{position:fixed;bottom:0}`)가 뷰포트 하단이 아니라 `#view-landing`(전체 높이 2,459px)의 맨 아래(`y ≈ 2320px`)에 붙는다 → **스크롤 최하단에서만 보이고, 화면 고정이 안 된다.** 같은 이유로 `.q-inner`(224행 `animation:stepIn .34s ease both`)도 `matrix(1,0,0,1,0,0)`이 남아, 그 안의 `position:fixed`인 `.diag-tip`(정답/오답 피드백 팁)이 뷰포트 기준이 아니라 `.q-inner` 기준으로 잡힌다.

**해결 (CSS 2줄, `both` → `backwards`)**:

```css
/* 70행 */  .view{position:relative;z-index:1;animation:viewIn .32s ease backwards}
/* 224행 */ .quiz-body.enter .q-inner{animation:stepIn .34s ease backwards}
```

- `backwards`는 시작 전(지연 구간)에만 `from` 값을 적용하고, 애니메이션이 끝나면 자연 상태(transform 없음)로 돌아간다 → 종료 후 `transform: none`(검증: override 후 computed transform `none`). 지연은 0이라 시각 차이 없음.
- 대안: `to{transform:none}` 대신 키프레임에 transform을 아예 없애고 `opacity`만 애니메이션(`viewIn{from{opacity:0}to{opacity:1}}`, `stepIn`도 동일)하면 `both`여도 containing block이 생기지 않는다. **권장: `backwards`(2줄 수정)만 적용**하고, 수정 후 390×844에서 `#ctaBar`가 `bottom: 0`(뷰포트 하단, safe-area 포함)에 고정되는지, `.diag-tip`이 화면 상단 `66px + safe-area`에 뜨는지 확인한다.
- 이 수정은 레이아웃(여백·스크롤 높이)을 바꾸지 않고 fixed 기준만 바로잡는다. 수정 전후 스크린샷 비교로 확인.

### 7.8 `AI 생성 인물` 안내 문구 위치

1. **랜딩 footer** `.landing-foot`에 추가(기존 `.proto-note` 아래, `.brand-foot` 위):
   ```html
   <p class="proto-note">본 화면의 인물 이미지·영상은 AI로 생성한 가상 인물이며 실제 인물과 무관합니다.</p>
   ```
2. **히어로 `<img alt>` / `<video aria-label>`**: "AI로 생성한 가상의 배곳 영어 코치 …" (§3.2).
3. **결과지 footer**(선택): 결과지는 인물 이미지가 없으므로 불필요.
4. **OG 이미지 alt**: §7.1 문구.
5. 영상 교체 시 랜딩 footer 문구를 "인물 이미지·영상"으로 유지(현재 카피 "본 화면의 인물 이미지·영상은…" — 영상 없을 때는 "인물 이미지"만으로 시작해도 됨).

### 7.9 성능·접근성 점검

- 폰트: `assets/serif-kr.woff`(170KB) `font-display:swap` 유지 + `<link rel="preload" href="assets/serif-kr.woff" as="font" type="font/woff" crossorigin>` 추가(선택, woff2 변환 시 ~60-90KB로 감소).
- 히어로 이미지 `<img ... fetchpriority="high" decoding="async">` (LCP). `<video>`는 `preload="metadata"` + `poster`.
- 스텝 아트 3장은 동적 삽입 시 `loading="lazy" decoding="async"`(현재 `artStage()`의 `<img src=... alt="" width="900" height="900" draggable="false">`에 추가 가능, 첫 스텝 아트가 바로 보여야 하므로 `moment` 스텝은 eager).
- 접근성: 터치 타깃 ≥44px(현재 `opt` 52~54px, `.chk` 44px, `.rev-btn` 44px — 유지), `:focus-visible` 아웃라인 유지, `prefers-reduced-motion` 규칙(`@media (prefers-reduced-motion: reduce)`) 유지 + 영상 정지(§3.4). `aria-label`·`aria-live`(퀴즈 영역 `aria-live="polite"`) 유지.
- Lighthouse 모바일 목표: Performance ≥ 85(영상 추가 후 재측정), Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 95.

---

## 8. Claude Code 실행 순서 (위에서 아래로, 각 단계 완료 기준 포함)

1. **아키텍처 확정 및 파일 배치** (§2): A 정적(Vercel/CF) 또는 B Next.js `/diagnosis` 선택 → 폴더·환경변수·`vercel.json`/`_headers` 생성. 기준: `python3 -m http.server`로 로컬 200, 자산 로드, 콘솔 에러 0.
2. **메타/OG/파비콘/canonical + robots/sitemap** (§7.1, §7.4): OG 이미지 `assets/og-diagnosis-1200x630.jpg` 생성·배치, `favicon.ico`(32×32)·`apple-touch-icon.png`(180×180) 추가, `<head>` 메타 삽입. 기준: 카카오톡/X 공유 디버거에서 썸네일 표시.
3. **히어로 영상 교체(파일 준비 시)** (§3): `assets/hero-coach-loop.mp4`(3~5MB, 무음, faststart) 넣고 §3.2 마크업 + §3.3 페이드 + §3.4 폴백 스크립트. 영상 미준비면 `<img>` 유지하고 건너뜀. 기준: 390×844에서 autoplay, `prefers-reduced-motion`에서 정지·poster, 파일 없을 때 `<img>`로 정상.
4. **트래킹 베이스 + 4이벤트** (§6): GA4/Meta 스니펫, `track()` 헬퍼, §6.3 삽입 위치 4곳. 기준: GA4 DebugView에서 `diagnosis_start → quiz_q3_complete → wall_view → db_submit` 순서 확인, Meta 이벤트 관리자에서 `Lead` 수신.
5. **UTM 캡처** (§4.5): `captureAttrib()` + `init()` 호출 + `resetSid` 연결. 기준: `?utm_source=ig&baegoat=baegoat-test`로 진입 → 콘솔에서 `sessionStorage['baegoat-attrib-v1']` 확인.
6. **DB 마이그레이션 + submit/result/stats API** (§4.2~4.4): SQL 적용, Route Handler 구현, `buildSubmitPayload()`·`submitDiagnosis()` 작성. 기준: curl 200 + DB 행 1개 + 같은 `submission_id` 재요청 시 `duplicate:true`·행 1개 유지(중복 제출 방지) + `marketing_agreed=false`도 200 + `terms_agreed:false` 400.
7. **카카오 1탭 연동 + fallback** (§5): SDK 로드·init, `bindWall()`의 520ms 스텁 제거 → `Kakao.Auth.login(scope)` → `/v2/user/me` → submit → 성공 시 `track('db_submit')` → `showResult()`. `[선택]` 미체크 시 `talk_message` 미포함·정상 결과. 실패 시 이메일 fallback(`#emailBox`)·재시도. 기준: ① 필수만 체크→카카오 로그인→결과지+DB 저장 ② 선택 체크→동일+`marketing_agreed=true` ③ 카카오 취소/차단→이메일 fallback ④ 중복 클릭 시 1행.
8. **결과 재진입 토큰** (§4.4): `GET /api/diagnosis/result/:token`, `/diagnosis/r/:token`(또는 `?r=`) 복원 → `showResult()`. 기준: 결과 URL 재방문 시 동일 결과지 표시, `noindex`.
9. **CSS `both` → `backwards` 2줄 수정** (§7.7): 기준: 390×844에서 `#ctaBar`가 뷰포트 하단 고정(스크롤 위치 무관), `.diag-tip`이 상단 고정. 스크린샷 전후 비교.
10. **약관/방침 링크 · AI 고지 · 참여 수 라이브 갱신** (§7.2, §7.3, §7.8): 기준: 링크 동작, stats API로 `2,286`·`71%`·기준일 치환, footer AI 문구 노출.
11. **운영 안전망** (§7.5, §7.6): Sentry, CSP/보안 헤더, rate limit, Slack 5xx 알림. 기준: 의도적 에러가 Sentry에 잡히고 PII(토큰·이메일) 미포함.
12. **최종 QA**:
    - 390×844 모바일: 전 스텝 `scrollWidth === 390`, `moment` 스텝 1화면(844) 유지, 콘솔 에러 0, 깨진 이미지 0.
    - 1440 데스크톱: 옆면 장식(`.side-deco`), `--col:480px` 중앙 정렬 유지.
    - 실제 폰(iOS Safari/Android Chrome)에서 카카오 로그인·리다이렉트·알림톡 수신 1건 테스트.
    - `grep` 체크: 내부 전용 식별자(`#drawer`, `#btnMemo`, `CMP_ROWS`, `openDrawer`) 0건 유지, `TODO` 처리 내역 확인.
    - 제거한 내부 요소(설계 메모 드로어·메모 버튼)가 되살아나지 않았는지 확인.

---

## 9. 부록 — 원본과의 차이(이미 클린업된 항목)

이 패키지는 `mini-apps/baegoat-english-blocker-proto/` 원본을 복사해 **외부 배포용으로 다음만 정리**한 스냅샷이다(원본은 미수정):

- 이름 입력 placeholder의 개인 예시 이름 → `예: 민지`.
- 내부 전용 설계 메모 드로어(`#drawer`, `CMP_ROWS`, 경쟁 서비스 비교표, v3/v3.1/v3.2 작업 이력, `#btnMemo` 버튼, 관련 CSS·JS `openDrawer`/`closeDrawer`/`renderCmp`) 전부 제거.
- 데모 표기 문구(`데모`, `RESULT PREVIEW · DEMO`, `(데모)` 라벨)를 베타/체험 안내 + `TODO` 주석으로 정리(`#btnEmailDemo`는 라벨만 "이메일로 받기"로, 동작은 스텁 유지).
- 자산 경로 `assets/` 접두사(`@font-face serif-kr.woff`, 히어로 jpg, `ART` webp 3종).
- 히어로 위 `TODO: Higgsfield hero-coach-loop.mp4 교체 슬롯` 주석(현재는 `<img>`로 동작).
- v3.2 카피·18문항·채점/해설·390×844 여백은 100% 그대로(원본과 동일: `moment` 스텝 844px, `wall` 스텝 899px 스크롤 동일).
