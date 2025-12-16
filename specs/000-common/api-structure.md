# API 문서 구조 안내

이 문서는 PDFmaster 리포지토리에서 API 문서를 어떻게 구성할지에 대한 가이드입니다. 모든 문서는 한글로 작성됩니다.

권장 디렉토리 구조

- `specs/000-common/`
  - `implementation-guidance.md`  — 공통 구현 가이드(이미 존재)
  - `api-components.yaml`        — OpenAPI 공통 components (schemas, responses, security)
  - `api-structure.md`           — 이 파일: 문서 구조 설명
- `specs/001-pdf-merge/`
  - `api.yaml`                   — merge 기능 전용 OpenAPI 문서
- `specs/002-pdf-split/`
  - `api.yaml`                   — split 기능 전용 OpenAPI 문서
- `specs/003-pdf-rotate/`
  - `api.yaml`                   — rotate 기능 전용 OpenAPI 문서
- `specs/004-pdf-reorder/`
  - `api.yaml`                   — reorder 기능 전용 OpenAPI 문서

작성 원칙

- 공통 스키마/응답/에러/보안 스키마는 `specs/000-common/api-components.yaml`에 정의하고, 각 기능 문서에서는 `$ref`로 참조합니다.
- 각 기능별 `api.yaml`은 해당 기능의 엔드포인트, 요청/응답 예시, curl 샘플, 그리고 공통 에러 코드 사용 예시를 포함합니다.
- 문서 검증은 `npx swagger-cli validate`로 수행하며, CI에서 자동 검증하도록 설정합니다.

다음 단계

1. `specs/000-common/api-components.yaml` 생성 (공통 components 템플릿)
2. 기능별 `api.yaml` 생성: merge, split, rotate, reorder
3. 예시 요청/응답 및 curl 샘플 추가
4. CI용 검증 스크립트 추가

이 파일은 자동으로 생성된 것이며, 필요 시 구조를 조정할 수 있습니다.
