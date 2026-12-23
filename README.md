# 이자카야 미도리 · 1페이지 소개 사이트

여수 웅천 이자카야 미도리의 공식 1페이지 소개 사이트입니다. GitHub Pages로 서비스됩니다.

- 공개 주소: https://midoriyeosu.com/
- 매장 정보: 전라남도 여수시 웅천남4로 17 포레나여수웅천디아일랜드 A동 2층 245·246·247호
- 영업시간: 수~월 15:00~02:00 (라스트오더 01:30) / 매주 화요일 휴무
- 온라인 예약: 15:00~19:00 (네이버 예약 · 캐치테이블 · 카카오톡 예약하기)

## 파일 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 사이트 본문. 스타일·스크립트·구조화 데이터(JSON-LD) 포함 |
| `assets/images/` | 매장 사진 (JPEG 최적화) 및 OG 이미지 |
| `assets/images/showcase/` | 메인 풀스크린 쇼케이스용 대표 메뉴 4종 (WebP 1200px, 알파 마스크) 및 썸네일 |
| `assets/images/space/` | 공간 섹션 사진 6장 (WebP): 오션뷰 룸 야경·낮, 프라이빗 룸, 단체석, 홀 복도·입구 |
| `assets/images/yacht/` | 요트투어 섹션 갤러리 3장과 영상 포스터 (WebP) |
| `assets/yacht-tour.mp4` | 요트투어 영상 (1920×1080, H.264 High, 18.8초, 무음, CRF 20 / 8.3Mbps, 19.6MB, faststart) |
| `assets/yacht-tour-720.mp4` | 모바일(≤760px)용 요트투어 영상 (1280×720, 4.7Mbps, 11MB) |
| `robots.txt` | 크롤러 허용 + 사이트맵 위치 |
| `sitemap.xml` | 검색엔진용 사이트맵 (이미지 포함) |
| `favicon.svg` | 파비콘 |
| `.nojekyll` | GitHub Pages의 Jekyll 처리 비활성화 (파일을 그대로 서비스) |

## 수정할 때

- **영업시간·전화·주소·예약 링크**는 `index.html` 안에서 모두 고쳐야 합니다. 화면 본문 외에도
  ① Google/Open Graph 메타태그, ② `application/ld+json`의 `Restaurant`·`FAQPage`,
  ③ FAQ 아코디언 본문에 같은 값이 들어 있습니다. 셋을 함께 맞춰 주세요.
- **사진 교체**: `assets/images/`의 같은 파일명으로 바꾸면 본문 수정 없이 반영됩니다.
- `index.html`은 빌드 과정 없이 그대로 배포됩니다. 커밋 후 1~2분 안에 반영됩니다.

## 검색·AI 노출(GEO/SEO) 요소

- `Restaurant` 구조화 데이터: 주소·영업시간·휴무·전화·대표 메뉴와 가격·예약 링크·편의시설
- `FAQPage` 구조화 데이터: 화면의 FAQ 7문항과 동일한 내용
- Open Graph / Twitter 카드, canonical, `robots.txt`의 AI 크롤러(GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot 등) 허용
- 시맨틱 HTML(`header`/`main`/`section`/`article`/`footer`), 이미지 대체 텍스트
