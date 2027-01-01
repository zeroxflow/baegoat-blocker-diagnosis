# 배곳 · 30초 영어 막힘 유형 진단 (v3.2)

배곳 30초 영어 막힘 유형 진단 v3.2 정적 체험 페이지입니다. `index.html` 단일 파일(HTML+CSS+JS 인라인)과 `assets/` 자산으로 구성된 순수 정적 사이트이며, GitHub Pages·Vercel·Cloudflare Pages 같은 정적 호스팅에 그대로 올릴 수 있습니다.

## 구성

```
index.html
assets/hero-coach-loop.mp4      히어로 루프 영상 — m1 민준 (무음, 1080×1920, 24fps, 5.04s)
assets/hero-coach-poster.jpg    히어로 poster/폴백 이미지 — m1 민준 (900×1600)
assets/coaches/m2.mp4|m2.jpg    m2 도현 — 5s 1080p 9:16 무음 루프 + 첫 프레임 포스터
assets/coaches/m3.mp4|m3.jpg    m3 지훈
assets/coaches/f1.mp4|f1.jpg    f1 서연
assets/coaches/f2.mp4|f2.jpg    f2 지아
assets/coaches/f3.mp4|f3.jpg    f3 하은
assets/art-situation-v32.webp   상황 스텝 아트
assets/art-quiz-v32.webp        실전 3문항 아트
assets/art-wall-v32.webp        DB 벽 아트
assets/serif-kr.woff            "Baegoat Serif" 폰트
CLAUDE_HANDOFF.md               프로덕션 배포 스펙
```

## 6인 코치 라인업 (`?coach=`)

히어로 코치는 6명(m1~f3) 중 하나를 URL 파라미터 `?coach=` 로 선택합니다. 기본값은 `m1`.
히어로 우측 상단의 원형 썸네일 칩 바로 화면에서 코치를 바꿀 수 있으며, 바뀌면 히어로 영상·포스터,
퀴즈·DB 벽·결과 화면의 작은 코치 아바타가 함께 전환되고 주소의 `?coach=` 값만 `history.replaceState`로
갱신됩니다(다른 쿼리 파라미터·UTM·해시는 보존).

| 코드 | 이름 | 아키타입 | 영상 | 포스터 |
|---|---|---|---|---|
| `m1` | 민준 | 다정·햇살 (남1) | `assets/hero-coach-loop.mp4` | `assets/hero-coach-poster.jpg` |
| `m2` | 도현 | 지적·비즈니스 (남2) | `assets/coaches/m2.mp4` | `assets/coaches/m2.jpg` |
| `m3` | 지훈 | 여행·회화 (남3) | `assets/coaches/m3.mp4` | `assets/coaches/m3.jpg` |
| `f1` | 서연 | 따뜻·초보 (여1) | `assets/coaches/f1.mp4` | `assets/coaches/f1.jpg` |
| `f2` | 지아 | 시크·커리어 (여2) | `assets/coaches/f2.mp4` | `assets/coaches/f2.jpg` |
| `f3` | 하은 | 상큼·또래 (여3) | `assets/coaches/f3.mp4` | `assets/coaches/f3.jpg` |

### 배포 URL

- https://zeroxflow.github.io/baegoat-blocker-diagnosis/?coach=m1 (민준 · 기본값)
- https://zeroxflow.github.io/baegoat-blocker-diagnosis/?coach=m2 (도현)
- https://zeroxflow.github.io/baegoat-blocker-diagnosis/?coach=m3 (지훈)
- https://zeroxflow.github.io/baegoat-blocker-diagnosis/?coach=f1 (서연)
- https://zeroxflow.github.io/baegoat-blocker-diagnosis/?coach=f2 (지아)
- https://zeroxflow.github.io/baegoat-blocker-diagnosis/?coach=f3 (하은)

예: `https://zeroxflow.github.io/baegoat-blocker-diagnosis/?utm_source=ig&coach=f1` → UTM 유지 + 서연 코치.
정의되지 않은 `coach` 값이나 파라미터가 없으면 `m1`으로 표시됩니다.

## 로컬 실행

```bash
python3 -m http.server 8080
# http://localhost:8080/
# http://localhost:8080/?coach=f1
```

## 배포

GitHub Pages를 쓰면 저장소 Settings → Pages에서 `main` 브랜치 `/ (root)`를 선택합니다.

프로덕션 연동(카카오 로그인·DB 저장·이메일 fallback·트래킹·약관 링크)은 `CLAUDE_HANDOFF.md`를 참고하세요.

본 화면의 인물 이미지·영상은 AI로 생성한 가상 인물이며 실제 인물과 무관합니다.
