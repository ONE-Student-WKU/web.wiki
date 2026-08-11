# API 설계 (v4.0 — 피벗판)

> 기존 v3.5는 원광대 인트라넷 전 영역(학적/시간표/수업/출결/성적/등록)을 mock으로 재현하는 설계였습니다.
> 실제 학교 데이터를 가져올 수 없어 전부 허구였던 한계 때문에, **학생이 직접 입력한 자기 학사정보 + 원광대 실제 학칙·이수규정을 근거로 답하는 AI**로 방향을 바꿨습니다 (에브리타임 + 학칙 RAG 챗봇).
> 완성해야 할 화면은 **4개**뿐입니다: 로그인, 홈(AI 챗봇), 과목 관리(목록형·시간표형·성적요약 통합), 졸업요건 진단.
> **2026-08-12 갱신**: 학과 개편(2026학번부터 "공학3계열" 광역단위 모집) 확인에 따라 온보딩·과목 관리 API를 갱신했습니다. 자세한 배경은 [ERD-설계](ERD-설계) 참고.

## 0. 공통 규칙

### 0.1 응답 포맷
```json
{
  "status": 200,
  "code": "STRING_CODE",
  "message": null,
  "data": { }
}
```
- `status`: HTTP 상태 코드와 동일
- `code`: SCREAMING_SNAKE_CASE, 화면별 고유값
- `data`: 성공 시 payload, 실패 시 보통 `null`

### 0.2 공통 에러 코드
| status | code | 설명 |
|---|---|---|
| 401 | UNAUTHORIZED | 로그인 필요 |
| 500 | INTERNAL_SERVER_ERROR | 서버 오류 |

### 0.3 인증
세션 기반 (`req.session.userId`), `requireAuth` 미들웨어 적용. 로그인은 **이메일 + 비밀번호** 방식 (원광대 웹정보 로그인과 동일한 느낌).

### 0.4 스코프 밖 (다루지 않음)
휴학/복학, 자퇴, 환불, 등록금 고지서, 전자출결관리, 공결 신청, 수업평가, 교수 시간표 검색, 강의계획서 검색, 홈 바로가기 커스터마이징, 공지사항 — 전부 이번 설계에서 제외합니다. mock 신청 플로우 자체가 무의미하다고 판단했습니다.

### 0.5 AI 챗봇 답변 원칙 (확정)
- **근거 문서(학칙/이수규정 청크)에 없는 내용은 "정확히 모른다"고 답합니다.** 임의 해석 금지.
- 답변에는 근거가 된 `regulation_chunks`를 인용 형태로 함께 반환합니다 (화면에 "출처: 학칙 O조" 형태로 표시).
- 학생 개인 데이터(수강과목/성적)가 필요한 질문은 `student_courses`, `curriculum_requirements`를 함께 조회해 답변에 반영합니다.
- 이 서비스는 비공식 참고용이며, 확정적 의사결정(휴학 등)은 반드시 학교 공식 채널로 재확인하도록 안내 문구를 포함합니다.

---

## 1. 인증

### 1.1 회원가입
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/auth/signup` | `email, password, name` | 이메일 UNIQUE. 가입은 최소 정보만 받고, 학과/입학년도/편입여부는 가입 후 [1.3 온보딩](#13-온보딩)에서 별도로 받음 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"SIGNUP_SUCCESS", "data":{ "id":1, "email":"hong@example.com", "name":"홍길동", "onboardingCompleted":false } }` |
| 409 | `{ "status":409, "code":"EMAIL_ALREADY_EXISTS", "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_EMAIL", "data":null }` / `REQUIRED_PASSWORD` / `REQUIRED_NAME` |

### 1.2 로그인 / 로그아웃
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/auth/login` | `email, password` | 성공 시 세션 발급. `onboardingCompleted:false`면 프론트가 온보딩 화면으로 보냄 |
| POST | `/api/auth/logout` | - | 세션 종료 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"LOGIN_SUCCESS", "data":{ "id":1, "email":"hong@example.com", "name":"홍길동", "onboardingCompleted":true } }` |
| 401 | `{ "status":401, "code":"INVALID_CREDENTIALS", "data":null }` |
| 200 | `{ "status":200, "code":"LOGOUT_SUCCESS", "data":null }` |

### 1.3 온보딩
> 가입 직후 1회 진행하는 추가 정보 입력. 학과는 이제 2건(컴퓨터·소프트웨어공학과 ~2025학번 / 공학3계열 2026학번~)이라 드롭다운 선택형이 필수가 됐습니다. 입학년도/편입 여부는 학번별로 이수규정이 갈리는 경우가 있어 [졸업요건 진단](#4-졸업요건-진단)에서 사용.

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/onboarding/departments` | - | 학과 선택 드롭다운용 목록 (현재 2건) |
| GET | `/api/onboarding/tracks?departmentId=` | `departmentId` | 세부전공(트랙) 드롭다운용 목록. 공학3계열처럼 광역단위 학과만 결과가 있고, 그 외 학과는 빈 배열 |
| POST | `/api/onboarding` | `departmentId, admissionYear, enrollmentType, trackId?, majorChangeGrade?` | `enrollmentType`: `GENERAL`(일반재학생) / `TRANSFER_ADMISSION`(편입생) / `MAJOR_CHANGE`(전과생). `trackId`는 광역단위 학과이고 이미 2학년 이상이라 트랙을 선택한 상태일 때만 전달(선택값). `majorChangeGrade`는 `enrollmentType=MAJOR_CHANGE`일 때만 같이 받음(몇 학년에 전과했는지 — 이미 벌어진 과거 사실이라 온보딩 시점에 물어봄). `requireAuth` 필요 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"DEPARTMENTS_SUCCESS", "data":[ { "id":1, "name":"컴퓨터·소프트웨어공학과" }, { "id":2, "name":"공학3계열" } ] }` |
| 200 | `{ "status":200, "code":"TRACKS_SUCCESS", "data":[ { "id":1, "name":"컴퓨터·소프트웨어공학전공" }, { "id":2, "name":"게임콘텐츠학전공" } ] }` |
| 200 | `{ "status":200, "code":"ONBOARDING_SUCCESS", "data":{ "departmentId":1, "admissionYear":2023, "enrollmentType":"GENERAL", "trackId":null, "majorChangeGrade":null } }` |
| 400 | `REQUIRED_DEPARTMENT_ID` / `REQUIRED_ADMISSION_YEAR` / `REQUIRED_ENROLLMENT_TYPE` / `INVALID_ENROLLMENT_TYPE` / `REQUIRED_MAJOR_CHANGE_GRADE`(`enrollmentType=MAJOR_CHANGE`인데 누락 시) |
| 409 | `{ "status":409, "code":"ONBOARDING_ALREADY_COMPLETED", "data":null }` — 이미 온보딩 끝낸 계정이 재요청한 경우 |

> **확정**: `POST /api/onboarding`은 최초 1회 전용으로 고정합니다(재요청은 그대로 409). 이후에 학과/전과/트랙이 실제로 바뀌는 경우(예: 재학 중 전과)는 별도 재요청이 아니라 2.2(프로필 수정)의 `PATCH /api/me`로 처리합니다 — 온보딩(최초 설정)과 이후 변경을 API 레벨에서 분리해, "이게 최초 설정인지 수정인지" 헷갈릴 여지를 없앴습니다.
> 복수전공(대상 학과)/자기계발심층상담 참여 횟수도 마찬가지로 온보딩엔 없고 2.2에서 갱신합니다.

---

## 2. 홈 · AI 챗봇

### 2.1 내 프로필 조회
| Request method | url | 설명 |
|---|---|---|
| GET | `/api/me` | 홈 화면 인사말/헤더용 기본 정보 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ME_SUCCESS", "data":{ "id":1, "name":"홍길동", "department":"컴퓨터·소프트웨어공학과", "onboardingCompleted":true, "admissionYear":2023, "enrollmentType":"GENERAL", "secondDepartment":null, "careerCounselingCount":3 } }` |

### 2.2 프로필 수정
> 홈 화면 좌측 하단 프로필 영역에서 처리. 온보딩(1.3)은 최초 1회 전용이라, 그 이후에 바뀌는 값은 전부(가벼운 것/무거운 것 구분 없이) 이 API 하나로 통일합니다.
> - **가벼운 필드**: `secondDepartmentId`(복수전공 대상 학과), `careerCounselingCount`(상담 횟수) — 다른 데 영향 없이 그 자체로 끝남
> - **무거운 필드**: `departmentId`/`admissionYear`/`enrollmentType`/`majorChangeGrade`/`trackId` — 이 값들이 바뀌면 [졸업요건 진단](#4-졸업요건-진단)이 적용받는 `curriculum_requirements` 자체가 통째로 바뀝니다(예: 재학 중 실제 전과). 한 엔드포인트에 같이 두기로 했지만, 프론트에서는 이 둘을 시각적으로 구분해서(예: "학적 정보 변경은 신중하게 확인해주세요" 같은 안내) 사용자가 가볍게 여기지 않도록 하는 걸 권장합니다.
> - 챗봇 대화로 상담 횟수를 자동 증가시키는 연동(예: "상담 받았어, 추가해줘")은 추후 과제로 미룹니다.

| Request method | url | body | 설명 |
|---|---|---|---|
| PATCH | `/api/me` | `secondDepartmentId?, careerCounselingCount?, departmentId?, admissionYear?, enrollmentType?, majorChangeGrade?, trackId?` | 보낸 필드만 갱신. `requireAuth` 필요 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ME_UPDATE_SUCCESS", "data":{ "secondDepartmentId":2, "careerCounselingCount":4 } }` |
| 404 | `{ "status":404, "code":"DEPARTMENT_NOT_FOUND", "data":null }` — 존재하지 않는 `secondDepartmentId`/`departmentId` |
| 400 | `INVALID_ENROLLMENT_TYPE` / `REQUIRED_MAJOR_CHANGE_GRADE`(`enrollmentType=MAJOR_CHANGE`로 바꾸는데 누락 시) — 1.3과 동일한 검증 규칙 재사용 |

### 2.3 챗봇 대화
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/chat/conversations/current` | - | 가장 최근 대화(`last_active_at` 기준) 이어서 조회, 없으면 새로 생성 |
| POST | `/api/chat/messages` | `conversationId, message` | 질문 전송. 서버는 (1) 질문을 임베딩 → `regulation_chunks` 유사도 검색(서버 코사인 유사도 계산, ERD 7번 참고), (2) 필요 시 `student_courses`/`curriculum_requirements` 조회, (3) Claude API 호출 후 응답 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"CHAT_MESSAGE_SUCCESS", "data":{ "role":"assistant", "content":"전공필수 3과목이 더 필요해요.", "citedChunks":[ { "chunkId":12, "documentTitle":"컴퓨터·소프트웨어공학과 이수규정", "excerpt":"..." } ] } }` |
| 200 | `{ "status":200, "code":"NO_GROUNDING_FOUND", "data":{ "role":"assistant", "content":"관련 규정을 찾지 못했어요. 학사지원과에 직접 확인해주세요." } }` — 근거 문서에서 못 찾았을 때 (0.5 원칙) |

> **모델 선정(확정)**: Claude Haiku 4.5를 기본으로 씁니다. 이 챗봇이 하는 일은 검색으로 이미 찾아준 근거 자료를 요약·답변하는 것이라(어려운 추론이 아님) 저비용 모델로 충분하다고 판단했고, 실제 사용해보고 품질 이슈가 있으면 Sonnet으로 승격을 검토합니다.

---

## 3. 과목 관리 (목록형 · 시간표형 · 성적요약 통합)

### 3.1 개설과목 카탈로그 검색
| Request method | url | query | 설명 |
|---|---|---|---|
| GET | `/api/courses/catalog?keyword=` | `keyword` | 과목 추가 시 검색해서 담기용. **전공 과목만** 대상(교양은 카탈로그가 없음 — 3.2 참고) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"CATALOG_SEARCH_SUCCESS", "data":[ { "courseId":124, "name":"빅데이터", "section":"01", "professor":"이상원", "credits":3, "category":"전공선택", "schedule":[{"day":"월","period":1},{"day":"월","period":2}] } ] }` |

> ~~카탈로그의 요일/교시 데이터는 아직 미수집 상태~~ → `course_schedules` 테이블에 시딩 완료되어 있어 `schedule` 필드는 이 테이블과 조인해서 채웁니다 (해결됨).
> ~~`courseId`는 `"374124-01"`(학수번호-분반) 문자열~~ → **정정**: 자동증가 정수로 변경(ERD 4번 참고). 학수번호는 더 이상 저장·노출하지 않습니다.

### 3.2 내 수강·성적 목록 조회 / 추가 / 수정 / 삭제
> **전공은 카탈로그 검색, 교양(또는 카탈로그에 없는 전공 과목)은 직접 입력**입니다. 다만 직접 입력이라고 전부 자유 텍스트는 아닙니다 — **자유 텍스트는 과목명(`name`)뿐**이고, `category`(이수구분)와 `letterGrade`(학점)는 둘 다 정해진 값 중에서 고르는 드롭다운입니다(카탈로그 선택 경로든 직접 입력 경로든 동일하게 검증). 과목명만 다양해서 자유 입력이 필요했던 거지, 이수구분·학점까지 자유 텍스트로 둘 이유는 없다고 판단했습니다.
> - `category` 선택지: `전공필수` / `전공선택` / `교양필수` / `교양선택` / `일반선택` (courses.category와 동일한 ENUM, ERD 4번 참고)
> - `letterGrade` 선택지: `A+` / `A0` / `B+` / `B0` / `C+` / `C0` / `D+` / `D0` / `F`

| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/my-courses?year=&semester=` | - | 목록형 화면. 생략 시 전체 학기 반환 |
| POST | `/api/my-courses` | **(카탈로그)** `courseId, year, semester` 또는 **(직접입력)** `name, credits, category, year, semester` | 카탈로그 선택 시 `courseId`만, 직접 입력 시 `courseId` 없이 나머지 3개 필드로. `category`는 직접 입력 경로에서도 위 5개 값 중 드롭다운으로 고름(자유 텍스트 아님) |
| PATCH | `/api/my-courses/:id` | `midterm?, final?, attendanceScore?, assignment?, etc?, letterGrade?` | 성적 직접 입력/수정. `letterGrade`는 위 9개 값 중 드롭다운 |
| DELETE | `/api/my-courses/:id` | - | 잘못 추가한 과목 삭제 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"MY_COURSES_SUCCESS", "data":[ { "id":10, "courseId":124, "name":"빅데이터", "professor":"이상원", "credits":3, "category":"전공선택", "year":2026, "semester":2, "midterm":38.0, "final":40.0, "letterGrade":"A+" } ] }` |
| 201 | `{ "status":201, "code":"MY_COURSE_ADD_SUCCESS", "data":{ "id":10 } }` |
| 400 | `REQUIRED_YEAR` / `REQUIRED_SEMESTER` (공통), `REQUIRED_NAME` / `REQUIRED_CREDITS` / `REQUIRED_CATEGORY` (직접입력 경로에서 `courseId` 없이 필드 누락 시) |
| 404 | `{ "status":404, "code":"COURSE_NOT_FOUND", "data":null }` — 카탈로그 경로에서 존재하지 않는 `courseId` |
| 409 | `{ "status":409, "code":"COURSE_ALREADY_ADDED", "data":null }` — 같은 학기 같은 과목 중복 추가 (POST) |
| 404 | `{ "status":404, "code":"MY_COURSE_NOT_FOUND", "data":null }` — PATCH/DELETE 대상이 없거나 본인 소유가 아님 |
| 200 | `{ "status":200, "code":"MY_COURSE_UPDATE_SUCCESS", "data":{ "id":10 } }` (PATCH) |
| 200 | `{ "status":200, "code":"MY_COURSE_DELETE_SUCCESS", "data":null }` (DELETE) |
| 400 | `{ "status":400, "code":"INVALID_LETTER_GRADE", "data":null }` — 정의된 학점 값(`A+/A0/B+/B0/C+/C0/D+/D0/F`) 밖의 값 |
| 400 | `{ "status":400, "code":"INVALID_CATEGORY", "data":null }` — 정의된 이수구분(`전공필수/전공선택/교양필수/교양선택/일반선택`) 밖의 값. `letterGrade`와 동일한 패턴으로 서버가 미리 검증(DB ENUM 에러를 그대로 흘려보내지 않음) |

### 3.3 시간표형 조회
| Request method | url | query | 설명 |
|---|---|---|---|
| GET | `/api/my-courses/timetable?year=&semester=` | `year, semester` | 3.2의 같은 데이터를 요일/교시 그리드 형태로 재구성해서 반환 (3.1의 `schedule` 필드 활용) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"TIMETABLE_SUCCESS", "data":[ { "day":"월", "period":1, "courseId":"374124-01", "name":"빅데이터" } ] }` |

### 3.4 전체 성적 요약
| Request method | url | 설명 |
|---|---|---|
| GET | `/api/my-courses/summary` | 학기별 취득학점/평균평점. 3.2 데이터를 `year, semester` 기준 집계 (별도 테이블 없이 계산) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"GRADE_SUMMARY_SUCCESS", "data":{ "bySemester":[ { "year":2026, "semester":2, "earnedCredits":15, "gpa":4.1 } ], "total":{ "earnedCredits":15, "gpa":4.1 } } }` |

---

## 4. 졸업요건 진단

### 4.1 졸업요건 진단 조회
| Request method | url | 설명 |
|---|---|---|
| GET | `/api/graduation-check` | 내 수강 이력(3.2)을 `curriculum_requirements`와 대조해서 카테고리별 진행률 계산 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"GRADUATION_CHECK_SUCCESS", "data":{ "categories":[ { "category":"전공필수", "requiredCredits":42, "earnedCredits":30, "remainingCredits":12, "missingCourses":["운영체제","데이터통신"] } ], "totalRemainingCredits":12, "notes":["2017~2025학번 교양 세부 이수기준은 확인된 자료가 없어 정확한 안내가 어렵습니다. 학사지원과(063-850-5228)에 문의해주세요."] } }` |

> ~~이수규정 자체가 아직 미수집 상태입니다~~ → 원문은 확보됨(ERD 6번 참고), `curriculum_requirements`/`curriculum_required_courses` DB 시드가 아직 안 된 상태입니다. 단, 2017~2025학번의 교양 학점 세부 분해는 원문 자체가 구조적으로 존재하지 않는 것으로 확인되어 이 학번 구간은 교양 카테고리에 한해 `notes` 필드로 "확인된 자료 없음"을 안내하는 방식을 검토 중입니다(0.5 원칙과 동일한 맥락).

---

## 5. 남은 확인 사항
- ~~카탈로그 51개 과목의 요일/교시 데이터 재수집 필요~~ → 해결됨 (`course_schedules` 시딩 완료)
- ~~컴퓨터·소프트웨어공학과 이수규정 원문 확보 필요~~ → 원문은 확보됨(`db/regulations/`, `db/curriculum/`), `curriculum_requirements`/`curriculum_required_courses` DB 시드는 아직 미착수 (4.1 참고)
- ~~학칙 원문 확보~~ → 해결됨(`db/regulations/_source/`, 원광대 통합규정관리시스템에서 전문 확보)
- ~~전과/복수전공/자기계발상담 관련 필드를 갱신하는 API가 아직 없음~~ → **확정**: `major_change_grade`는 온보딩(1.3)에서 조건부로 받고, 그 외 재학 중 바뀌는 값(복수전공/상담횟수/학과·전과·트랙 자체 변경)은 전부 2.2(`PATCH /api/me`) 하나로 통일. 챗봇 연동(자연어로 상담 횟수 증가)은 추후 과제
- ~~`ONBOARDING_ALREADY_COMPLETED` 재요청 시 수정 허용할지~~ → **확정**: 온보딩은 최초 1회 전용 유지(재요청은 그대로 409), 이후 변경은 전부 2.2로 통일(1.3 참고)
- ~~`INVALID_CATEGORY` 서버 검증 로직 확정 필요~~ → **확정**: `letterGrade`와 동일한 패턴으로 서버 사전 검증 (3.2 참고)
- ~~Claude API 모델 티어 및 임베딩 모델 선정~~ → **확정**: Haiku 4.5로 시작(2.3 참고). 임베딩 저장은 `regulation_chunks.embedding` JSON + 서버 코사인 유사도 계산(ERD 7번 참고)
- 청크 분할 방식은 확정됨(정리 문서 `###` 단위 + 원문 조 단위, ERD 7번 참고)이나 실제 청킹 스크립트 실행과 `regulation_documents`/`regulation_chunks` 시드는 아직 미착수
- 마이크로디그리는 스코프 제외로 확정 (졸업 필수요건 아닌 순수 선택 인증)
- 공학3계열 학생의 이수유형 중 전공심화형만 지원, 복수전공형/전공융합형은 스코프 제외로 확정
