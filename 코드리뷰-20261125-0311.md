# rWikiText 코드 리뷰 보고서

## 리뷰 개요

- **대상 저장소**: `librewiki/rWikiText`
- **비교 기준점**: `ca558eb` (최초 커밋) ~ `eb0a5c8` (`HEAD`, `develop` 브랜치)
- **검토 범위**: 총 52개 커밋, 104개 파일 (약 21,194줄 추가)
- **검토 기준**:
  - **Standards 축**: `AGENTS.md`, `GLOSSARY.md`, `docs/agents/domain.md`, `docs/agents/readme_authoring.md`, ADR 0001·0002 및 Fowler 코드 스멜 기준선
  - **Spec 축**: `README.md`, `GLOSSARY.md`, ADR 0001·0002, `docs/compatibility.md`, `docs/native-bindings.md`, `docs/namumark.md`, `docs/namumark-baseline.json`

---

## Standards

### 1. 문서화된 표준 위반

- **문서와 구현 간 상태 불일치 (Hard / Doc drift)**
  - **위반 기준**: `docs/agents/domain.md` ("Keep planned directions distinct from implemented formats in documentation"), `docs/adr/0001-parsoid-and-document-fidelity.md:21`, `docs/adr/0002-versioned-c-abi-and-wiki-data-callbacks.md:9-11`, `AGENTS.md:3`
  - **내용**: `src/lib.rs`, `src/namumark.rs`, `src/main.rs`, `include/rwikitext.h`, `README.md`는 NamuMark 6개 변환 방향을 이미 1차 릴리스 프로필로 노출한다. 반면 `AGENTS.md`, `docs/agents/domain.md`, ADR 0001·0002에는 여전히 "planned"나 "four directions"라고 적혀 있어 문서와 코드의 상태가 어긋난다.
  - **추가 누락**: `bindings/go/`가 구현되고 문서에도 반영됐지만 `docs/adr/0002-versioned-c-abi-and-wiki-data-callbacks.md:3,13-18`의 바인딩 목록과 검증 매트릭스에는 빠져 있다.
- **참고(억제된 항목)**: `src/lib.rs:266,279,337`에서 전체 입력 범위(`0..request.input.len()`)로 진단을 내리는 동작은 `docs/namumark.md:61`이 대상 측 손실(target-only loss)에 한해 명시적으로 허용하므로 위반에서 제외했다.

### 2. 기준선 코드 스멜 (판단 사항)

- **Duplicated Code**
  - `src/lib.rs:942-951`의 `escape_gfm`과 `src/namumark_output.rs:3-12`의 `escape`가 ASCII 문장부호 이스케이프 로직을 똑같이 중복 구현했다.
  - `src/metadata.rs:16-25`의 `valid_title`·`valid_sort_key`와 `src/namumark.rs:611-620`의 `invalid_wiki_title`·`invalid_metadata_sort`가 같은 MediaWiki 제목·정렬키 검증을 서로 뒤집힌 형태로 중복 구현했다.
  - `src/namumark.rs:340-345`와 `src/namumark_output.rs:77-82`에 `http://`·`https://` 스킴 검사가 겹친다.
- **Repeated Switches 및 Primitive Obsession**
  - `Format::NamuMark => unreachable!("NamuMark uses its dedicated renderer")` 분기가 `src/lib.rs:305,829,862,893`과 `src/core.rs:177,184,198,208`에 반복된다. `convert_with_options`(`src/lib.rs:260,277,331-338`)에도 NamuMark 전용 분기가 따로 끼어든다.
  - `namumark: bool` 플래그가 `src/html.rs:115,159,175,192,238,277,353`과 `src/html_policy.rs:622,705` 전반을 관통하며 전달된다. 별도 정책 타입으로 묶어낼 여지가 크다.
- **Divergent Change**
  - 951줄에 이르는 `src/lib.rs` 한 파일에 공개 API, 파이프라인 조율(`convert_with_options`, `prepare_wikitext`), wikitext 블록 파싱(`parse_wikitext`), 인라인 렌더링(`render_inline`), span 매핑이 모두 섞여 있다.
- **Data Clumps**
  - `src/namumark.rs:235-243`의 `inlines` 함수는 `(input, base, context, target, diagnostics, metadata, depth)` 7개 인자를 재귀 호출마다 그대로 넘긴다. 파서 상태 구조체로 묶어 두는 편이 낫다.
- **Mysterious Name**
  - `src/lib.rs:274,283-291`의 `previous_list: Option<(bool, bool)>`는 이름 없는 불리언 튜플이라 두 값이 무엇을 뜻하는지 한눈에 읽히지 않는다.
  - `src/namumark.rs:503`의 `"''' ".trim_end()`는 불필요한 호출로 작성 의도를 흐린다.

---

## Spec

### 1. 누락되었거나 부분 구현된 요구사항

1. **NamuMark `s-N` 섹션 앵커 제외 미구현**
   - **명세**: `docs/namumark.md:52` ("Explicit fragments are preserved; automatic s-N section anchors excluded because destination numbering differs."), `docs/namumark.md:32` ("Recognized excluded constructs receive conversion-loss diagnostics")
   - **구현**: `src/namumark.rs:434-448`에서 `[[Orchard#s-1]]`이나 `[[#s-2]]`를 감지하거나 진단하지 않고 일반 활성 링크로 그대로 통과시킨다.
2. **NamuMark 혼합 및 기타 번호 목록 제외 진단 누락**
   - **명세**: `docs/namumark.md:22` ("Nested/mixed/continuation lists and other numbering excluded.")
   - **구현**: `src/namumark.rs:133-135, 184-198`은 혼합 목록(` * a\n 1. b`)을 진단 없이 별도 목록 둘로 쪼개며 ` a. `·` 2. ` 같은 기타 번호 목록이나 continuation 줄에도 진단을 남기지 않는다.
3. **Linux 런타임 매트릭스 검증 미완료**
   - **명세**: `docs/adr/0002-versioned-c-abi-and-wiki-data-callbacks.md:15-18` (glibc/musl × x86-64/ARM64 환경에서 전체 바인딩 검증 요구)
   - **현황**: `docs/compatibility.md:110, 113` 기준 Node.js, PHP, Kotlin/Native 실행 검증과 ARM64·musl 환경 검증이 아직 수행되지 않았다.

### 2. 명세에 없던 동작 (Scope Creep / 문서 불일치)

1. **Go 바인딩 추가 (ADR 0002 미반영)**
   - **명세**: `docs/adr/0002-versioned-c-abi-and-wiki-data-callbacks.md:3, 15-18`에는 C, Python, PHP, Java, Kotlin/Native, Node.js만 적혀 있다.
   - **구현**: `bindings/go/rwikitext.go`, `bindings/go/bridge.c`, `bindings/go/example/main.go`에 Go 바인딩이 추가됐다. `README.md:81`과 `docs/native-bindings.md:23`에는 반영됐으나 ADR 0002는 갱신되지 않았다.
2. **NamuMark C ABI·바인딩 노출 상태 불일치**
   - **명세**: `docs/native-bindings.md:31` ("NamuMark format selection and conversion are planned and not yet exposed by this ABI or the bindings.")
   - **구현**: `src/ffi.rs:148-155`, `include/rwikitext.h:36-37`, `bindings/*`에서는 이미 C ABI와 모든 바인딩에 NamuMark가 노출된다. ADR 0001:21과 ADR 0002:11에도 여전히 "planned"로 남아 있다.

### 3. 구현되었으나 명세와 불일치하거나 오류가 있는 항목

1. **상위 상대 링크 `../` 처리 버그**
   - **명세**: `docs/namumark.md:52` ("`../` chooses parent at last slash, or current title if none.")
   - **구현**: `src/namumark.rs:408-423`에서 `[[../]]`처럼 `child`가 빈 경우에도 `format!("{}/{child}", ...)`로 문자열을 조립해 `"Parent"`가 아니라 끝에 슬래시가 붙은 `"Parent/"`를 만든다.
2. **혼합 강조(balanced combinations) 파싱 오류**
   - **명세**: `docs/namumark.md:17` ("Two/three apostrophes for italic/bold, balanced combinations")
   - **구현**: `src/namumark.rs:481-534`에서 `'''''`가 대칭 종료 `'''''`만 처리하도록 짜여 있어 `'''''bold-italic''' italic''`처럼 짝이 맞는 중첩 구문이 깨지고 잘못된 진단이 발생한다.
3. **일반 대괄호 문장부호 오진단**
   - **명세**: `docs/namumark.md:59` ("Ordinary punctuation/literal-code content is not diagnosed merely for resembling markup.")
   - **구현**: `src/namumark.rs:548-557`이 `[1]`이나 `[sic]` 같은 모든 `[...]` 형태를 매크로나 각주로 간주해 `ConversionLoss`를 발생시킨다. 이 때문에 Strict 모드에서 의도치 않은 실패가 일어난다.
4. **HTML 강조 태그 불일치**
   - **명세**: `docs/namumark.md:42`, `docs/namumark-baseline.json:18` ("Semantic p/h1–h6/em/strong/a/code/pre/ul/ol/li/br/hr.")
   - **구현**: `src/lib.rs:834-835`에서 `<strong>`·`<em>` 대신 `<b>`·`<i>` 태그를 출력한다.

---

## 요약

**Standards 6건**(문서화 표준 위반 1건·코드 스멜 5건; 최우선: `AGENTS.md`·`docs/agents/domain.md`·ADR 0001/0002의 NamuMark/Go 바인딩 상태 불일치), **Spec 9건**(누락/부분 구현 3건·범위 초과/문서 불일치 2건·구현 오류 4건; 최우선: `src/namumark.rs`의 `../` 상대 링크 버그·혼합 강조 파싱 오류·일반 `[...]` 오진단 및 `src/lib.rs`의 `<b>`/`<i>` 출력 불일치).
