2027 v1.2 테스트용 수정본 — 운영 배포 전 Preview 확인 필수
기존 저장소에 덮어쓸 파일: index.html, app.js, robots.txt, sitemap.xml, functions/api/latest-posts.js, functions/_middleware.js (신규).
Cloudflare Pages Git 연결 유지. Preview 브랜치에서 먼저 배포. BLOG_CACHE 이름의 KV namespace binding을 Preview 및 Production 각각 설정하면 마지막 정상 RSS를 지속 저장합니다. 미설정 시 지역별 Cache API를 사용하며 만료/퇴거 가능성이 있습니다. 첫 수집부터 실패하면 표시할 데이터가 없습니다.
Preview에서 /api/latest-posts JSON posts 6건, warnings, 최신 날짜, 양쪽 RSS 원문 비교, 페이지 소스 blog-grid 확인. 실제 RSS 접근 실패 시 원인 확인 후 운영 반영 여부 결정. Preview canonical은 운영 URL을 가리킵니다.
로컬 테스트: JS 문법, 모의 RSS 통합/정렬/오류시 KV 복구, HTML 이스케이프, 모델 35개, FAQ 8개, 사례 4개, 이미지 존재 확인. 실제 네트워크 및 Cloudflare HTMLRewriter 실행, Schema.org 외부 검사, 모바일 화면, 색인/AI 인용은 미검증.
