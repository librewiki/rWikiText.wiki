# 코드 리뷰 보고서: `eb0a5c8..d13b13d`

## 1. 리뷰 개요

| 항목 | 내용 |
| --- | --- |
| 대상 저장소 | `librewiki/rWikiText` |
| 리뷰 범위 | `eb0a5c8..d13b13d` (비교 기준: `git diff eb0a5c8...d13b13d`) |
| 작성 일시 | 2026-11-27 01:53 (KST) |
| 검토 대상 PR / 이슈 | PR #58 (이슈 #52), PR #59 (이슈 #53), PR #60 (이슈 #54), PR #61 (이슈 #55, #56, #57) |
| 변경 규모 | 23개 파일, +3,053 / -1,213 라인 (커밋 10건: 머지 5건, 구현 5건) |
| 리뷰 방식 | 2축 병렬 리뷰 — **Standards** (문서화된 프로젝트 표준 및 Fowler 코드 스멜 베이스라인) · **Spec** (이슈 #52~#57 수용 기준 및 계약 문서 대조) |

> **범위 확인 메모**: 요청된 시작 해시 `eb045c8`은 저장소 이력에 존재하지 않아 `develop` 브랜치의 직전 병합 커밋인 `eb0a5c8` (`Merge branch 'main' into develop`)을 기준점으로 확정했습니다.

### 포함된 커밋 목록

- `4604c04` — `docs: sync NamuMark and Go binding status` (PR #58, 이슈 #52)
- `b54d47a` — `fix: resolve NamuMark parent links and exclude s-N anchors` (PR #59, 이슈 #53)
- `140b923` — `fix: keep NamuMark relative-link fragments attached to the parent page` (PR #59, 이슈 #53)
- `3739346` — `fix: parse balanced NamuMark emphasis runs and narrow bracket losses` (PR #60, 이슈 #54)
- `2b26675` — `feat: diagnose NamuMark lists, align HTML emphasis, and refactor conversion modules` (PR #61, 이슈 #55~#57)
- `5785b89` — `chore: merge develop into feature/55-57-namumark-and-refactor` (PR #61)

---

## 2. Standards

별도의 `CODING_STANDARDS.md` 또는 `CONTRIBUTING.md`는 저장소에 없으므로 `AGENTS.md`, `GLOSSARY.md`, `docs/agents/domain.md`, `docs/agents/issue-tracker.md`, `docs/namumark.md`, `docs/adr/0001-parsoid-and-document-fidelity.md`, `docs/adr/0002-versioned-c-abi-and-wiki-data-callbacks.md`를 프로젝트 표준으로 삼고 Fowler 코드 스멜 베이스라인을 보조 판단 기준으로 적용했습니다.

### (a) 문서화된 표준 위반 (Hard Violation — 1건)

1. **`src/namumark.rs:433-435` (`InlineParser::parse`) — 상대 링크 해석 단계에서 이스케이프된 `#` 재해석**
   - **위반 표준**: `docs/namumark.md` (지원 부분집합 표, Escape 항목) — *"Never reinterpret escaped syntax in later stages."*
   - **상세 내용**: `title` 변수는 390행에서 이미 `unescape(raw_title)`로 언이스케이프된 상태입니다. 그럼에도 433~435행에서 `/`와 `../` 접두어를 해석하기 전에 `title.split_once('#')`을 호출합니다. 반면 439~442행의 자동 섹션 앵커(`s-N`) 판정에서는 `find_unescaped(raw_title, "#")`를 올바르게 사용합니다. 그 결과 `[[../\#note]]`나 `[[/\#note]]`처럼 이스케이프된 `\#`가 하위 페이지 제목의 리터럴 `#`가 아니라 프래그먼트 구분자로 재해석됩니다. 517행에서도 언이스케이프된 문자열에 동일한 분리가 반복됩니다.

> 참고: `AGENTS.md`, `GLOSSARY.md`, `docs/agents/domain.md`, `docs/agents/issue-tracker.md`, `docs/adr/0001`, `docs/adr/0002`에 대한 위반 사항은 발견되지 않았습니다. 커밋 수명주기, 용어집 일관성, C ABI 및 콜백 경계, HTML 강조 태그 계약은 모두 준수되었습니다.

### (b) 베이스라인 코드 스멜 (Judgement Call — 4건)

1. **Duplicated Code — `src/namumark.rs:622-682, 705-740` (`InlineParser::emphasis`)**
   - `opener == 2` 분기(622~651행)와 `opener == 3 || opener == 4` 분기(652~681행)가 닫힘 기호 탐색, 가상 닫힘 문자열(`append`/`body_input`) 구성, `self.parse` 호출, `consumed` 오프셋 계산을 거의 동일하게 반복합니다.
   - 비대칭 강조를 처리하는 `closer_run == 2` 분기(705~721행)와 `else` 분기(722~740행) 역시 꼬리 닫힘 탐색과 중첩 `Inline::Emphasis` 감싸기 로직이 중복되어 있습니다.
   - **개선 방향**: 단일 스타일 강조 파싱 헬퍼와 비대칭 내·외부 강조 파싱 헬퍼로 추출하는 편이 유지보수에 유리합니다.

2. **Duplicated Code — `src/namumark.rs:751-768, 797-819, 832-855` (`find_unescaped`, `find_apostrophe_run`, `odd_emphasis_runs`)**
   - 세 함수 모두 백슬래시(`\`) 이스케이프 문자를 건너뛰며 UTF-8 바이트 커서를 전진시키는 동일한 순회 루프를 각각 작성합니다.
   - **개선 방향**: 공통 언이스케이프 스캔 단계 헬퍼를 도입해 세 함수가 공유하도록 정리할 수 있습니다.

3. **Duplicated Code — `src/namumark.rs:122-127, 156-161, 236-241` (`parse`) 및 `466-499` (`InlineParser::parse`)**
   - `parse` 함수 내부의 세 분기에서 동일한 인자 조합으로 `InlineParser`를 반복 생성합니다.
   - `InlineParser::parse`의 `/` 분기(467~472행)와 `../` 분기(479~484행)가 `page_title`이 비어 있을 때의 `ConversionLoss` 진단과 폴백 반환을 중복 구현합니다.

4. **Divergent Change — `src/namumark.rs` (971행)**
   - 블록 파싱, 인라인 파싱(`InlineParser::parse`, 약 310행), 강조 아포스트로피 런 매칭, 상대 링크·앵커 해석, 매크로 분류, MediaWiki 메타데이터 렌더링(`render_wikitext_metadata`)이 단일 파일에 모여 있어 PR #59~#61 동안 서로 무관한 변경 사유로 계속 수정되었습니다.
   - **개선 방향**: 이슈 #57에서 `src/lib.rs`를 역할별 모듈로 분리한 방향에 맞춰 `src/namumark.rs`에서도 인라인·강조·링크 파싱 로직을 별도 하위 모듈로 분리할 것을 권장합니다.

---

## 3. Spec

이슈 #52~#57의 수용 기준과 `docs/namumark.md`, ADR 0001·0002, `docs/native-bindings.md`를 기준으로 검토했습니다. 이슈 #55(목록 진단), #56(HTML 강조 태그 정렬), #57(모듈 리팩터링 및 헬퍼 중복 제거)의 수용 기준은 모두 충족되었으며 이슈 #52, #53, #54에서 아래 사항이 확인되었습니다.

### (a) 누락 또는 부분 구현 (1건)

1. **Minor — 이슈 #52**
   - **명세 인용**: *"No documentation contradictions remain between `README.md`, `AGENTS.md`, `docs/agents/domain.md`, `docs/native-bindings.md`, and `docs/adr/`."*
   - **확인 사항**: `README.md:96`은 여전히 CLI와 C ABI가 `src/lib.rs`의 변환 파이프라인을 호출한다고 설명합니다. 그러나 이슈 #57 리팩터링 이후 실제 파이프라인은 `src/pipeline.rs`로 이전되었고 `src/lib.rs:220-242`는 얇은 진입 파사드 역할만 수행합니다.

### (b) 요청되지 않은 동작 (Scope Creep — 3건)

1. **이슈 #54 — `[br]` 매크로의 ASCII 대소문자 무시 매칭 추가**
   - **위치**: `src/namumark.rs:309-316`, `docs/namumark.md:23`, `tests/namumark_contract.rs:308-337`
   - **확인 사항**: `[BR]`, `[Br]` 등을 줄바꿈 매크로로 허용하는 동작이 추가되었습니다. 이슈 #54 본문에는 `[br]` 동작 변경 요구가 없었습니다(이슈 본문 예시에 `[br]`이 제외 대상으로 오기되었으나 종료 코멘트에서 `docs/namumark.md` 기준으로 정리됨).

2. **이슈 #53 — 단독 `[[/]]` 및 `[[/#fragment]]` 해석 추가**
   - **위치**: `src/namumark.rs:473-475`, `tests/namumark.rs:429-458`
   - **확인 사항**: 단독 `/` 상대 링크를 `context.page_title`로 해석하는 분기가 추가되었습니다. 이슈 #53은 상위 페이지 링크(`../`)와 `s-N` 앵커 제외만 요구했습니다.

3. **이슈 #54 — 5개 이상 공유 닫힘 런 및 4개 아포스트로피 규칙 확장**
   - **위치**: `src/namumark.rs:621-680`, `docs/namumark.md:17`
   - **확인 사항**: 균형 잡힌 굵게·기울임 조합을 넘어 5개 이상 닫힘 런의 일부를 안쪽 스타일 닫힘에 빌려주는 처리(`''a'''b'''''`)와 4개 아포스트로피의 굵게+리터럴 처리(`''''x''''`)까지 범위가 확장되었습니다.

### (c) 오구현 및 계약 불일치 (3건)

1. **Bug — 이슈 #54: 동일 줄에 비대칭·대칭 5중 아포스트로피 강조가 공존할 때의 오파싱**
   - **명세 인용**: *"Balanced bold-italic combinations (both symmetric `'''''text'''''` and asymmetric nested forms like `'''''bold-italic''' italic''`) convert cleanly across MediaWiki, GFM, and HTML targets without spurious diagnostics."*
   - **위치**: `src/namumark.rs:688-693` (`InlineParser::emphasis`)
   - **확인 사항**: 5개 이상의 아포스트로피 열림 런을 만났을 때 같은 줄 뒤쪽에 등장하는 첫 번째 5개 이상 런(`find_run_at_least(&input[body_start..], 5)`)을 무조건 닫힘 기호로 우선 선택합니다. 이 때문에 같은 줄에 비대칭 굵게-기울임 뒤에 대칭 굵게-기울임이 이어지면(예: `'''''a''' b'' and '''''c'''''`) 두 번째 표현의 여는 `'''''`를 첫 번째 표현의 닫힘 기호로 잘못 가져가 중첩 구조가 깨지고 불필요한 `ConversionLoss`가 발생합니다. 이 경우 strict 모드에서도 실패합니다.

2. **Contract Mismatch — 이슈 #53 및 `docs/namumark.md:18`: 이스케이프된 `\#`의 프래그먼트 분리**
   - **명세 인용**: *"explicit non-`s-N` fragments continue to be preserved"* / *"Never reinterpret escaped syntax in later stages"*
   - **위치**: `src/namumark.rs:433-442, 517-524` (`InlineParser::parse`), `tests/namumark.rs:461-487`
   - **확인 사항**: `find_unescaped(raw_title, "#")`를 사용해 `[[Orchard\#s-1]]`이 자동 `s-N` 앵커로 오분류되는 문제는 피했지만 433행과 517행이 언이스케이프된 `title`/`resolved` 문자열에 `.split_once('#')`을 호출합니다. 그 결과 `\#`가 리터럴 문자(`%23` 인코딩)로 유지되지 않고 프래그먼트 구분자로 재해석되어 `href="./Orchard#s-1"`이 생성됩니다(현재 `tests/namumark.rs:461-487`에도 이 동작이 기대값으로 고정되어 있습니다).

3. **Edge Case — 이슈 #54 및 `docs/namumark.md:32`: 닫는 괄호 없는 인자형 매크로 판정**
   - **명세 인용**: *"argument-required macros ... which count as macros only when parentheses are present"*
   - **위치**: `src/namumark.rs:884-897` (`is_namumark_macro`)
   - **확인 사항**: `inner.split_once('(')`만 검사하고 대응하는 닫는 괄호 `)`의 존재를 확인하지 않습니다. 이로 인해 `[include(foo]`처럼 괄호가 닫히지 않은 불완전한 대괄호 문자열도 제외 매크로로 분류되어 진단을 발생시킵니다.

---

## 4. 권장 후속 조치

1. **5중 아포스트로피 강조 닫힘 탐색 수정 (`src/namumark.rs:688-693`)**: 5개 이상 닫힘 런을 무조건 선점하기 전에 그보다 앞에서 비대칭 닫힘 쌍(`'''...''` 또는 `''...'''`)이 먼저 성립하는지 검사하도록 보완하고 동일 줄 복합 강조 회귀 테스트를 추가합니다.
2. **이스케이프된 `\#` 보존 및 링크 분리 일관화 (`src/namumark.rs:433-442, 517-524`)**: 프래그먼트 분리를 `raw_title` 기준의 `find_unescaped(raw_title, "#")`로 통일해 이스케이프된 `\#`가 제목 리터럴(`%23`)로 유지되도록 수정하고 `tests/namumark.rs:461-487`의 기대값을 계약에 맞게 갱신합니다.
3. **인자형 매크로 괄호 쌍 검증 보강 (`src/namumark.rs:884-897`)**: `is_namumark_macro`에서 `(` 이후 닫는 `)`(또는 끝 `)` 매칭)를 확인하도록 보완합니다.
4. **문서 동기화 및 `namumark.rs` 모듈 분리**: `README.md:96`의 파이프라인 경로를 `src/pipeline.rs` 기준으로 갱신하고 후속 리팩터링 이슈에서 `src/namumark.rs`의 인라인·강조·링크 파서를 별도 모듈로 분리합니다.

---

## 5. 요약

- **Standards**: 총 5건(문서 표준 위반 1건, 코드 스멜 4건) — 가장 중대한 항목은 `src/namumark.rs:433-435`에서 상대 링크 해석 시 이스케이프된 `\#`를 프래그먼트 구분자로 재해석하는 문서 표준 위반입니다.
- **Spec**: 총 7건(누락/부분 구현 1건, 요청 외 변경 3건, 오구현/계약 불일치 3건) — 가장 중대한 항목은 `src/namumark.rs:688-693`에서 같은 줄의 비대칭·대칭 5중 아포스트로피 강조 조합을 오파싱해 중첩을 깨뜨리고 불필요한 `ConversionLoss`를 발생시키는 버그입니다.
