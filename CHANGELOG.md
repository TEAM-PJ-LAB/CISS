# 변경 이력

버전 규칙: 기능을 더하면 가운데 숫자, 버그만 고치면 마지막 숫자를 올립니다. 태그마다 GitHub Release가 만들어집니다.

## v1.3.1 — 2026-11-29

### 수정
- Next.js 15.5.28 → 16.4.6: 15.x에는 수정판이 없는 보안 권고 2건(GHSA-mfr8-8qww-v76h, GHSA-vc7v-qv4w-wrv8, `use cache` 캐시 누출)과 Next에 묶인 PostCSS 권고(high) 해소 — `npm audit` 2건 → 0건
- Next 16에서 `middleware` 파일 규칙이 폐기 예정이라 `src/middleware.server.ts` → `src/proxy.server.ts`(`proxy` 함수)로 이름 변경; 서버 모드 빌드에 `ƒ Proxy (Middleware)`로 잡히고 경고 없음
- 확인: 언어 쿠키 없음 `/` → 307 `/en`, `ciss-locale=ko` → 307 `/ko/...`, typecheck·테스트 106/106·서버 빌드·정적 빌드(9,090개 파일) 통과
- `tsconfig.json`: Next 16이 요구하는 `jsx: react-jsx`, `.next/dev/types` 포함

## v1.3.0 — 2026-11-08

### 변경
- 정적 배포에서 미리 만드는 기여자 페이지를 주요 기여자로 한정 (`src/lib/featured.ts`)
  - 대상: 알고리즘 2개 이상, 또는 점수 상위 600명 (현재 736명)
  - 나머지 기여자: 공용 페이지 `/authors/view/?a=<slug>`가 `data/author-pages/<slug>.json`을 읽어 그림
  - 기존 주소 `/authors/<slug>/`는 404 페이지가 공용 페이지로 넘겨 줌
  - 결과: 정적 결과물 약 625MB → 약 427MB, GitHub Pages 1GB 안에 담을 수 있는 알고리즘 수가 대략 두 배로 늘어남
- 사이트맵에는 미리 만든 기여자 페이지만 싣고, 공용 페이지는 색인하지 않음(noindex)

## v1.2.1 — 2026-11-08

### 수정
- CI 구현체 검사가 raw.githubusercontent.com의 일시적 요청 제한(HTTP 429)을 오류로 처리하던 문제 → Retry-After만큼 기다려 다시 확인

## v1.2.0 — 2026-11-08

### 추가
- 알고리즘 페이지의 "더 찾아보기": GitHub 코드 검색, Semantic Scholar, Google Scholar, arXiv 검색 링크

## v1.1.1 — 2026-11-08

### 수정
- `AppLink`가 넘겨받지 않은 라우터 prop까지 넘겨 RSC 페이로드가 커지던 문제 (정적 결과물 약 22MB 감소)

### 변경
- `verify-sources`가 등록된 저자·연도를 CI 아티팩트(`verify-details`)로 남김

## v1.1.0 — 2026-11-08

### 추가
- 알고리즘 1,060개 추가: 알고리즘 1,334개, 기여자 2,380명, 파생 관계 1,139개(검증 671, 추정 329, 관련 139), 구현체 763건
  - DOI·arXiv 출처 993건을 Crossref·DataCite·arXiv 원본과 대조
  - 구현체 경로·심볼 전수 확인
- 알고리즘 등록·인증 (`/register`, `/registry`)
  - GitHub 계정으로 신청
  - `registry-bot`이 출처·코드 커밋·SHA-256·저장소 권한을 검사
  - 관리자 승인(`ciss:approved`) 시 `CISS-연도-번호` 인증서와 배지 발급
- 위키식 편집: 알고리즘·기여자 페이지의 "GitHub에서 편집"(풀 리퀘스트)과 "편집 기록"
- DOI·arXiv가 없는 출처에 학술 검색 링크
- `Verify sources` 워크플로
  - Crossref·arXiv 대조, Crossref에 없으면 DataCite로 대체
  - arXiv 요청 3초 간격
  - 메타데이터 결함 항목의 수동 확인 목록

### 변경
- 시드 DB 개수 상한 300 → 10,000
- GitHub Pages 1GB 제한 대응
  - 상세 페이지의 RSC 페이로드 제외
  - 스캔·클레임 전용 문구를 해당 페이지로 분리
  - 결과: 1.2GB → 약 625MB

### 수정
- AES의 기원이 Rijndael 제안서 제목과 FIPS 197 DOI를 함께 가리키던 오류 → NIST가 보관한 제안서로 연결

## v1.0.0

- 첫 공개: 알고리즘 274개, 기여자 465명, 파생 관계 225개, 구현체 85건
- 검색, 계보 지도, 랭킹, 저장소 분석, 기여 주장·이의제기, 공개 API·데이터셋, 4개 언어(한국어·영어·일본어·중국어)
