# API 설계 (초안 v2)

> [Home](Home)의 기능 리스트 + 화면 목업(휴복학신청, 자퇴신청, 출결조회, 공결조회, 등록고지서, 환불신청, 수업평가, 성적조회, 이수과목확인리스트, 시간표조회 등)을 근거로 작성했습니다.
> 이 프로젝트는 **mock 데이터 기반의 예시 시스템**입니다. "신청" 버튼을 누르면 실제 인트라넷에 신청되는 게 아니라, 이 시스템 DB 안에서 마치 신청이 접수된 것처럼 상태만 바뀝니다. **승인자가 존재하지 않으므로 승인/반려 액션은 설계에 포함하지 않습니다.**

## 0. 공통 규칙

### 0.1 응답 포맷
모든 API는 아래 포맷을 따릅니다.
```json
{
  "status": 200,
  "code": "STRING_CODE",
  "message": null,
  "data": { }
}
```
- `status` : HTTP 상태 코드와 동일한 값
- `code` : SCREAMING_SNAKE_CASE. 화면/상황별로 고유하게 부여해서 프론트가 이 값만 보고 분기 처리 (예: 같은 "신청 기간이 아닙니다" 안내라도 `NOT_IN_EVALUATION_PERIOD`, `NOT_IN_OFFICIAL_LEAVE_PERIOD`처럼 페이지별로 구분)
- `message` : 사람이 읽는 문구. 프론트가 `code → 안내 문구` 매핑을 갖고 있는 경우 `null`로 내려도 됨
- `data` : 성공 시 payload, 실패 시 보통 `null`

> "환불대상자가 아닙니다", "수업 평가 기간이 아닙니다" 같은 안내는 **사용자 잘못이 아닌 상태 안내**이므로 에러(4xx)가 아니라 `status:200` + 상황별 `code`로 표현합니다. (data는 보통 `null` 또는 빈 배열)

### 0.2 공통 에러 코드
아래는 모든 API에 공통 적용되며, 이후 각 엔드포인트 표에서는 생략합니다.
| status | code | 설명 |
|---|---|---|
| 401 | UNAUTHORIZED | 로그인 필요 |
| 500 | INTERNAL_SERVER_ERROR | 서버 오류 |

### 0.3 인증
세션 기반 (`req.session.userId`), `requireAuth` 미들웨어 적용. 로그인/로그아웃/비밀번호변경은 외부 클론 영역이라 이 문서 범위에서 제외.

### 0.4 첨부파일
**이번 스코프에서 제외 (후순위 기능).** 휴복학/자퇴/공결/환불 신청 모두 첨부파일 없이 텍스트 사유만 받습니다.

### 0.5 "신청" 계열 공통 규칙
- 승인자가 없는 mock 환경이므로, 신청 API는 상태를 `PENDING`(신청유형별 초기상태)으로 바꾸는 것까지만 처리합니다. `APPROVED`로 바뀌는 승인 액션 자체는 만들지 않습니다.
- 취소(신청철회)는 **정해진 신청기간 내 + PENDING 상태**일 때만 가능하며, 신청 유형별로 취소 가능 기간이 다를 수 있습니다 (`(확인 필요)` 표시된 부분은 유형별 기간 정책 확정 필요).
- 이미 진행 중(PENDING)인 신청이 있으면 동일 유형 재신청은 `409 ALREADY_PENDING_REQUEST`.

### 0.6 새로 필요한 데이터 모델
현재 `db/schema.sql`은 `students / notices / courses / student_courses / grades`뿐입니다. 아래가 추가로 필요합니다.
- `professors` : 실제 교수 마스터 데이터 (ERD 기준으로 시드), `students.advisor_professor_id`, `courses.professor_id`에서 참조
- `courses` 확장 : 요일/교시/강의실/이수구분(교필·전선 등) 컬럼 추가 → 시간표는 별도 테이블 없이 `courses`에서 바로 리스트업
- `academic_status_requests` (휴복학/자퇴 신청, 승인단계 없이 단일 status)
- `attendance_records` (mock 시드로 직접 생성, 출석/지각/공결/결석)
- `official_leave_requests` (공결신청, `approvalStatus` 필드는 존재하되 API로 갱신되지 않는 표시용 값)
- `course_evaluations` (과목별 `submitted` boolean)
- `syllabus` (읽기 전용 시드)
- `grade_correction_requests` (성적정정요청, 신청만)
- `completed_course_summary` / `completed_course_items` (이수과목확인리스트, 전부 mock으로 미리 계산된 값을 저장 — 서버가 실시간으로 이수요건을 계산하지 않음)
- `tuition_invoices`, `refund_requests`

---

## 1. MyPage

### 1.1 프로필 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/mypage/profile` | - | 로그인한 학생의 기본 프로필 (지도교수 포함) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"PROFILE_SUCCESS", "message":null, "data":{ "studentId":"20232338", "name":"홍길동", "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "grade":2, "advisorProfessor":{ "professorId":"P1023", "name":"이상원" } } }` |

---

## 2. 정보서비스 › 학적관리

### 2.1 휴·복학 신청 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/academic-status/leave` | - | 학적 변동(휴학/복학) 내역 목록 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"LEAVE_LIST_SUCCESS", "message":null, "data":[ { "requestId":1, "requestYear":2026, "requestSemester":2, "submittedAt":"2026-07-18", "changeType":"GENERAL_LEAVE", "reason":"가사휴학", "returnYear":2027, "returnSemester":2, "status":"PENDING" } ] }` |

### 2.2 휴·복학 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/academic-status/leave` | `changeType: String, reason: String, returnYear: Number, returnSemester: Number` | 필수: changeType(GENERAL_LEAVE\|MILITARY_LEAVE\|STARTUP_LEAVE\|PARENTAL_LEAVE\|RETURN), reason |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"LEAVE_REQUEST_SUCCESS", "message":null, "data":{ "requestId":12, "status":"PENDING", "changeType":"GENERAL_LEAVE", "submittedAt":"2026-07-29" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_CHANGE_TYPE", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_REASON", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"ALREADY_PENDING_REQUEST", "message":null, "data":null }` |

### 2.3 휴·복학 신청 취소
| Request method | url | body | 설명 |
|---|---|---|---|
| DELETE | `/api/academic-status/leave/:requestId` | - | 신청 취소 (`(확인 필요)`: 유형별 취소 가능 기간) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"LEAVE_CANCEL_SUCCESS", "message":null, "data":null }` |
| 404 | `{ "status":404, "code":"REQUEST_NOT_FOUND", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"NOT_CANCELABLE_STATUS", "message":null, "data":null }` |

### 2.4 자퇴 신청 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/academic-status/withdrawal` | - | 자퇴 신청 내역 목록 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"WITHDRAWAL_LIST_SUCCESS", "message":null, "data":[ ] }` |

### 2.5 자퇴 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/academic-status/withdrawal` | `reason: String` | 승인단계 없이 신청 시 즉시 PENDING 상태로 저장 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"WITHDRAWAL_REQUEST_SUCCESS", "message":null, "data":{ "requestId":7, "status":"PENDING", "submittedAt":"2026-07-29" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_REASON", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"ALREADY_PENDING_REQUEST", "message":null, "data":null }` |

### 2.6 자퇴 신청 취소
| Request method | url | body | 설명 |
|---|---|---|---|
| DELETE | `/api/academic-status/withdrawal/:requestId` | - | 신청 취소 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"WITHDRAWAL_CANCEL_SUCCESS", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"NOT_CANCELABLE_STATUS", "message":null, "data":null }` |

> 자퇴 확정 후 노출되는 "환불신청" 버튼은 [7.3 환불 신청](#73-환불-신청)으로 연결됩니다.

---

## 3. 정보서비스 › 시간표관리

### 3.1 학과별(영역별) 시간표 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/timetable/department?year=&semester=&college=&department=` | - | `courses` 테이블에 저장된 개설과목 정보를 그대로 리스트업 (별도 계산 없음) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"DEPARTMENT_TIMETABLE_SUCCESS", "message":null, "data":[ { "grade":1, "category":"기전", "courseCode":"101288", "courseName":"정전개론(정전1)", "section":"01", "credits":2.0, "dayPeriod":"화34", "professor":"허석", "room":"[교학관]301강의실" } ] }` |

전공시간표가 없는 학과는 `data:[]`로 응답하고, "조회되지 않으며 학사지원과 문의" 안내 문구는 프론트 고정 텍스트로 처리합니다.

### 3.2 교수 시간표 검색
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/timetable/professor/search?year=&semester=&name=` | - | 교수명 검색 (동명이인 대비 목록 반환) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"PROFESSOR_SEARCH_SUCCESS", "message":null, "data":[ { "professorId":"P0512", "college":"공과대학", "department":"공학3계열 컴퓨터·소프트웨어공학전공", "professorName":"박혁규" }, { "professorId":"P0777", "college":"한의과대학", "department":"한의학과", "professorName":"박혁규" } ] }` |

### 3.3 교수 시간표 상세
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/timetable/professor/:professorId?year=&semester=` | - | 특정 교수의 주간 시간표 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"PROFESSOR_TIMETABLE_SUCCESS", "message":null, "data":{ "department":"공학3계열 컴퓨터·소프트웨어공학전공", "professorName":"이상원", "weekly":[ { "day":"월", "period":1, "courseName":"빅데이터", "courseCode":"374124", "section":"01", "room":"[프라임관]컴퓨터소프트웨어공학 전산실2" } ] } }` |
| 404 | `{ "status":404, "code":"PROFESSOR_NOT_FOUND", "message":null, "data":null }` |

---

## 4. 정보서비스 › 수업관리

### 4.1 강의계획서 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/courses/:courseId/syllabus?year=&semester=&section=` | - | 읽기 전용 시드 데이터 조회 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"SYLLABUS_SUCCESS", "message":null, "data":{ "courseName":"...", "courseCode":"...", "professor":"...", "credits":3.0, "objective":"...", "weeklyPlan":[ { "week":1, "content":"..." } ], "evaluationMethod":"...", "textbook":"..." } }` |
| 404 | `{ "status":404, "code":"SYLLABUS_NOT_FOUND", "message":null, "data":null }` |

### 4.2 수강신청 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/courses/registration?year=&semester=` | - | 이 시스템 DB에 저장된 **확정된** 수강신청 결과 조회 (외부 프록시 아님) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"REGISTRATION_SUCCESS", "message":null, "data":{ "studentId":"20232338", "name":"홍길동", "year":2026, "semester":2, "totalCredits":21.0, "courses":[ { "courseCode":"374124", "courseName":"빅데이터", "section":"01", "credits":3.0, "dayPeriod":"월12,화12", "professor":"이상원", "isRetake":false } ], "weekly":[ ] } }` |

> "수강신청관리"(신청/변경/취소 자체)는 외부 `course.wku.ac.kr` 클론 대상이라 이 문서 범위에서 제외합니다.

### 4.3 수업평가 대상 목록
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/courses/evaluation?year=&semester=` | - | 과목별 제출 여부(`submitted`) 포함 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"EVALUATION_LIST_SUCCESS", "message":null, "data":[ { "courseCode":"374124", "courseName":"빅데이터", "section":"01", "credits":3.0, "professor":"이상원", "isRetake":false, "remark":null, "submitted":false } ] }` |
| 200 | `{ "status":200, "code":"NOT_IN_EVALUATION_PERIOD", "message":null, "data":[ ] }` |

### 4.4 수업평가 제출
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/courses/evaluation/:courseId` | `answers: Array` | 제출 시 `submitted:true`로 전환, 프론트는 이 값 기준으로 "제출" 버튼 → "제출완료" 비활성 버튼으로 전환 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"EVALUATION_SUBMIT_SUCCESS", "message":null, "data":{ "courseCode":"374124", "submitted":true, "submittedAt":"2026-07-29" } }` |
| 409 | `{ "status":409, "code":"ALREADY_SUBMITTED", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_EVALUATION_PERIOD", "message":null, "data":null }` |

---

## 5. 정보서비스 › 전자출결관리

### 5.1 출결 대상 과목 목록
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/attendance?year=&semester=` | - | 수강 과목별 출결 진입 목록 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ATTENDANCE_COURSE_LIST_SUCCESS", "message":null, "data":[ { "courseCode":"374025", "courseName":"컴퓨터그래픽스", "category":"선전", "section":"03", "credits":3.0, "dayPeriod":"화78목5", "professor":"정성태", "room":"[프라임관]302종강실" } ] }` |

### 5.2 출결 상세
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/attendance/:courseId?year=&semester=` | - | 과목별 출결 요약 + 확인 필요 목록 (mock 시드 데이터) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"ATTENDANCE_DETAIL_SUCCESS", "message":null, "data":{ "courseName":"컴퓨터그래픽스", "summary":{ "present":42, "late":1, "officialAbsence":2, "absence":3 }, "needsCheck":[ { "week":5, "date":"2026-04-02", "period":5, "status":"LATE" }, { "week":9, "date":"2026-04-30", "period":7, "status":"OFFICIAL_ABSENCE", "category":"예비군" } ] } }` |
| 404 | `{ "status":404, "code":"COURSE_NOT_FOUND", "message":null, "data":null }` |

### 5.3 공결 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/attendance/official-leave?year=&semester=` | - | 공결 신청 내역 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"OFFICIAL_LEAVE_LIST_SUCCESS", "message":null, "data":[ { "requestId":3, "appliedDate":"2026-04-28", "absenceDate":"2026-04-30", "approvalStatus":"PENDING", "reason":"예비군훈련", "courseCode":"374025", "courseName":"컴퓨터그래픽스", "section":"03", "period":7 } ] }` |

> `approvalStatus`는 화면 표시용 필드로만 존재하며, 승인 주체가 없어 이 API로 값을 바꾸는 기능은 만들지 않습니다 (기본값 `PENDING` 유지).

### 5.4 공결 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/attendance/official-leave` | `courseId: String, absenceDate: Date, period: Number, reason: String` | 신청 기간 내에만 가능 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"OFFICIAL_LEAVE_REQUEST_SUCCESS", "message":null, "data":{ "requestId":9, "approvalStatus":"PENDING" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_REASON", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_OFFICIAL_LEAVE_PERIOD", "message":null, "data":null }` |

### 5.5 공결 신청 취소
| Request method | url | body | 설명 |
|---|---|---|---|
| DELETE | `/api/attendance/official-leave/:requestId` | - | 신청 취소 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"OFFICIAL_LEAVE_CANCEL_SUCCESS", "message":null, "data":null }` |

---

## 6. 정보서비스 › 성적관리

### 6.1 성적 단표 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/grades/semester?year=&semester=` | - | 학기별 성적 상세표 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"SEMESTER_GRADE_SUCCESS", "message":null, "data":{ "basicInfo":{ "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "studentId":"20232338", "name":"홍길동", "year":2026, "semester":2 }, "records":[ { "category":"기전", "courseCode":"374006", "courseName":"이산수학", "credits":3.0, "midterm":30.0, "final":35.0, "attendance":20.0, "assignment":10.0, "etc":5.0, "gpa":4.0, "letterGrade":"A0", "correctionRequestable":false } ] } }` |

### 6.2 성적 정정 요청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/grades/semester/:recordId/correction-request` | `reason: String` | 신청만 하고 결과 처리는 범위 밖. 과목당 1회 제한 |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"CORRECTION_REQUEST_SUCCESS", "message":null, "data":{ "recordId":123, "requestedAt":"2026-07-29" } }` |
| 409 | `{ "status":409, "code":"ALREADY_REQUESTED", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_IN_CORRECTION_PERIOD", "message":null, "data":null }` |

### 6.3 이수과목 확인 리스트
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/grades/completed-courses` | - | 전 항목 mock으로 미리 계산되어 저장된 값을 그대로 조회 (서버 계산 로직 없음) |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"COMPLETED_COURSES_SUCCESS", "message":null, "data":{ "studentInfo":{ "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "major":null, "admissionType":"일반 신입학", "grade":3, "completedSemesters":5, "studentId":"20238215", "name":"홍길동", "transferType":null, "transferYear":null, "previousDepartment":null }, "summary":{ "liberal":{ "교필":5.0, "교선":26.0, "교기":3.0, "계열":0.0, "계기":0.0, "학필":0.0, "subtotal":34.0 }, "major":{ "전기":0.0, "전필":0.0, "전선":0.0, "기전":39.0, "선전":21.0, "융전":0.0, "subtotal":60.0 }, "etc":{ "학석":0.0, "융전":0.0, "복수전공":0.0, "부전공":0.0, "교직":0.0, "일선":0.0, "편입":0.0, "subtotal":0.0 }, "total":94.0 }, "categories":{ "liberal":[ { "type":"교필", "courseName":"건학이념과공동체정신", "yearSemester":"2024/1", "credits":3.0, "area":"소양_건학이념", "note":null } ], "liberalSubtotal":34.0, "major":[ { "type":"기전", "courseName":"컴퓨터공학입문", "yearSemester":"2024/2", "credits":3.0, "department":"컴퓨터·소프트웨어공학과", "note":null } ], "majorSubtotal":60.0, "counselingUncategorized":[ { "courseName":"자기계발심층상담", "yearSemester":"2024/2", "credits":0.0, "department":null, "note":null } ], "counselingSubtotal":0.0 }, "notices":[ "본 자료는 참고용이며 자세한 내용은 지도교수나 학과(부)장과 상담하시기 바랍니다.", "학점란에 *표시가 있는 과목은 F과목입니다.", "졸업인증제는 2013학번부터 적용되며 이수내용은 학과(부)에 문의하시기 바랍니다." ] } }` |

### 6.4 전체 성적 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/grades/overall` | - | 전 학기 누적 성적 요약 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"OVERALL_GRADE_SUCCESS", "message":null, "data":{ "basicInfo":{ "college":"창의공과대학", "department":"컴퓨터·소프트웨어공학과", "studentId":"20232338", "name":"홍길동" }, "bySemester":[ { "year":2023, "grade":1, "semester":1, "appliedCredits":17.0, "earnedCredits":17.0, "totalScore":65.0, "gpa":3.60 } ], "summary":{ "appliedCredits":76.0, "earnedCredits":76.0, "gpa":3.90 } } }` |

---

## 7. 정보서비스 › 등록관리

### 7.1 등록고지서 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/tuition/invoice?year=&semester=` | - | 등록금 납부 일정 + 고지서. **출력은 브라우저 인쇄(window.print)만 사용, 별도 PDF 생성 API 없음** |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"INVOICE_SUCCESS", "message":null, "data":{ "schedule":[ { "targetGroup":"...", "period":"...", "printPeriod":"...", "availableBanks":"..." } ], "invoice":{ "totalAmount":0, "items":[ ] } } }` |
| 200 | `{ "status":200, "code":"NOT_IN_INVOICE_PERIOD", "message":null, "data":{ "schedule":[ ], "invoice":null } }` |

### 7.2 환불 신청 내역 조회
| Request method | url | body | 설명 |
|---|---|---|---|
| GET | `/api/tuition/refund?year=&semester=` | - | 환불 신청 내역 |

| Response status | data |
|---|---|
| 200 | `{ "status":200, "code":"REFUND_LIST_SUCCESS", "message":null, "data":[ ] }` |

### 7.3 환불 신청
| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/tuition/refund` | `reason: String, personalInfoConsent: Boolean, refundAccount: { bank: String, accountNumber: String, holderName: String }` | 환불 대상자가 아니면 신청 자체가 거부됨 (목업의 "환불대상자가 아닙니다" 알럿) |

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"REFUND_REQUEST_SUCCESS", "message":null, "data":{ "requestId":5, "result":"PENDING" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_PERSONAL_INFO_CONSENT", "message":null, "data":null }` |
| 200 | `{ "status":200, "code":"NOT_REFUND_TARGET", "message":null, "data":null }` |

---

## 8. 범위 제외 (외부 시스템 클론 영역)
아래는 이 문서(사내 API)가 아니라 **해당 학교 사이트 화면을 별도로 클론**해서 자체 라우팅으로 연결하는 영역입니다.
- 개인정보관리 › 비밀번호 변경
- 수업관리 › 수강신청관리(신청/변경/취소 자체)
- 증명발급 › 인터넷발급 / 우편발급
- 연결 서비스 › 웹메일 / 웹정보서비스 / LLM 서비스 / 봉황 BBS

---

## 남은 확인 사항
- [ ] 휴복학/자퇴/공결 등 유형별 **신청 취소 가능 기간** 정책 (7번 답변: "특정 기간이 존재" — 유형별 기간표 필요)
- [ ] 추가로 전달 예정인 화면 목업 반영 (강의계획서, 등록고지서 상세, 기타 미확인 화면)
