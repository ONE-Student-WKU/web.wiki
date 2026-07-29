# API 설계 (초안)

> 이 문서는 [Home](Home)에 정리된 기능 리스트와 제공된 화면 목업(휴복학신청, 자퇴신청, 출결조회, 등록고지서, 환불신청, 수업평가, 성적조회, 시간표조회 등)을 근거로 작성한 **초안**입니다.
> `(확인 필요)` 표시가 있는 항목은 화면 목업이 없어 합리적으로 추정한 부분이므로, 실제 정책/필드와 다를 경우 코멘트로 알려주세요.

## 0. 공통 규칙

### 0.1 인증
- 세션 기반 인증 사용 (`req.session.userId`, `server/middleware/auth.js`의 `requireAuth`).
- 아래 명시된 엔드포인트는 모두 로그인 필요(`requireAuth` 적용) 전제.
- 로그인/로그아웃/비밀번호변경은 **외부 시스템 UI를 클론**해서 붙이는 영역이라 이 문서(사내 API 설계) 범위에서는 제외. (`POST /api/auth/login`, `/logout`만 기존 스텁 유지)

### 0.2 공통 응답 포맷
```json
// 성공
{ "success": true, "data": { } }

// 실패
{ "success": false, "error": { "code": "STRING_CODE", "message": "사용자에게 보여줄 메시지" } }
```
- 목업의 "환불대상자가 아닙니다", "수업 평가 기간이 아닙니다", "조회된 데이터가 없습니다" 같은 안내는 `success:false` 에러가 아니라 **정상 응답 + 빈 배열/알림 코드**로 처리 (사용자 잘못이 아닌 상태 안내이므로). 예: `data.notice = "NOT_REFUND_TARGET"`.

### 0.3 공통 쿼리 파라미터
- 학기 단위 조회 API는 대부분 `year`(예: 2026), `semester`(1|2) 쿼리 파라미터를 공통으로 받음.
- 목록 조회는 우선 페이지네이션 없이 전체 반환(데이터량이 학기 단위라 적음). 필요 시 이후 `page`/`size` 추가.

### 0.4 파일 첨부 공통 API
휴복학/자퇴/공결신청/환불신청에서 공통으로 증빙 파일 첨부가 필요합니다.
| Method | Path | 설명|
|---|---|---|
| POST | `/api/files` | multipart 파일 업로드, `{ fileId, fileName, url }` 반환 |
| GET | `/api/files/:fileId` | 첨부파일 다운로드 |
| DELETE | `/api/files/:fileId` | 첨부파일 삭제 (제출 전 취소 시) |

### 0.5 이 초안에서 추가로 필요한 데이터 모델
현재 `db/schema.sql`에는 `students / notices / courses / student_courses / grades`만 존재합니다. 아래 기능을 구현하려면 테이블 추가가 필요해 보입니다 (ERD 설계 문서와 함께 확정 예정):
- `professors` (지도교수 표시, 교수시간표조회용)
- `academic_status_requests` (휴복학/자퇴 신청 내역)
- `attendance_records` (출결 내역), `absence_requests` (공결신청)
- `course_evaluations` (수업평가)
- `syllabus` (강의계획서)
- `timetables` (요일/교시 배정)
- `tuition_invoices`, `refund_requests` (등록/환불)
- `files` (공통 첨부파일)

---

## 1. MyPage

### 1.1 프로필 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/mypage/profile` | 로그인한 학생의 기본 프로필 |

**Response**
```json
{
  "success": true,
  "data": {
    "studentId": "20232338",
    "name": "홍길동",
    "college": "창의공과대학",
    "department": "컴퓨터·소프트웨어공학과",
    "grade": 2,
    "advisorProfessor": { "professorId": "P1023", "name": "이상원" }
  }
}
```
- 비밀번호 변경은 외부(클론) 페이지이므로 API 범위 제외.

---

## 2. 정보서비스 › 학적관리

### 2.1 휴·복학 신청
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/academic-status/leave` | 학적 변동(휴학/복학) 내역 목록 |
| POST | `/api/academic-status/leave` | 휴학 또는 복학 신청 |
| DELETE | `/api/academic-status/leave/:requestId` | 신청 취소 (심사 중 상태만 가능, 목업의 "삭제" 열) |

**GET 응답 필드** (화면 표 컬럼 기준): `requestYear, requestSemester, submittedAt, changeType(입학/전과/일반휴학/입대휴학/창업휴학/임신출산휴학/복학 등), reason, returnYear, returnSemester, status(심사중/확정/반려), attachmentFileId`

**POST 요청 예시**
```json
{
  "changeType": "GENERAL_LEAVE", // GENERAL_LEAVE | MILITARY_LEAVE | STARTUP_LEAVE | PARENTAL_LEAVE | RETURN
  "returnYear": 2027,
  "returnSemester": 2,
  "reason": "가사휴학",
  "attachmentFileId": "f_123" // 군복학/공결 등 증빙 필요한 유형만
}
```
- 유형별 최대 신청 학기수(가사휴학 12/8학기, 입대휴학 6학기 등)와 지도교수 상담 선행 조건은 서버 검증 로직으로 처리 `(확인 필요: 지도교수 상담 완료 여부를 별도 API/플래그로 관리할지, 신청 시 단순 체크박스 동의로 대체할지)`.

### 2.2 자퇴 신청
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/academic-status/withdrawal` | 자퇴 신청 내역 목록 |
| POST | `/api/academic-status/withdrawal` | 자퇴 신청 |
| DELETE | `/api/academic-status/withdrawal/:requestId` | 신청 취소 |

**GET 응답 필드**: `requestYear, requestSemester, submittedAt, changeType, reason, status(지도교수 상담대기/보호자 상담대기/교학과 승인대기/학사지원과 승인대기/확정), attachmentFileId, refundRequestId(있으면 3번 환불신청과 연결)`
- 승인 절차가 "지도교수 → 지도교수(보호자) → 교학과 → 학사지원과" 4단계이므로 `status`를 다단계 enum으로 관리.
- 목업 표의 "환불신청" 열은 자퇴 확정 후 노출되는 액션 버튼으로, 클릭 시 `4.2 환불 신청` API로 연결.

---

## 3. 정보서비스 › 시간표관리

### 3.1 학과별(영역별) 시간표 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/timetable/department?year=&semester=&college=&department=` | 단과대/학과 선택 후 시간표 조회 |

**Response**: `[{ grade, category(교필/기전/선전 등), courseCode, courseName, section, credits, dayPeriod, professor, room }]`
- `※ 전공시간표가 없는 학과는 조회되지 않으며...` 안내 문구는 프론트 고정 텍스트로 처리, API는 빈 배열만 반환.

### 3.2 교수 시간표 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/timetable/professor/search?year=&semester=&name=` | 교수명 검색 (동명이인 대비 목록 반환) |
| GET | `/api/timetable/professor/:professorId?year=&semester=` | 특정 교수의 주간 시간표 |

**search 응답**: `[{ professorId, college, department, professorName }]`
**상세 응답**: `{ department, professorName, weekly: [{ day, period, courseName, courseCode, section, room }] }`

---

## 4. 정보서비스 › 수업관리

### 4.1 강의계획서 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/courses/:courseId/syllabus?year=&semester=&section=` | 강의계획서 상세 |

**Response** `(확인 필요: 학교 표준 강의계획서 항목에 맞춰 필드 조정 필요)`: `{ courseName, courseCode, professor, credits, objective, weeklyPlan: [{ week, content }], evaluationMethod, textbook }`

### 4.2 수강신청 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/courses/registration?year=&semester=` | 확정된 수강신청 내역 + 주간 시간표 |

**Response**: `{ studentId, name, year, semester, totalCredits, courses: [{ courseCode, courseName, section, credits, dayPeriod, professor, capacity, isRetake, examMethod, classMethod, room }], weekly: [...] }`
- "수강신청관리(링크)"는 외부 `course.wku.ac.kr`로 이동하는 바로가기이므로 API 설계 범위 제외 (클론 대상이면 별도 문서 필요).

### 4.3 수업평가 실시
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/courses/evaluation?year=&semester=` | 평가 대상 과목 목록 (평가 완료 과목은 `completed:true`) |
| GET | `/api/courses/evaluation/:courseId/questions?year=&semester=` | 학습성과(PO)/교과진단 문항 조회 |
| POST | `/api/courses/evaluation/:courseId` | 평가 제출 (익명 처리, 과목당 1회) |

- 성적 입력이 "완료"된 과목은 수정 불가 → `completed:true`면 POST 거부(`ALREADY_LOCKED`).
- 평가 기간이 아니면 목록이 빈 배열 + 안내 코드 `NOT_IN_PERIOD` 반환 (목업의 "수업 평가 기간이 아닙니다").
- 익명성 보장을 위해 응답 저장 시 `student_id`와 `answer`를 분리 저장하는 방식 검토 `(확인 필요: 완전 익명 vs 중복제출 방지를 위한 최소 식별)`.

---

## 5. 정보서비스 › 전자출결관리

### 5.1 출결 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/attendance?year=&semester=` | 수강 과목별 출결 요약 진입 목록 (교과목명/학수번호/구분/분반/학점/요일교시/담당교수/강의실) |
| GET | `/api/attendance/:courseId?year=&semester=` | 특정 과목 출결 상세 (사이드패널) |

**상세 응답**: `{ courseName, summary: { present, late, officialAbsence, absence }, needsCheck: [{ week, date, period, status(late/officialAbsence/absence), category(예비군 등) }] }`

### 5.2 공결 신청 / 공결 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/attendance/official-leave?year=&semester=` | 공결 신청 내역 조회 |
| POST | `/api/attendance/official-leave` | 공결 신청 |
| DELETE | `/api/attendance/official-leave/:requestId` | 신청 취소 (승인 전만) |

**POST 요청** `(확인 필요: 실제 화면이 없어 5.1 출결조회의 "결석" 항목을 기준으로 추정 설계)`:
```json
{
  "courseId": "374025",
  "targetDates": [{ "date": "2026-05-19", "period": 5 }],
  "reason": "예비군훈련",
  "category": "MILITARY_TRAINING", // MILITARY_TRAINING | SICKNESS | FAMILY_EVENT | OFFICIAL_DUTY 등
  "attachmentFileId": "f_456"
}
```
- 승인되면 `attendance_records`의 해당 회차 상태가 `absence` → `officialAbsence`로 갱신.

---

## 6. 정보서비스 › 성적관리

### 6.1 성적 단표 내역 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/grades/semester?year=&semester=` | 학기별 성적 상세표 |
| POST | `/api/grades/semester/:recordId/correction-request` | 성적 정정요청 (신청기간에만 가능) |

**GET 응답**: `{ basicInfo: {...}, records: [{ category, courseCode, courseName, section, credits, midterm, final, attendance, assignment, etc, gpa, letterGrade, correctionRequestable }] }`
- 과목당 정정요청은 1회만 가능 → 서버에서 기존 요청 존재 시 `409 ALREADY_REQUESTED`.
- 점수 0.0 + 담당교수 미입력/조회불가 과목, 점수표기 없는(수업평가 미실시) 과목은 프론트에서 문구 안내하되 데이터 자체는 그대로 내려줌.

### 6.2 이수과목 확인 리스트
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/grades/completed-courses` | 이수구분별(교양필수/전공필수/전공선택 등) 이수/필요 학점 및 과목 리스트 |

**Response** `(확인 필요: 화면 목업 없어 일반적인 이수현황 조회 포맷으로 추정)`: `{ categories: [{ category, requiredCredits, completedCredits, courses: [{ courseCode, courseName, credits, semester, letterGrade }] }] }`

### 6.3 전체 성적 조회
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/grades/overall` | 전 학기 누적 성적 요약 |

**Response**: `{ basicInfo: {...}, bySemester: [{ year, grade, semester, appliedCredits, earnedCredits, totalScore, gpa }], summary: { appliedCredits, earnedCredits, gpa } }`

---

## 7. 정보서비스 › 등록관리

### 7.1 등록고지서
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/tuition/invoice?year=&semester=` | 등록금 납부 일정 + 고지서 |
| GET | `/api/tuition/invoice/:invoiceId/print` | 고지서 출력용 데이터/PDF |

**Response**: `{ schedule: [{ targetGroup, period, printPeriod, availableBanks }], invoice: null | { totalAmount, items: [...] }, notice: "NO_INVOICE" | null }`
- 안내 기간이 아니거나 등록대상 정보가 없을 때는 `schedule: []`, `invoice: null`, `notice` 코드로 프론트가 안내 문구 표시.

### 7.2 환불 신청 및 내역
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/tuition/refund?year=&semester=` | 환불 신청 내역 목록 |
| POST | `/api/tuition/refund` | 환불 신청 |

**GET 응답 필드**: `applyYear, applySemester, regYear, regSemester, reason, personalInfoConsent, refundAccount, refundBaseDate, submittedAt, refundedAt, refundAmount, result`

**POST 요청**
```json
{
  "reason": "자퇴로 인한 환불",
  "personalInfoConsent": true,
  "refundAccount": { "bank": "전북은행", "accountNumber": "...", "holderName": "홍길동" },
  "attachmentFileId": "f_789"
}
```
- 환불 대상이 아닌 경우 목업처럼 `success:false` 얼럿이 아니라, **신청 전 자격 확인 API**로 먼저 안내하는 걸 권장:
  - `GET /api/tuition/refund/eligibility?year=&semester=` → `{ eligible: false, reason: "NOT_REFUND_TARGET" }`
  - 프론트는 이 결과로 "환불대상자가 아닙니다" 모달을 띄우고, `eligible:true`일 때만 신청 폼/버튼 노출.

---

## 8. 범위 제외 (외부 시스템 클론 영역)
아래 항목은 이 저장소의 API가 아니라 **해당 서비스 화면을 클론하여 자체 라우팅으로 연결**하는 영역이라, 별도 문서(또는 각 클론 페이지 설계)에서 다룹니다.
- 개인정보관리 › 비밀번호 변경
- 수업관리 › 수강신청관리
- 증명발급 › 인터넷발급 / 우편발급
- 연결 서비스 › 웹메일 / 웹정보서비스 / LLM 서비스 / 봉황 BBS

---

## 다음 논의 필요 사항
- [ ] 공결신청 화면 목업/필드 확정
- [ ] 강의계획서 표준 항목 확정
- [ ] 이수과목확인리스트 화면 목업 확인
- [ ] 지도교수 배정 방식 (학과 단위 고정 vs 학생별 개별 배정) → `professors` 테이블/관계 설계에 영향
- [ ] 수업평가 익명성 보장 방식 (완전 익명 vs 최소 식별자)
- [ ] 등록/환불 대상자 판정 로직을 어느 시스템(원무팀 연동 mock)에서 내려줄지
