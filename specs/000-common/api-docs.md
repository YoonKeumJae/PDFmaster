# API 문서 생성 및 배포 가이드

이 문서는 PDFmaster 리포지토리의 OpenAPI 스펙을 로컬에서 검증하고 번들링한 뒤 Swagger UI 또는 Redoc으로 확인하는 방법을 안내합니다. 모든 예시는 macOS/zsh 환경 기준이며, 명령은 복사해서 사용하시면 됩니다.

## 전제 조건

- Node.js (권장: 16 이상)와 npm이 설치되어 있어야 합니다.
- Docker는 선택 사항(간단한 Swagger UI 실행을 위해 유용).

## 빠른 시작 (로컬 검증 + 번들)

1. 레포지토리 루트에서 의존성 설치:

```bash
npm install
```

2. OpenAPI 스펙 검증 및 번들 생성 (이미 `package.json`에 스크립트가 있습니다):

```bash
npm run validate-specs   # 각 기능별 api.yaml을 검증
npm run bundle-specs     # dist/*.openapi.yaml 생성
```

번들 결과는 `dist/` 디렉터리에 `merge.openapi.yaml`, `split.openapi.yaml`, `rotate.openapi.yaml`, `reorder.openapi.yaml` 파일로 생성됩니다.

## 로컬에서 Redoc으로 확인하기

Redoc은 문서화가 깔끔하고 한 파일로 쉽게 띄울 수 있어 권장합니다.

- 방법 A: `redoc-cli`(간단)

```bash
# 한 번만 설치(글로벌 선택)
npx redoc-cli serve dist/merge.openapi.yaml

# 또는 개별 번들 파일을 바로 확인
npx redoc-cli serve dist/rotate.openapi.yaml
```

- 방법 B: `@redocly/cli` (Redocly 공식 도구)

```bash
npx @redocly/cli preview-docs dist/merge.openapi.yaml
```

두 방법 모두 로컬 서버(기본 8080 포트)를 띄워 브라우저에서 문서를 확인할 수 있습니다.

## Swagger UI로 확인하기

- 방법 A: Docker 이미지 사용 (간단)

```bash
docker run --rm -p 8080:8080 -e SWAGGER_JSON=/specs/merge.openapi.yaml -v $(pwd)/dist:/specs swaggerapi/swagger-ui
# 브라우저에서 http://localhost:8080 접속
```

- 방법 B: `swagger-ui-dist` 정적 페이지 사용

```bash
npx http-server dist -p 8000
# 그런 다음 로컬 HTML을 준비하여 swagger-ui bundle로 dist/merge.openapi.yaml을 가리킵니다.
```

## CI 통합 (이미 설정됨)

리포지토리에는 `.github/workflows/validate-openapi.yml`가 추가되어 있습니다. 이 워크플로는 `specs/**` 변경 시 자동으로 다음을 수행합니다:

- `npm ci` (의존성 설치)
- `npm run validate-specs` (스펙 검증)
- `npm run bundle-specs` (번들 생성)

검증 실패 시 워크플로가 실패하며, 문제를 수정한 후 PR을 업데이트하면 됩니다.

## 배포(문서 호스팅) 옵션

- GitHub Pages: `dist/*.openapi.yaml`을 static site 빌드(예: Redocly 또는 Swagger UI를 포함한 정적 페이지)로 변환하여 `gh-pages` 브랜치에 배포합니다.
- 내부 문서 포털: Redocly나 자체 호스팅 Swagger UI에 `dist/*.openapi.yaml`을 업로드합니다.

## 권장 워크플로

1. 스펙 변경 → `npm run validate-specs` 로 로컬 검증
2. PR 제출 → GitHub Actions가 자동 검증
3. 리뷰어 승인 후 병합 → 필요시 문서 호스팅에 번들 업로드

## 문제 해결 팁

- YAML 파싱 오류: 설명(description) 필드에 따옴표/백틱/특수문자가 포함되면 문자열로 인용하거나 block scalar(`|`)을 사용하세요.
- 참조 오류: `$ref` 경로가 올바른지(상대경로) 확인하세요.
- `swagger-cli` 경고: 패키지가 유지보수 중단되었음을 알리는 메시지가 나올 수 있습니다. 안정적으로 사용하려면 `@redocly/cli`로 전환을 고려하세요.

---
*문서 생성일*: 2025-12-16
