# 배곳 · 30초 영어 막힘 유형 진단 (v3.2)

배곳 30초 영어 막힘 유형 진단 v3.2 정적 체험 페이지입니다. `index.html` 단일 파일(HTML+CSS+JS 인라인)과 `assets/` 자산으로 구성된 순수 정적 사이트이며, GitHub Pages·Vercel·Cloudflare Pages 같은 정적 호스팅에 그대로 올릴 수 있습니다.

## 구성

```
index.html
assets/hero-coach-loop.mp4      히어로 루프 영상(무음)
assets/hero-coach-poster.jpg    히어로 poster/폴백 이미지
assets/art-situation-v32.webp   상황 스텝 아트
assets/art-quiz-v32.webp        실전 3문항 아트
assets/art-wall-v32.webp        DB 벽 아트
assets/serif-kr.woff            "Baegoat Serif" 폰트
CLAUDE_HANDOFF.md               프로덕션 배포 스펙
```

## 로컬 실행

```bash
python3 -m http.server 8080
# http://localhost:8080/
```

## 배포

GitHub Pages를 쓰면 저장소 Settings → Pages에서 `main` 브랜치 `/ (root)`를 선택합니다.

프로덕션 연동(카카오 로그인·DB 저장·이메일 fallback·트래킹·약관 링크)은 `CLAUDE_HANDOFF.md`를 참고하세요.

본 화면의 인물 이미지·영상은 AI로 생성한 가상 인물이며 실제 인물과 무관합니다.
