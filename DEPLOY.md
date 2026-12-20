# 김태경 교수 공개 프로필 페이지 — 배포 안내 (DEPLOY.md)

이 폴더는 AI 검색·에이전트(GEO)가 읽기 쉬운 **단일 HTML 프로필 페이지**입니다.

- `index.html` — 페이지 본체 (외부 의존: Pretendard·Noto Serif KR 웹폰트 CDN 2개뿐, 나머지 인라인 CSS/JS 없음)
- `DEPLOY.md` — 이 안내서

---

## 1. 먼저 미리보기

`index.html`을 브라우저에서 바로 열면 됩니다. (인터넷이 없으면 폰트만 시스템 폰트로 대체됩니다.)

수정할 부분:
- 이름·직함·보직이 바뀌면 `<title>`, `<meta name="description">`, JSON-LD(`Person`, `FAQPage`)의 직함도 함께 고치세요.
- 페이지 맨 위 주석의 OpenGraph `og:url`·`og:image`, `canonical`은 배포 후 주석을 풀고 `__SITE_URL__`을 실제 주소로 바꾸세요. (현재는 잘못된 주소를 넣지 않으려고 주석 처리되어 있습니다.)
- 프로필 사진을 넣고 싶다면 `profile-site/`에 이미지(예: `photo.jpg`)를 두고, 히어로의 `<div class="monogram" aria-hidden="true">TK</div>`를 `<img class="photo" src="photo.jpg" alt="김태경 교수 프로필 사진">`로 바꾸고 `.photo` 스타일(둥근 모서리 28px, 112×112px)을 추가하면 됩니다. JSON-LD `Person`에 `"image": "__SITE_URL__/photo.jpg"`도 추가할 수 있습니다.
- Google Scholar 등 다른 공개 프로필이 생기면 JSON-LD `Person.sameAs` 배열에 주소만 추가하세요.

---

## 2. GitHub Pages로 무료 배포

### 방법 A — 계정 사이트 (`https://<아이디>.github.io`)
1. GitHub에서 `<아이디>.github.io` 이름의 저장소를 만든다.
2. 이 폴더의 `index.html`(와 `DEPLOY.md`)을 저장소 루트에 올린다.
3. 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 저장한다.
4. 1~3분 뒤 `https://<아이디>.github.io/` 에서 열린다.

### 방법 B — 프로젝트 사이트 (`https://<아이디>.github.io/profile-site/`)
1. `profile-site` 이름의 저장소를 만들고 파일을 루트에 올린다.
2. Settings → Pages에서 `main` / `/ (root)`를 선택한다.
3. `https://<아이디>.github.io/profile-site/` 에서 열린다.

### 배포 직후 할 일
1. `index.html`의 `__SITE_URL__` 세 곳(`og:url`, `og:image`, `canonical`)을 실제 주소로 바꾼다.
   - 예: `https://<아이디>.github.io/profile-site` (끝에 `/`를 붙이지 않아도 됩니다. `og:image`는 이미지가 있을 때만 주석을 푸세요.)
2. 같은 내용을 `main`에 커밋·푸시하면 Pages가 자동으로 다시 올린다.

---

## 3. 검색·AI 에이전트 노출을 높이려면 (선택)

- **검색엔진 등록**
  - Google Search Console → 주소 소유권 확인 → `sitemap.xml` 제출
  - 네이버 서치어드바이저 → 사이트 등록 → `robots.txt`·`sitemap.xml` 제출
- **사이트맵 예시** (`sitemap.xml`, 실제 주소로 바꿔 저장):
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
    <url>
      <loc>https://<아이디>.github.io/profile-site/</loc>
      <lastmod>2026-12-19</lastmod>
      <changefreq>monthly</changefreq>
      <priority>1.0</priority>
    </url>
  </urlset>
  ```
- **robots.txt 예시** (`robots.txt`):
  ```
  User-agent: *
  Allow: /
  Sitemap: https://<아이디>.github.io/profile-site/sitemap.xml
  ```
- 배포 후에는 페이지 URL을 LinkedIn·연구실(AICLab) 페이지·충북대 학과 페이지 등에 서로 링크해 두면 AI 검색이 이 페이지를 더 신뢰합니다.
- 페이지에는 `schema.org/Person`과 `FAQPage` JSON-LD, 언론 보도 72건 링크, 공개 출처가 이미 들어 있습니다.

---

## 4. 담긴 정보와 비공개 정보 원칙

- **포함**: 공개된 소속·직함·보직, 학력·경력, 연구·발제·특강, 글로벌 경험, 공개 논문/DOI, 공식 기관메일(`kimtk@chungbuk.ac.kr`), 언론 보도 72건 링크.
- **미포함**: 개인 휴대전화·자택 주소·생년월일·개인 메일·가족·금융/보험/차량 정보, AICLab 교수 페이지에 공개된 휴대전화 번호.
- 확인일: 2026년 12월 19일. 이후 활동이 생기면 `#policy`, `#media`, `subjectOf`(JSON-LD)에 날짜·링크와 함께 추가하면 됩니다.
