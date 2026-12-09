# billycrew.com — 정적 홈페이지

빌리크루 회사 홈페이지. 빌드 없는 순수 정적 사이트(GitHub Pages 호스팅, 운영비 0원).

## 구조
- `index.html` — 홈 (히어로 / 제품 / 파트너 / 뉴스 미리보기 / 테크 매거진 CTA)
- `about/` — 회사소개(미션·팀·연혁)
- `news/` — 뉴스 목록 + 11건 상세 (billycrew_meta Postgres에서 2026-12-10 마이그레이션)
- `contact/` — 문의 (mailto 기반, 서버 없음)
- `CNAME` — 커스텀 도메인 `billycrew.com`
- 콘텐츠 소스: 기존 `Billy-Crew/billycrew_meta` API + 프론트 폴백 데이터에서 추출.
  생성 스크립트: `~/src/gen_site.py` (일회성 마이그레이션용, 이 repo에 포함 안 함)

## 글 추가 방법
- 뉴스: `news/<slug>.html` 복사와 헤더/푸터 복사-붙여넣기 (템플릿은 기존 페이지 참조)
- 기술 블로그는 별도 repo → `blog.billycrew.com` (Astro, 예정)

## 배포
- GitHub Pages: Settings → Pages → Deploy from branch `main` / `(root)`
- 도메인: DNS에 `billycrew.com` A/ALIAS → `185.199.108.153..111`, `blog` CNAME 별도
