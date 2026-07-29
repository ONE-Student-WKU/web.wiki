# API 설계 (초안 v3)

> [Home](Home)의 기능 리스트 + 화면 목업을 근거로 작성했습니다.
> 이 프로젝트는 **mock 데이터 기반의 예시 시스템**입니다. "신청" 버튼을 누르면 실제 인트라넷에 신청되는 게 아니라, 이 시스템 DB 안에서 마치 신청이 접수된 것처럼 상태만 바뀝니다. **승인자가 존재하지 않으므로 승인/반려 액션은 설계에 포함하지 않습니다.**
> 이번 버전부터 **실제 회원가입/로그인** 기능이 이 문서 범위에 들어왔고, 신규 가입 학생마다 학사 데이터를 어떻게 채울지는 "템플릿 배정" 방식을 기본안으로 제안 중입니다 (`0.7` 참고, **확인 필요**).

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
- `status` : HTTP 상태 코드와 동일한 값
- `code` : SCREAMING_SNAKE_CASE. 화면/상황별로 고유하게 부여해서 프론트가 이 값만 보고 분기 처리
- `message` : 사람이 읽는 문구. 프론트가 `code → 안내 문구` 매핑을 갖고 있으면 `null`로 내려도 됨
- `data` : 성공 시 payload, 실패 시 보통 `null`

> "환불대상자가 아닙니다", "수업 평가 기간이 아닙니다" 같은 안내는 사용자 잘못이 아닌 상태 안내이므로 `status:200` + 상황별 `code`로 표현합니다.

### 0.2 공통 에러 코드
아래는 모든 API에 공통 적용되며, 이후 각 엔드포인트 표에서는 생략합니다.
| status | code | 설명 |
|---|---|---|
| 401 | UNAUTHORIZED | 로그인 필요 |
| 500 | INTERNAL_SERVER_ERROR | 서버 오류 |

필수값 검증은 **필드별로 세분화된 코드**(`REQUIRED_REASON`, `REQUIRED_CHANGE_TYPE` 등)를 사용합니다 (`VALIDATION_ERROR` 하나로 뭉치지 않음 — 확정).

### 0.3 인증
세션 기반 (`req.session.userId`), `requireAuth` 미들웨어 적용. **회원가입/로그인은 이 앱의 실제 기능**이라 이 문서에 포함합니다 (자세한 내용은 [1. 인증](#1-인증)). 단, "비밀번호 변경"만 외부 사이트 클론 영역이라 제외.

### 0.4 첨부파일
**이번 스코프에서 제외 (후순위 기능).** 휴복학/자퇴/공결/환불 신청 모두 첨부파일 없이 텍스트 사유만 받습니다.

### 0.5 "신청" 계열 공통 규칙
- 승인자가 없는 mock 환경이므로, 신청 API는 상태를 `PENDING`으로 바꾸는 것까지만 처리합니다. `APPROVED`로 바뀌는 승인 액션은 만들지 않습니다.
- 동일 유형으로 이미 `PENDING`인 신청이 있으면 재신청은 `409 ALREADY_PENDING_REQUEST` (**1건만 허용, 확정**).
- 취소(신청철회)는 정해진 신청기간 내 + `PENDING` 상태일 때만 가능하며, 취소 흐름 자체는 데모에서 보여줄 예정이라 DELETE API를 유지합니다 (**확정**).
- **기간 판단**: `GET` 목록/조회 API는 기간과 무관하게 있는 데이터를 그대로 반환합니다. "지금 신청 가능한 기간인지"는 프론트가 [0.6의 `academic_calendar`](#06-새로-필요한-데이터-모델)를 별도로 조회해서 배너/버튼 비활성화로 안내합니다. 실제 `POST`(신청) 시점에는 서버가 한 번 더 검증해서 기간이 아니면 `200 NOT_IN_XXX_PERIOD`로 막습니다.
- **학기 파라미터(`year`/`semester`)**: 이번 1차 스코프에서는 로그인 학생의 **현재 학기 기준으로 고정**해서 응답합니다. 과거 학기를 자유롭게 선택 조회하는 기능은 추후 지원 예정이며, API 시그니처에는 파라미터를 남겨두되 서버가 무시하고 현재 학기로 응답해도 무방합니다.

### 0.6 새로 필요한 데이터 모델
현재 `db/schema.sql`은 `students / notices / courses / student_courses / grades`뿐입니다.

**공유 카탈로그 (모든 학생이 공통으로 참조)**
- `colleges` / `departments` : 단과대/학과 마스터 (시간표 검색, 회원가입 학과 선택에도 사용)
- `professors` : 교수 마스터. **인원 규모는 0.7 템플릿 전략과 연동해서 재검토** (확인 필요)
- `courses` : 과목 마스터(courseCode, courseName, credits, category) — 시간/분반과 분리
- `course_offerings` : **학기별 개설강좌**. `offeringId`(surrogate PK) + `UNIQUE(courseCode, year, semester, section)` 복합 유니크 제약. 요일/교시/강의실/담당교수를 여기에 저장.
  > "복합키 구조"로 진행하되, 실제 구현은 자동증가 PK + 복합 UNIQUE 인덱스 조합을 추천합니다. `attendance_records`, `student_courses`, `grades` 등 자식 테이블이 4개 컬럼을 전부 FK로 들고 다니지 않고 `offeringId` 하나만 참조하면 되어 관리가 훨씬 쉬워집니다. 순수 다중 컬럼 PK를 원하시면 말씀해주세요.
- `academic_calendar` : 학사일정 mock (`type`: LEAVE_APPLICATION / WITHDRAWAL_APPLICATION / OFFICIAL_LEAVE_APPLICATION / COURSE_EVALUATION / GRADE_CORRECTION / TUITION_INVOICE 등, `year`, `semester`, `startDate`, `endDate`)

**학생 개인 데이터 (가입 시 생성)**
- `students` 확장 : `college`, `department`, `grade`, `admissionYear`, `advisorProfessorId`, `templateId`
- `student_courses`, `grades`, `attendance_records`, `academic_status_requests`, `official_leave_requests`, `course_evaluations`, `grade_correction_requests`, `completed_course_summary`/`completed_course_items`, `tuition_invoices`, `refund_requests`
- `home_shortcuts` : 학생별 홈 화면 바로가기 커스터마이징
- `chat_conversations` / `chat_messages` : 챗봇 대화 이력

### 0.7 (제안, 확인 필요) 신규 가입 학생 데이터 채우기 전략
실제 회원가입이 열리면 가입자마다 시간표·성적·출결 데이터가 있어야 합니다. **"템플릿 배정" 방식을 제안**합니다.

- 미리 몇 개의 "학생 프로필 템플릿"(예: 컴퓨터·소프트웨어공학과 3학년, 간호학과 2학년 등)을 시드로 만들어둡니다.
- 회원가입 시 학생이 선택한 학과에 맞는 템플릿을 배정하고, 템플릿의 과목/성적/출결 데이터를 **그 학생 소유의 행(row)으로 복사**합니다 (템플릿 원본을 공유 참조하면 한 학생의 수업평가 제출/성적정정 요청이 다른 학생에게도 보이는 문제가 생기므로, 반드시 복사).
- 회원가입 시 학과 선택지는 템플릿이 준비된 학과로 제한 (`GET /api/common/departments`가 이 목록을 제공).
- `professors`/`courses`는 템플릿에 포함된 학과 수만큼만 있으면 되므로, 가입자 수와 무관하게 소규모(예: 2~3개 학과, 교수 10명 내외)로 시작 가능.

이 방향으로 진행해도 될지, 템플릿 개수/대상 학과를 몇 개로 시작할지 확인 부탁드립니다.

---

## 1. 인증

### 1.1 회원가입
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/auth/signup` | `password: String, name: String, department: String` | `studentId`는 서버가 자동 발급 (**확인 필요**: 입학년도+순번 형태로 생성할지, 사용자가 직접 입력하게 할지) |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"SIGNUP_SUCCESS", "message":null, "data":{ "studentId":"20268421", "name":"홍길동", "department":"컴퓨터·소프트웨어공학과" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"UNSUPPORTED_DEPARTMENT", "message":null, "data":null }` |

가입 성공 시 서버 내부적으로 0.7의 템플릿 데이터 복사가 함께 일어납니다.

### 1.2 로그인 / 로그아웃
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/auth/login` | `studentId: String, password: String` | 세션 발급 |
| POST | `/api/auth/logout` | - | 세션 종료 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"LOGIN_SUCCESS", "message":null, "data":{ "studentId":"20268421", "name":"홍길동" } }` |
| 401 | `{ "status":401, "code":"INVALID_CREDENTIALS", "message":null, "data":null }` |

> 비밀번호 변경은 여전히 외부 사이트 클론 영역이라 제외합니다.

---

## 2. 공용 정보 (`/api/me`, `/api/common`)

### 2.1 내 프로필 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/me` | - | 로그인한 학생의 기본 프로필 + 지도교수. 홈 화면 좌측 하단 프로필 위젯 등 **전역적으로 재사용**되는 공용 엔드포인트 (MyPage 전용 API였던 것을 여기로 이동) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ME_SUCCESS", "message":null, "data":{ "studentId":"20232338", "name":"홍길동", "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "grade":2, "advisorProfessor":{ "professorId":"P1023", "name":"이상원" } } }` |

### 2.2 단과대/학과 목록 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/common/departments` | - | 학과별시간표 검색창, 회원가입 학과 선택 등에서 공통 사용 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"DEPARTMENT_LIST_SUCCESS", "message":null, "data":[ { "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과" } ] }` |

### 2.3 학사일정 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/common/academic-calendar?year=&semester=` | - | 신청형 기능들의 기간 배너 표시용 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ACADEMIC_CALENDAR_SUCCESS", "message":null, "data":[ { "type":"COURSE_EVALUATION", "year":2026, "semester":1, "startDate":"2026-06-01", "endDate":"2026-06-14" } ] }` |

### 2.4 홈 화면 바로가기
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/home/shortcuts` | - | 내가 설정한 바로가기 목록 |
| PUT | `/api/home/shortcuts` | `shortcuts: [{ key: String, order: Number }]` | 바로가기 구성 전체 교체 (추가/삭제/순서변경 모두 이 API로 처리) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"SHORTCUTS_SUCCESS", "message":null, "data":[ { "key":"timetable", "label":"시간표", "icon":"calendar", "path":"/timetable/registration", "order":1 } ] }` |

---

## 3. 정보서비스 › 학적관리

### 3.1 휴·복학 신청 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/academic-status/leave` | - | 학적 변동(휴학/복학) 내역 목록 (하나의 표로 통합 조회) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"LEAVE_LIST_SUCCESS", "message":null, "data":[ { "requestId":1, "requestYear":2026, "requestSemester":2, "submittedAt":"2026-07-18", "changeType":"GENERAL_LEAVE", "reason":"가사휴학", "returnYear":2027, "returnSemester":2, "status":"PENDING" } ] }` |

### 3.2 휴·복학 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/academic-status/leave` | `changeType: String, reason: String, returnYear?: Number, returnSemester?: Number` | `changeType`: GENERAL_LEAVE\|MILITARY_LEAVE\|STARTUP_LEAVE\|PARENTAL_LEAVE\|RETURN. `returnYear/returnSemester`는 휴학 신청 시에만 필수, 복학(`RETURN`) 신청 시에는 생략 가능 (신청 자체가 그 학기 복학 의미) |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"LEAVE_REQUEST_SUCCESS", "message":null, "data":{ "requestId":12, "status":"PENDING", "changeType":"GENERAL_LEAVE", "submittedAt":"2026-07-29" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_CHANGE_TYPE", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_REASON", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"ALREADY_PENDING_REQUEST", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_LEAVE_APPLICATION_PERIOD", "message":null, "data":null }` |

### 3.3 휴·복학 신청 취소
| Request method | url | body | 설명 |
|---|---|---|---|
| DELETE | `/api/academic-status/leave/:requestId` | - | 신청 취소 (`PENDING` 상태만 가능) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"LEAVE_CANCEL_SUCCESS", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"REQUEST_NOT_FOUND", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"NOT_CANCELABLE_STATUS", "message":null, "data":null }` |

### 3.4 자퇴 신청 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/academic-status/withdrawal` | - | 자퇴 신청 내역 목록 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"WITHDRAWAL_LIST_SUCCESS", "message":null, "data":[ { "requestId":7, "requestYear":2026, "requestSemester":2, "submittedAt":"2026-07-20", "reason":"개인사정", "status":"PENDING", "refundRequestId":null } ] }` |

### 3.5 자퇴 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/academic-status/withdrawal` | `reason: String` | 승인단계 없이 신청 시 즉시 `PENDING` 상태로 저장 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"WITHDRAWAL_REQUEST_SUCCESS", "message":null, "data":{ "requestId":7, "status":"PENDING", "submittedAt":"2026-07-29" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_REASON", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"ALREADY_PENDING_REQUEST", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_WITHDRAWAL_APPLICATION_PERIOD", "message":null, "data":null }` |

### 3.6 자퇴 신청 취소
| Request method | url | body | 설명 |
|---|---|---|---|
| DELETE | `/api/academic-status/withdrawal/:requestId` | - | 신청 취소 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"WITHDRAWAL_CANCEL_SUCCESS", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"NOT_CANCELABLE_STATUS", "message":null, "data":null }` |

> 자퇴 확정 후 노출되는 "환불신청" 버튼은 [8.3 환불 신청](#83-환불-신청)으로 연결됩니다.

---

## 4. 정보서비스 › 시간표관리

### 4.1 학과별(영역별) 시간표 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/timetable/department?year=&semester=&college=&department=` | - | `course_offerings`를 그대로 리스트업 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"DEPARTMENT_TIMETABLE_SUCCESS", "message":null, "data":[ { "grade":1, "category":"기전", "courseCode":"101288", "courseName":"정전개론(정전1)", "section":"01", "credits":2.0, "dayPeriod":"화34", "professor":"허석", "room":"[교학관]301강의실" } ] }` |

전공시간표가 없는 학과는 `data:[]`로 응답, 안내 문구는 프론트 고정 텍스트.

### 4.2 교수 시간표 검색
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/timetable/professor/search?year=&semester=&name=` | - | 교수명 검색 (동명이인 대비 목록 반환) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"PROFESSOR_SEARCH_SUCCESS", "message":null, "data":[ { "professorId":"P0512", "college":"공과대학", "department":"공학3계열 컴퓨터·소프트웨어공학전공", "professorName":"박혁규" } ] }` |

### 4.3 교수 시간표 상세
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/timetable/professor/:professorId?year=&semester=` | - | 특정 교수의 주간 시간표 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"PROFESSOR_TIMETABLE_SUCCESS", "message":null, "data":{ "department":"공학3계열 컴퓨터·소프트웨어공학전공", "professorName":"이상원", "weekly":[ { "day":"월", "period":1, "courseName":"빅데이터", "courseCode":"374124", "section":"01", "room":"[프라임관]컴퓨터소프트웨어공학 전산실2" } ] } }` |
| 404 | `{ "status":404, "code":"PROFESSOR_NOT_FOUND", "message":null, "data":null }` |

---

## 5. 정보서비스 › 수업관리

### 5.1 강의계획서 검색
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/courses/syllabus/search?year=&semester=&keyword=` | - | 과목명/학수번호로 검색해 진입 (교수시간표조회와 동일한 검색→상세 패턴) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"SYLLABUS_SEARCH_SUCCESS", "message":null, "data":[ { "courseCode":"374025", "courseName":"컴퓨터그래픽스", "section":"03", "professor":"정성태" } ] }` |

### 5.2 강의계획서 상세
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/courses/:courseId/syllabus?year=&semester=&section=` | - | 읽기 전용 시드 데이터 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"SYLLABUS_SUCCESS", "message":null, "data":{ "courseName":"...", "courseCode":"...", "professor":"...", "credits":3.0, "objective":"...", "weeklyPlan":[ { "week":1, "content":"..." } ], "evaluationMethod":"...", "textbook":"..." } }` |
| 404 | `{ "status":404, "code":"SYLLABUS_NOT_FOUND", "message":null, "data":null }` |

### 5.3 수강신청 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/courses/registration?year=&semester=` | - | 이 시스템 DB에 저장된 **확정된** 수강신청 결과 조회 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"REGISTRATION_SUCCESS", "message":null, "data":{ "studentId":"20232338", "name":"홍길동", "year":2026, "semester":2, "totalCredits":21.0, "courses":[ { "courseCode":"374124", "courseName":"빅데이터", "section":"01", "credits":3.0, "dayPeriod":"월12,화12", "professor":"이상원", "isRetake":false } ], "weekly":[ ] } }` |

> "수강신청관리"(신청/변경/취소 자체)는 외부 `course.wku.ac.kr` 클론 대상이라 제외.

### 5.4 수업평가 대상 목록
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/courses/evaluation?year=&semester=` | - | 과목별 `submitted` 여부 포함. **문항 자체는 프론트 고정 텍스트**이며 API로 내려주지 않음 (모든 과목이 동일 문항이라 서버 관리 불필요로 확정) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"EVALUATION_LIST_SUCCESS", "message":null, "data":[ { "courseCode":"374124", "courseName":"빅데이터", "section":"01", "credits":3.0, "professor":"이상원", "isRetake":false, "remark":null, "submitted":false } ] }` |

### 5.5 수업평가 제출
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/courses/evaluation/:courseId` | `answers: Array` | 제출 시 `submitted:true`로 전환 → 프론트는 "제출" 버튼을 "제출완료" 비활성 버튼으로 전환 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"EVALUATION_SUBMIT_SUCCESS", "message":null, "data":{ "courseCode":"374124", "submitted":true, "submittedAt":"2026-07-29" } }` |
| 409 | `{ "status":409, "code":"ALREADY_SUBMITTED", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_EVALUATION_PERIOD", "message":null, "data":null }` |

---

## 6. 정보서비스 › 전자출결관리

### 6.1 출결 대상 과목 목록
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/attendance?year=&semester=` | - | 수강 과목별 출결 진입 목록 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ATTENDANCE_COURSE_LIST_SUCCESS", "message":null, "data":[ { "courseCode":"374025", "courseName":"컴퓨터그래픽스", "category":"선전", "section":"03", "credits":3.0, "dayPeriod":"화78목5", "professor":"정성태", "room":"[프라임관]302종강실" } ] }` |

### 6.2 출결 상세
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/attendance/:courseId?year=&semester=` | - | 과목별 출결 요약 + 확인 필요 목록 (mock 시드) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ATTENDANCE_DETAIL_SUCCESS", "message":null, "data":{ "courseName":"컴퓨터그래픽스", "summary":{ "present":42, "late":1, "officialAbsence":2, "absence":3 }, "needsCheck":[ { "week":5, "date":"2026-04-02", "period":5, "status":"LATE" }, { "week":9, "date":"2026-04-30", "period":7, "status":"OFFICIAL_ABSENCE", "category":"예비군" }, { "week":12, "date":"2026-05-19", "period":5, "status":"ABSENCE" } ] } }` |
| 404 | `{ "status":404, "code":"COURSE_NOT_FOUND", "message":null, "data":null }` |

### 6.3 공결 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/attendance/official-leave?year=&semester=` | - | 공결 신청 내역 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"OFFICIAL_LEAVE_LIST_SUCCESS", "message":null, "data":[ { "requestId":3, "appliedDate":"2026-04-28", "absenceDate":"2026-04-30", "approvalStatus":"PENDING", "reason":"예비군훈련", "courseCode":"374025", "courseName":"컴퓨터그래픽스", "section":"03", "period":7 } ] }` |

> `approvalStatus`는 화면 표시용 필드로만 존재하며, 승인 주체가 없어 API로 값을 바꾸는 기능은 만들지 않습니다.

### 6.4 공결 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/attendance/official-leave` | `courseId: String, absenceDate: Date, period: Number, reason: String` | 신청 기간 내에만 가능 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"OFFICIAL_LEAVE_REQUEST_SUCCESS", "message":null, "data":{ "requestId":9, "approvalStatus":"PENDING" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_REASON", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_OFFICIAL_LEAVE_PERIOD", "message":null, "data":null }` |

### 6.5 공결 신청 취소
| Request method | url | body | 설명 |
|---|---|---|---|
| DELETE | `/api/attendance/official-leave/:requestId` | - | 신청 취소 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"OFFICIAL_LEAVE_CANCEL_SUCCESS", "message":null, "data":null }` |

---

## 7. 정보서비스 › 성적관리

### 7.1 성적 단표 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/grades/semester?year=&semester=` | - | 학기별 성적 상세표 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"SEMESTER_GRADE_SUCCESS", "message":null, "data":{ "basicInfo":{ "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "studentId":"20232338", "name":"홍길동", "year":2026, "semester":2 }, "records":[ { "category":"기전", "courseCode":"374006", "courseName":"이산수학", "credits":3.0, "midterm":30.0, "final":35.0, "attendance":20.0, "assignment":10.0, "etc":5.0, "gpa":4.0, "letterGrade":"A0", "correctionRequestable":false } ] } }` |

### 7.2 성적 정정 요청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/grades/semester/:recordId/correction-request` | `reason: String` | 신청만 하고 결과 처리는 범위 밖. 과목당 1회 제한 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"CORRECTION_REQUEST_SUCCESS", "message":null, "data":{ "recordId":123, "requestedAt":"2026-07-29" } }` |
| 409 | `{ "status":409, "code":"ALREADY_REQUESTED", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_CORRECTION_PERIOD", "message":null, "data":null }` |

### 7.3 이수과목 확인 리스트
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/grades/completed-courses` | - | 전 항목 mock으로 미리 계산되어 저장된 값을 그대로 조회 (서버 계산 로직 없음) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"COMPLETED_COURSES_SUCCESS", "message":null, "data":{ "studentInfo":{ "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "major":null, "admissionType":"일반 신입학", "grade":3, "completedSemesters":5, "studentId":"20238215", "name":"홍길동", "transferType":null, "transferYear":null, "previousDepartment":null }, "summary":{ "liberal":{ "교필":5.0, "교선":26.0, "교기":3.0, "계열":0.0, "계기":0.0, "학필":0.0, "subtotal":34.0 }, "major":{ "전기":0.0, "전필":0.0, "전선":0.0, "기전":39.0, "선전":21.0, "융전":0.0, "subtotal":60.0 }, "etc":{ "학석":0.0, "융전":0.0, "복수전공":0.0, "부전공":0.0, "교직":0.0, "일선":0.0, "편입":0.0, "subtotal":0.0 }, "total":94.0 }, "categories":{ "liberal":[ { "type":"교필", "courseName":"건학이념과공동체정신", "yearSemester":"2024/1", "credits":3.0, "area":"소양_건학이념", "note":null } ], "liberalSubtotal":34.0, "major":[ { "type":"기전", "courseName":"컴퓨터공학입문", "yearSemester":"2024/2", "credits":3.0, "department":"컴퓨터·소프트웨어공학과", "note":null } ], "majorSubtotal":60.0, "counselingUncategorized":[ { "courseName":"자기계발심층상담", "yearSemester":"2024/2", "credits":0.0, "department":null, "note":null } ], "counselingSubtotal":0.0 }, "notices":[ "본 자료는 참고용이며 자세한 내용은 지도교수나 학과(부)장과 상담하시기 바랍니다.", "학점란에 *표시가 있는 과목은 F과목입니다.", "졸업인증제는 2013학번부터 적용되며 이수내용은 학과(부)에 문의하시기 바랍니다." ] } }` |

### 7.4 전체 성적 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/grades/overall` | - | 전 학기 누적 성적 요약 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"OVERALL_GRADE_SUCCESS", "message":null, "data":{ "basicInfo":{ "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "studentId":"20232338", "name":"홍길동" }, "bySemester":[ { "year":2023, "grade":1, "semester":1, "appliedCredits":17.0, "earnedCredits":17.0, "totalScore":65.0, "gpa":3.60 } ], "summary":{ "appliedCredits":76.0, "earnedCredits":76.0, "gpa":3.90 } } }` |

---

## 8. 정보서비스 › 등록관리

### 8.1 등록고지서 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/tuition/invoice?year=&semester=` | - | 납부일정 안내와 고지서는 **서로 독립된 두 개의 빈 상태**를 가질 수 있어 별도 코드 없이 `schedule`/`invoice`를 각각 빈 값으로 내려주고 프론트가 판단합니다. **출력은 브라우저 인쇄만 사용, PDF 생성 API 없음** |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"INVOICE_SUCCESS", "message":null, "data":{ "schedule":[ ], "invoice":null } }` |
| 200 | `{ "status":200, "code":"INVOICE_SUCCESS", "message":null, "data":{ "schedule":[ { "targetGroup":"...", "period":"...", "printPeriod":"...", "availableBanks":"..." } ], "invoice":{ "totalAmount":0, "items":[ ] } } }` |

### 8.2 환불 신청 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/tuition/refund?year=&semester=` | - | 환불 신청 내역 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"REFUND_LIST_SUCCESS", "message":null, "data":[ { "requestId":5, "applyYear":2026, "applySemester":2, "regYear":2026, "regSemester":2, "reason":"자퇴로 인한 환불", "personalInfoConsent":true, "refundAccount":{ "bank":"전북은행", "accountNumber":"110-***-******", "holderName":"홍길동" }, "refundBaseDate":"2026-07-20", "submittedAt":"2026-07-20", "refundedAt":null, "refundAmount":null, "result":"PENDING" } ] }` |

### 8.3 환불 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/tuition/refund` | `reason: String, personalInfoConsent: Boolean, refundAccount: { bank: String, accountNumber: String, holderName: String }` | 환불 대상자가 아니면 신청 자체가 거부됨 (목업의 "환불대상자가 아닙니다" 알럿) |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"REFUND_REQUEST_SUCCESS", "message":null, "data":{ "requestId":5, "result":"PENDING" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PERSONAL_INFO_CONSENT", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_REFUND_TARGET", "message":null, "data":null }` |

---

## 9. AI 챗봇 (`/api/chat`)

기존 `server/services/aiClient.js`의 `getAIChatResponse(userMessage, academicContext)` 스텁을, 위에서 만든 학사정보 API들을 **"함수 호출(function calling)" 도구**로 모델에 연결하는 구조로 확장하는 걸 제안합니다. 홈 화면 상단 검색바("무엇을 찾고 계신가요?")도 별도 검색 API 없이 **이 채팅 API의 입력창**으로 취급합니다 (확정).

### 9.1 동작 흐름 (제안)
1. 사용자가 "이번 학기 내 시간표 알려줘" 입력
2. `POST /api/chat` 호출
3. 서버가 Gemini에 메시지 + "사용 가능한 도구 목록"(아래 표)을 함께 전달
4. 모델이 "시간표 조회가 필요하다"고 판단하면 `tool_call`로 `getMyRegistration` 요청
5. 서버는 실제로 [5.3 수강신청 조회](#53-수강신청-조회) 로직을 호출해 결과를 모델에 다시 전달
6. 모델이 결과를 바탕으로 자연어 답변을 생성 → `reply`로 응답

### 9.2 챗봇에 연결할 도구(tool) 예시
| 도구 이름 | 내부적으로 재사용하는 API |
|---|---|
| `getMyProfile` | `GET /api/me` |
| `getMyRegistration` | `GET /api/courses/registration` |
| `getMySemesterGrades` | `GET /api/grades/semester` |
| `getMyOverallGrades` | `GET /api/grades/overall` |
| `getMyAttendance` | `GET /api/attendance` / `GET /api/attendance/:courseId` |
| `getMyAcademicStatusHistory` | `GET /api/academic-status/leave`, `GET /api/academic-status/withdrawal` |
| `getAcademicCalendar` | `GET /api/common/academic-calendar` |

> **제안**: 1차 스코프에서는 **조회(GET)성 도구만** 연결하고, "휴학 신청해줘" 같은 쓰기 액션은 챗봇이 직접 실행하지 않고 "해당 메뉴로 안내"만 하는 걸 권장합니다 (오작동/오해로 실제 신청이 들어가는 걸 방지). 이 부분 동의하시면 확정하겠습니다.

### 9.3 API
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/chat` | `message: String, conversationId?: String` | 대화 1턴 처리 |
| GET | `/api/chat/history?conversationId=` | - | 이전 대화 조회 |
| DELETE | `/api/chat/:conversationId` | - | 대화 삭제 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"CHAT_REPLY_SUCCESS", "message":null, "data":{ "conversationId":"c_9f21", "reply":"이번 학기 시간표는 월요일 1,2교시 빅데이터...", "usedTools":["getMyRegistration"] } }` |

---

## 10. 범위 제외 (외부 시스템 클론 영역)
- 개인정보관리 › 비밀번호 변경
- 수업관리 › 수강신청관리(신청/변경/취소 자체)
- 증명발급 › 인터넷발급 / 우편발급
- 연결 서비스 › 웹메일 / 웹정보서비스 / LLM 서비스 / 봉황 BBS

---

## 남은 확인 사항
- [ ] **0.7 템플릿 배정 전략 확정** (템플릿 개수, 대상 학과, 데이터 복사 vs 공유 참조)
- [ ] 회원가입 시 `studentId` 자동발급 방식 (입학년도+순번 등 포맷)
- [ ] `professors` 최종 인원 규모 (템플릿 대상 학과 확정되면 같이 결정)
- [ ] 휴복학/자퇴/공결 등 유형별 신청 취소 가능 기간의 구체적인 날짜/기간 정책
- [ ] 9번 AI 챗봇: 쓰기 액션(신청류)을 챗봇이 직접 트리거할지 여부
- [ ] 추가로 전달 예정인 화면 목업 반영
