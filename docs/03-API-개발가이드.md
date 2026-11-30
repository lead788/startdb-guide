# 스타트디비 API 개발가이드: 인증, 요청·응답, 오류, 엔드포인트별 파라미터

스타트디비 사업자 DB API(REST v1)와 MCP 서버의 공개 규격을 정리한 개발가이드입니다. 인증 헤더, 공통 응답 헤더, 오류 코드, 엔드포인트별 파라미터와 크레딧, 검증된 샘플 응답을 다룹니다. 공개 문서에 없는 항목은 "공개 문서에 없음"으로 적었고 추정해서 채우지 않았습니다. 기준일은 2026-11-30입니다.

관련 문서: [README](../README.md) · [03-1 업체 응답 필드](03-1-업체-응답-필드.md) · [04 연동 가이드](04-연동-가이드.md) · [05 요금과 크레딧](05-요금과-크레딧.md) · [06 자주 묻는 질문](06-자주-묻는-질문.md)

## 목차

1. 한눈에 보기
2. 인증
3. 공통 요청·응답 규칙
4. 오류 코드
5. 엔드포인트 목록
6. 엔드포인트별 상세
7. MCP 서버
8. OpenAPI 명세 가져오기
9. 공개 문서에 없는 항목

## 1. 한눈에 보기

| 항목 | 값 |
|---|---|
| REST base URL | `https://startdb.kr/api/v1` |
| MCP 주소 | `https://startdb.kr/api/mcp` (`POST`) |
| 응답 형식 | JSON(CSV 내려받기 경로만 `text/csv`) |
| 인증 | `Authorization: Bearer <API 키>` (`X-API-Key` 헤더도 호환) |
| 호출 한도 | 분당 120회, 계정 호출 한도도 별도 적용 |
| 사업자 DB 경로 | 전체 이용권 전용, 이용권 범위 안 조회는 0크레딧 |
| 공식 문서 | https://startdb.kr/developers |
| 명세 | https://startdb.kr/api/v1/openapi.json (키 없이 조회) |

| 이런 경우에 쓰기 좋음 | 이런 경우에는 맞지 않음 |
|---|---|
| 조건을 주면 JSON으로 받아 자사 CRM·분석 도구에 넣을 때 | 일회성으로 목록만 필요할 때(엑셀 다운로드가 간단함, [02 주요 기능](02-주요-기능.md)) |
| AI 에이전트가 대화로 업체를 조회하게 할 때(MCP) | 라인 이용권만 가진 경우(이용권 페이지는 라인 이용권에 API를 포함하지 않는 것으로 안내) |
| 사업자번호 진위·기업정보를 코드로 확인할 때 | 호출 규모가 분당 120회를 넘는 배치(한도 초과 시 429) |

## 2. 인증

| 항목 | 내용 |
|---|---|
| 키 발급 | 마이페이지 › API 키 관리(https://startdb.kr/mypage/api-keys) |
| 헤더 | `Authorization: Bearer sk_sdb_YOUR_API_KEY` |
| 호환 헤더 | `X-API-Key: <API 키>` |
| 키 표시 | 평문 키는 발급 시 한 번만 표시됩니다. 분실하면 폐기하고 새로 발급합니다. |
| 폐기·비활성 키 | 즉시 401을 반환합니다. |
| 키 형식 | `sk_sdb_` 로 시작하는 문자열(문서 예시 기준) |
| 인증이 필요 없는 경로 | `GET /health`, `GET /openapi.json` |

문서와 이 저장소의 키는 모두 `YOUR_API_KEY` 자리표시자입니다. 실제 키는 코드와 저장소에 넣지 않습니다([04 연동 가이드](04-연동-가이드.md)).

## 3. 공통 요청·응답 규칙

### 응답 헤더

모든 응답에 아래 두 헤더가 붙는다고 명세에 적혀 있습니다. 인증 없는 `GET /health` 호출에서는 `X-Credits-Charged: 0` 이 확인되었고, 유효하지 않은 키로 호출한 401 응답에는 두 헤더가 보이지 않았습니다(2026-11-30 확인). 잔액 헤더는 인증에 성공한 응답에서 읽으세요.

| 헤더 | 의미 |
|---|---|
| `X-Credits-Charged` | 이번 호출에서 차감된 크레딧. 이용권 범위 안이면 0 |
| `X-Credits-Balance` | 호출 뒤 잔액 |

### 크레딧 차감 규칙

| 규칙 | 내용 |
|---|---|
| 성공한 호출만 차감 | 실패한 호출과 없는 자원 조회(404)는 과금하지 않음 |
| 사업자 DB 조회 | 전체 이용권 범위 안이면 추가 크레딧 없음(호출 한도는 적용) |
| 건당 차감 경로 | `POST /biz/validate`(1), `GET /biz/detail/:bizNo`(60)만 |
| 잔액 부족 | 402 `INSUFFICIENT_CREDITS` |

### 오류 응답 형식

```json
{
  "ok": false,
  "code": "INVALID_API_KEY",
  "message": "유효한 API 키가 필요합니다. 마이페이지 › API 키 관리(https://startdb.kr/mypage/api-keys)에서 발급하세요."
}
```

위 예시는 유효하지 않은 키로 `GET /usage` 를 호출했을 때 실제로 받은 401 응답입니다(2026-11-30 확인). 성공 응답에는 `"ok": true` 가 들어 있습니다.

## 4. 오류 코드

| HTTP | code | 의미 | 발생 경로 |
|---|---|---|---|
| 400 | `TOO_MANY` | 한 번에 보낸 사업자번호가 100건 초과 | `POST /biz/validate` |
| 401 | `INVALID_API_KEY` | 키가 없거나 비활성·폐기 | 인증이 필요한 모든 경로 |
| 402 | `INSUFFICIENT_CREDITS` | 크레딧 부족 | 사업자 DB 경로, `/biz/*` |
| 403 | (code 공개 문서에 없음) | 전체 이용권이 아니거나 계정 일시정지 | 사업자 DB 경로, `/biz/detail/:bizNo` |
| 404 | `NOT_FOUND` | 해당 업체 없음 | `GET /businesses/:id`, `/contacts` |
| 404 | `EMPTY` | CSV로 내려받을 결과 없음 | `GET /businesses/export.csv` |
| 429 | `RATE_LIMITED` | 분당 120회 또는 계정 호출 한도 초과 | 모든 경로 |

403의 `code` 문자열은 명세에 적혀 있지 않습니다. 응답의 `message` 를 함께 기록해 두세요. 5xx 계열 오류는 공개 문서에 정의가 없습니다.

## 5. 엔드포인트 목록

| 메서드 | 경로 | 설명 | 크레딧 | 이용권 |
|---|---|---|---|---|
| GET | `/health` | 연결 확인(인증 불필요) | 0 | 불필요 |
| GET | `/openapi.json` | OpenAPI 3.0 명세(키 불필요) | 0 | 불필요 |
| GET | `/usage` | 잔액·이번 달 사용량 | 0 | 키 필요 |
| GET | `/plans` | 이용권·크레딧 목록 | 0 | 키 필요 |
| GET | `/credit-costs` | 단가표 | 0 | 키 필요 |
| GET | `/facets` | DB 종류·업종·지역 목록 | 0 | 키 필요 |
| GET | `/stats` | 전체·신규 건수 | 0 | 키 필요 |
| GET | `/businesses` | 사업자 검색(연락처 가림) | 범위 안 0 | 전체 이용권 |
| GET | `/recent` | 최신 등록 목록 | 범위 안 0 | 전체 이용권 |
| GET | `/businesses/:id` | 상세 1건(연락처 가림) | 범위 안 0 | 전체 이용권 |
| GET | `/businesses/:id/contacts` | 연락처 원문 | 범위 안 0 | 전체 이용권 |
| GET | `/businesses/export.csv` | CSV 내려받기(하루 행 한도) | 범위 안 0 | 전체 이용권 |
| POST | `/biz/validate` | 사업자번호 진위 확인(최대 100건) | 1 | 키 필요 |
| GET | `/biz/detail/:bizNo` | 외부 기업정보 조회 | 60 | 키 필요 |

경로는 모두 base URL(`https://startdb.kr/api/v1`) 뒤에 붙입니다.

## 6. 엔드포인트별 상세

### 6.1 `GET /health`

![연결 확인 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_health.png)

연결 확인용이며 키가 필요 없습니다. 실제 응답(2026-11-30 확인):

```json
{ "ok": true, "version": 1 }
```

### 6.2 `GET /usage`

![잔액·사용량 조회 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_usage.png)

잔액과 이번 달 사용량을 반환합니다. 공식 문서의 응답 예시는 아래 한 가지뿐이고, 숫자는 예시 값입니다.

```json
{ "ok": true, "balance": 19872, "monthlySpent": 128, "monthlyCalls": 128 }
```

| 필드 | 설명(예시 기준) |
|---|---|
| `ok` | 성공 여부 |
| `balance` | 크레딧 잔액 |
| `monthlySpent` | 이번 달 차감 크레딧 |
| `monthlyCalls` | 이번 달 호출 수 |

공식 문서의 예시는 키에 따옴표가 없는 표기이며, 실제 응답은 위처럼 JSON 규칙을 따릅니다(`/health` 와 401 응답으로 확인).

### 6.3 `GET /plans`, `/credit-costs`, `/facets`, `/stats`

무과금 조회 경로입니다. 명세에는 응답에 `ok` 만 정의되어 있고 나머지 필드는 정의되지 않았습니다.

| 경로 | 용도 | 활용 팁 |
|---|---|---|
| `/facets` | DB 종류·업종·지역 목록 | `type` 파라미터에 넣을 DB 종류 코드를 여기서 확인합니다. |
| `/stats` | 전체·신규 건수 | 연동 직후 연결 확인과 건수 점검에 씁니다. |
| `/plans` | 이용권·크레딧 목록 | 가격표를 코드에서 읽고 싶을 때 |
| `/credit-costs` | 단가표 | 구독 없이 조회할 때의 단가 확인 |

**엔드포인트별 카드**

![이용권·크레딧 목록 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_plans.png)

![단가표 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_credit_costs.png)

![DB 종류·업종·지역 목록 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_facets.png)

![전체·신규 건수 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_stats.png)

### 6.4 `GET /businesses` (사업자 검색)

![사업자 검색 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_businesses.png)

전체 이용권 전용이며 연락처는 가려져서 반환됩니다.

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `q` | query | string | 아니오 | 검색어(업체명·지역·업종), 60자까지 |
| `type` | query | string | 아니오 | DB 종류 코드(`/facets` 참고). 웹 화면 주소 기준 코드 예: `portal`, `license`, `food`, `market`, `youtube`, `corp`, `gov`, `procurement`, `franchise`, `construction`, `factory`, `mobile`, `email`, `fax` |
| `sido` | query | string | 아니오 | 시·도 |
| `sigungu` | query | string | 아니오 | 시·군·구 |
| `industry` | query | string | 아니오 | 업종 |
| `fresh` | query | string | 아니오 | 최근 수집 기간. 웹 화면 주소에서 확인되는 값 예: `today` |
| `sort` | query | string | 아니오 | 정렬. 웹 화면 주소에서 확인되는 값 예: `score` |
| `page` | query | integer | 아니오 | 페이지(1부터) |
| `size` | query | integer | 아니오 | 페이지 크기. 공식 예시는 20 |

명세에서 모든 query 파라미터는 필수가 아닙니다. `fresh`·`sort` 의 허용값 목록, `size` 의 최대값과 기본값은 공개 문서에 없습니다. 웹 화면 주소(`?fresh=today`, `?sort=score`)의 값이 API에서도 같은지는 문서에 명시되어 있지 않으니 실제 호출로 확인하세요.

요청 예시:

```bash
curl -G "https://startdb.kr/api/v1/businesses" \
  --data-urlencode "q=강남 카페" \
  --data-urlencode "size=20" \
  -H "Authorization: Bearer sk_sdb_YOUR_API_KEY"
```

응답: 업체 1건의 필드는 [03-1 업체 응답 필드](03-1-업체-응답-필드.md)에 있습니다. 검색 응답에서 목록·전체 건수를 감싸는 최상위 필드 이름은 공개 문서에 없으므로, 처음 한 번 응답 전체를 출력해 구조를 확인한 뒤 코드를 작성하세요.

상태 코드: 200, 401, 402, 403, 429.

### 6.5 `GET /recent` (최신 등록 목록)

![최신 등록 목록 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_recent.png)

| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `limit` | integer | 아니오 | 최대 50 |

전체 이용권 전용. 상태 코드: 200, 401, 402, 403, 429.

### 6.6 `GET /businesses/:id` (상세 1건)

![업체 상세 조회 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_business_detail.png)

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `id` | path | string | 예 | 업체 ID(검색 결과의 `id`) |

연락처는 가려져 반환됩니다. 상태 코드: 200, 401, 402, 403, 404(`NOT_FOUND`), 429.

### 6.7 `GET /businesses/:id/contacts` (연락처 원문)

![연락처 원문 조회 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_business_contacts.png)

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `id` | path | string | 예 | 업체 ID |

연락처 원문을 반환하는 경로입니다. 연락처에는 개인정보가 될 수 있는 값(대표자 휴대폰, 이메일 등)이 포함될 수 있어, 저장·이용 전 [06 자주 묻는 질문](06-자주-묻는-질문.md)의 광고성 정보 전송 항목을 확인하세요. 응답 필드 정의는 공개 문서에 없습니다. 상태 코드: 200, 401, 402, 403, 404, 429.

### 6.8 `GET /businesses/export.csv`

![CSV 내려받기 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_export_csv.png)

| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `limit` | integer | 아니오 | 행 수 |

응답 `Content-Type` 은 `text/csv` 이며 하루 행 한도가 적용됩니다(수치는 공개 문서에 없음. 웹 엑셀 다운로드의 한도는 [05 요금과 크레딧](05-요금과-크레딧.md)). 결과가 없으면 404 `EMPTY` 입니다. 이 경로에 검색 조건(`q` 등)을 넘길 수 있는지는 명세에 정의되어 있지 않습니다. 상태 코드: 200, 401, 402, 403, 404, 429.

### 6.9 `POST /biz/validate` (사업자번호 진위 확인)

![사업자번호 진위 확인 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_biz_validate.png)

| 필드(JSON 본문) | 타입 | 필수 | 설명 |
|---|---|---|---|
| `bizNo` | string | 둘 중 하나 | 사업자번호 1건. 예시 `"1234567890"` |
| `bizNos` | string 배열 | 둘 중 하나 | 사업자번호 여러 건, 최대 100개 |

```bash
curl -X POST "https://startdb.kr/api/v1/biz/validate" \
  -H "Authorization: Bearer sk_sdb_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bizNos":["1234567890","0987654321"]}'
```

크레딧은 문서상 1입니다. 호출당인지 번호당인지는 문서에 명시되어 있지 않으니, 처음에는 소량으로 호출해 `X-Credits-Charged` 헤더로 확인하세요. 100건을 넘기면 400 `TOO_MANY` 입니다. 위 번호는 형식을 보여 주는 가짜 예시입니다. 응답 필드 정의는 공개 문서에 없습니다. 상태 코드: 200, 400, 401, 402, 429.

### 6.10 `GET /biz/detail/:bizNo` (외부 기업정보 조회)

![외부 기업정보 조회 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_biz_detail.png)

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `bizNo` | path | string | 예 | 사업자번호 10자리 |

호출당 60크레딧입니다. 웹의 "사업자번호 상세조회"와 같은 성격의 외부 기업정보 조회로 안내됩니다. 명세의 403 설명이 "전체 이용권이 아니거나 계정 일시정지"로 적혀 있어, 이 경로도 전체 이용권 계정이 대상일 수 있습니다. 확실하지 않으므로 사용 전 고객센터에 확인하세요. 응답 필드 정의는 공개 문서에 없습니다. 상태 코드: 200, 401, 402, 403, 429.

## 7. MCP 서버

![MCP 서버 엔드포인트·지원 메서드·제공 도구 정리](../images/api/startdb_mcp.png)

| 항목 | 내용 |
|---|---|
| 주소 | `POST https://startdb.kr/api/mcp` |
| 인증 | REST와 같은 API 키 |
| 지원 메서드 | `initialize`, `tools/list`, `tools/call` |
| 도구 | `search_businesses`, `get_business`, `get_business_contacts`, `get_stats`, `list_facets` |
| 크레딧 | REST와 동일하게 호출 성공 시에만 차감, 전체 이용권 범위 안 0 |

도구별 입력 스키마는 공개 문서에 적혀 있지 않습니다. `tools/list` 호출 결과로 확인하세요. 공개된 클라이언트 설정 예시는 다음과 같습니다.

```json
{
  "mcpServers": {
    "startdb": {
      "url": "https://startdb.kr/api/mcp",
      "headers": { "Authorization": "Bearer sk_sdb_YOUR_API_KEY" }
    }
  }
}
```

홈 화면은 AI 에이전트에 MCP를 연결하면 "강남 카페 신규 업체" 같은 요청을 대화에서 바로 조회할 수 있다고 안내합니다. 클라이언트별 설정 위치와 방법은 각 도구의 문서를 따르세요. 연결 절차 전체는 [04 연동 가이드](04-연동-가이드.md)에 있습니다.

## 8. OpenAPI 명세 가져오기

![OpenAPI 명세 API 엔드포인트·요금·요청 파라미터 정리](../images/api/startdb_openapi.png)

`GET https://startdb.kr/api/v1/openapi.json` 은 키 없이 호출할 수 있고 OpenAPI 3.0.3 형식입니다. Postman이나 Swagger 도구에서 가져올 수 있다고 안내됩니다. 다만 명세의 응답 스키마는 대부분 `ok` 필드만 정의하고 있어, 응답 본문의 세부는 [03-1 업체 응답 필드](03-1-업체-응답-필드.md)의 공개 예시와 실제 호출 결과로 보완해야 합니다.

## 9. 공개 문서에 없는 항목

| 항목 | 상태 |
|---|---|
| 파라미터별 허용값·기본값·최대값(`fresh`, `sort`, `size`) | 공개 문서에 없음 |
| 검색 응답의 목록 래퍼 필드명, 페이지 정보 필드 | 공개 문서에 없음 |
| `/plans`, `/credit-costs`, `/facets`, `/stats`, `/contacts`, `/biz/*` 의 응답 필드 | 공개 문서에 없음 |
| CSV의 하루 행 한도 수치 | 공개 문서에 없음 |
| 분당 120회 외의 속도 제한 세부 규칙, 계정 호출 한도 수치 | 공개 문서에 없음 |
| 401·402·429 외 오류 메시지 목록, 5xx 정의 | 공개 문서에 없음 |
| 웹훅, 공식 SDK 패키지 | 확인되지 않음(공개 API 없음으로 취급) |
| Python 공식 예제 | 공개 문서에 없음. [04 연동 가이드](04-연동-가이드.md)의 Python 예제는 같은 헤더 규칙으로 작성한 예시 |

문의: info@codeline.kr (평일 10:00-18:00, 이메일 문의 기준)

#스타트디비 #기업DBAPI #사업자정보API #사업자번호진위확인 #RESTAPI #OpenAPI #MCP #사업자DB #API개발가이드
