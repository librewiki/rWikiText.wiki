# Design Index

rWikiText의 주요 아키텍처 결정 기록(ADR)을 정리합니다. 원본 문서는 메인 저장소의 [`docs/adr/`](https://github.com/librewiki/rWikiText/tree/main/docs/adr)에서 관리합니다.

## Architecture Decision Records (ADR)

| 번호 | 제목 | 비고 |
| --- | --- | --- |
| [ADR-0001](ADR-0001) | Use Parsoid as the wikitext compatibility reference | NamuMark 범위 개정(2026-11-24) 포함 |
| [ADR-0002](ADR-0002) | Share a versioned C ABI across language bindings | `napi-rs` 전환 및 `v1.0.0` 매트릭스 완료 반영; 템플릿 조회 모델은 [ADR-0004](ADR-0004)로 대체 |
| [ADR-0003](ADR-0003) | Serve the CLI web preview from a zero-dependency local HTTP server | `rwikitext serve` 로컬 미리보기 서버 설계; 요청 범위 템플릿 오버레이 포함 |
| [ADR-0004](ADR-0004) | Replace static `wiki_data` template lists with `TemplateFinder`, `TemplateFinderTask`, and `TemplateRenderer` | Accepted (목표 아키텍처) |
