# API 설계

> 마지막 갱신 2026-10-17. 코드 기준(`server/app.js`, `server/routes/*.js`, `server/middleware/*.js`)으로 다시 쓴 문서다.
> 이전 v4.0 문서(이메일+비밀번호 로그인, 화면 4개 기준)를 대체한다. 경로·필드·코드는 모두 코드에 있는 것만 적었다.
> 코드와 이 문서가 다르면 코드가 맞다. 라우트를 바꾸면 이 문서도 같이 고친다.

## 0. 공통 규칙

### 0.1 응답 형식
대부분의 API는 아래 형식으로 응답한다.
```json
{ "status": 200, "code": "STRING_CODE", "message": null, "data": {} }
```
- `status`: HTTP 상태 코드와 같다.
- `code`: SCREAMING_SNAKE_CASE. 화면은 이 값으로 안내 문구를 고른다(서버는 `message`를 쓰지 않고 항상 `null`이다).
- `data`: 성공 시 결과, 실패 시 대부분 `null`. 일부 오류는 `data`에 부가 정보를 싣는다(예: `RESEND_COOLDOWN`의 `retryAt`, `SANCTIONED`의 제재 정보).

예외
- `GET /api/version`은 봉투 없이 `{ commit, branch }`만 준다.
- `GET /`는 텍스트를 준다.
- Google OAuth 경로(`/api/auth/google*`)는 JSON이 아니라 302 리다이렉트로 응답한다(오류는 `?authError=CODE` 쿼리).

### 0.2 인증·세션
- 세션 기반이다(`express-session` + `express-mysql-session`, 저장소는 MySQL `sessions` 테이블. 테이블은 라이브러리가 만들지 않고 `db/schema.sql`로 관리).
- 로그인 수단은 **Google OAuth**와 **이메일 인증코드(OTP)** 두 가지다. 비밀번호 로그인은 없다.
- 쿠키: `maxAge` 30일, `sameSite: 'lax'`, 운영(`NODE_ENV=production`)에서만 `secure`. 로그인 시 "로그인 상태 유지"를 끄면(`remember=0`/`false`) 브라우저 세션 쿠키(브라우저를 닫으면 로그아웃)로 내린다.
- 로그인 성공 시 세션 ID를 재발급한다(세션 고정 방지).
- `requireAuth`: `req.session.userId`가 없으면 `401 UNAUTHORIZED`.
- `requireAdmin`(requireAuth 뒤): 계정 `role`이 `admin`이 아니면 `403 FORBIDDEN`. 매 요청 DB에서 확인한다.
- 로그인한 요청마다 마지막 활동 시각을 `student_activity`에 기록한다(1분에 한 번, 관리자 "현재 접속자" 집계용).
- 클라이언트는 Vercel이 `/api/*`를 Railway 서버로 프록시하므로 항상 같은 오리진으로 호출한다.

### 0.3 약관·개인정보 동의
- 현재 동의 버전은 `server/services/consent.js`의 `CURRENT_CONSENT_VERSION`(현재 `'2026-10-17'`)이다. 클라이언트 `client/src/utils/consent.js`의 `CONSENT_VERSION`과 같아야 한다.
- 로그인 시작(`GET /api/auth/google?consent=`)과 이메일 로그인(`POST /api/auth/email/request`·`/verify`의 `consent`)은 현재 버전이 아니면 거절한다.
- 이미 가입한 계정은 `GET /api/me`의 `consentRequired`가 `true`면 화면이 동의 화면을 보이고 `POST /api/me/consent`로 기록한다.

### 0.4 공통 오류 코드
| status | code | 언제 |
|---|---|---|
| 400 | `INVALID_QUERY` | 쿼리스트링 값이 문자열 하나가 아닐 때(`?a=1&a=2` 배열, `?a[x]=1` 객체). 모든 경로에 적용 |
| 401 | `UNAUTHORIZED` | 로그인 필요(`requireAuth`), 또는 세션의 계정이 DB에 없음 |
| 403 | `FORBIDDEN` | 관리자 전용 경로에 일반 계정, 또는 남의 자원 |
| 403 | `SANCTIONED` | 커뮤니티 제재 중. `data: { scope, reason, endsAt }` |
| 429 | `TOO_MANY_REQUESTS` | 횟수 제한(express-rate-limit) 초과 |
| 429 | `REQUEST_IN_PROGRESS` | AI를 부르는 요청을 같은 사용자가 동시에 두 번 보냄(`oneRequestPerUser`) |
| 500 | `INTERNAL_SERVER_ERROR` | 처리하지 못한 오류 |

- 전역 오류 처리기는 원인과 관계없이 `500 INTERNAL_SERVER_ERROR`를 준다. 그래서 JSON 형식이 깨진 본문, 본문 크기 초과(`express.json` 기본 100KB), PDF 업로드 10MB 초과(multer)도 현재는 400/413이 아니라 500으로 나간다.

### 0.5 화면 언어(language)
- 챗봇(`POST /api/chat/messages`)과 진로 탐색의 AI 호출 요청은 본문에 `language`를 받는다. `'en'`이면 영어로 답하고, 그 밖의 값이나 생략은 모두 `'ko'`로 본다(`services/language.js`의 `parseLanguage`). 검색·판정은 언어와 무관하게 한국어 원문 기준이다.
- 계정에 저장하는 언어는 `PATCH /api/me`의 `language`(`ko` | `en`, `studentService.VALID_LANGUAGES`)다.
- 서버와 주고받는 값(이수구분 `전공필수`, 요일 `월` 등)과 서버가 만든 문장은 한국어 그대로다.

### 0.6 횟수 제한 정리
| 대상 | 제한 | 기준 키 | 초과 시 |
|---|---|---|---|
| `POST /api/auth/email/request`, `/email/delete-reauth/request` | 10분 5회 | 대상 이메일(없으면 로그인 계정, 그다음 IP) | 429 `TOO_MANY_REQUESTS` |
| 위 두 경로(안전장치) | 10분 100회 | IP | 429 `TOO_MANY_REQUESTS` |
| 인증코드 발송(이메일별) | 발송 후 5분 쿨다운, 24시간 안에 쓰지 않은 코드 8개까지 | 이메일+용도 | 429 `RESEND_COOLDOWN`, `data.retryAt`(ISO) |
| `POST /api/auth/email/verify` | 15분 20회 | 대상 이메일(없으면 IP) | 429 `TOO_MANY_REQUESTS` |
| 인증코드 1개 | 확인 5회까지, 유효 15분 | 코드 | 401 `TOO_MANY_ATTEMPTS` |
| `POST /api/my-courses/import/pdf`, `/import/text` | 10분 10회 | 로그인 계정 | 429 `TOO_MANY_REQUESTS` |
| 가져오기 AI 파싱 | 학기당 5회(3~8월=1학기, 9~2월=2학기 근사). AI를 실제로 써서 성공한 시도만 센다 | 로그인 계정 | 429 `PDF_IMPORT_LIMIT_EXCEEDED`, `data.limit` |
| `POST /api/chat/messages` | 하루 20개(서버 시각 자정 리셋), 동시 1건 | 로그인 계정 | 429 `CHAT_DAILY_LIMIT_EXCEEDED`(`data.limit`) / `REQUEST_IN_PROGRESS` |
| 진로 탐색 | 하루 새 상담 3개, 상담당 자유 대화 15턴, 추천받기 3회, 상담을 바꾸는 요청은 동시 1건 | 로그인 계정 | 경로별 코드(7장) |
| 커뮤니티 GET 외 모든 요청 | 10분 40회 | 로그인 계정 | 429 `TOO_MANY_REQUESTS` |
| `POST /api/inquiries` | 1시간 20회 | 로그인 계정 | 429 `TOO_MANY_REQUESTS` |

### 0.7 그 밖의 공통 동작
- 응답 헤더: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, 가장 좁은 CSP, `/api/*`는 `Cache-Control: no-store`, 운영에서만 HSTS.
- 닉네임이 없는 계정은 응답에서 `user{id}`로 보인다(저장값은 `NULL`).
- 학기 코드: 개설 과목(`course_offerings`)과 내 과목(`student_courses`)의 `semester`는 `1`=1학기, `2`=여름, `3`=2학기, `4`=겨울이다.

---

## 1. 인증 (`/api/auth`)

### GET /api/auth/google
Google 로그인 시작. fetch가 아니라 브라우저 이동(`window.location.href`)으로 호출한다.
- 인증: 없음
- 쿼리: `consent`(필수, 현재 동의 버전), `remember`(선택, `'0'`이면 로그인 유지 안 함. 기본 유지)
- 응답: Google 동의 화면으로 302. state는 `login:{1|0}:{난수}` 형태로 세션에 저장(CSRF 방지). `prompt=select_account`.
- 오류: 동의 버전이 다르면 `{CALLBACK_BASE_URL}/?authError=CONSENT_REQUIRED`로 302.

### GET /api/auth/google/reauth
계정 삭제 전 Google 재인증(step-up). `prompt=consent`로 동의 화면을 매번 다시 띄운다.
- 인증: `requireAuth`
- 응답: Google로 302(state `reauth:1:{난수}`). 콜백은 로그인과 같은 `/api/auth/google/callback`을 쓴다.

### GET /api/auth/google/callback
로그인·재인증 공통 콜백. 성공·실패 모두 SPA 루트(`OAUTH_CALLBACK_BASE_URL/`)로 302 한다.
- 쿼리(Google이 붙임): `code`, `state`
- 로그인 성공: Google `sub`로 계정을 찾고, 없으면 같은 이메일 계정에 연결, 그것도 없으면 새 계정을 만든다(닉네임 미설정). 현재 버전 동의를 기록하고 세션을 재발급한 뒤 `/`로 302.
- 재인증 성공: 세션에 `deleteReauthAt`(현재 시각)을 남기고 `/?reauth=1`로 302.
- 오류(`?authError=`): `STATE_MISMATCH`(state 불일치·없음), `OAUTH_FAILED`(code 없음), `EMAIL_NOT_VERIFIED`(Google 이메일 미검증), `UNAUTHORIZED`(재인증 콜백 시 세션 만료), `REAUTH_MISMATCH`(로그인한 계정과 다른 Google 계정), `INVALID_CREDENTIALS`(같은 이메일 계정에 다른 Google ID가 이미 연결됨). 토큰 교환 실패 등 예외는 500.

### POST /api/auth/email/request
이메일 로그인 인증코드(6자리) 발송. 이메일 도메인 제한은 없다.
- 인증: 없음. 횟수 제한 0.6 참고.
- 본문: `email`(string, 254자 이하, 메일 헤더로 해석될 수 있는 문자 불가), `consent`(현재 동의 버전)
- 성공: 200 `EMAIL_CODE_SENT`, `data: null`
- 오류: 400 `INVALID_EMAIL`, 400 `CONSENT_REQUIRED`, 429 `RESEND_COOLDOWN`(`data.retryAt`), 429 `TOO_MANY_REQUESTS`

### POST /api/auth/email/verify
인증코드 확인 → 로그인(계정이 없으면 생성). 이미 Google로 가입한 이메일이면 그 계정으로 로그인된다.
- 인증: 없음. 15분 20회(이메일 기준).
- 본문: `email`, `code`(string, 앞뒤 공백 제거), `consent`(현재 동의 버전), `remember`(선택, `false`면 로그인 유지 안 함)
- 성공: 200 `EMAIL_LOGIN_SUCCESS`, `data: null`(세션 쿠키 발급)
- 오류: 400 `INVALID_REQUEST`(이메일 형식·코드 없음), 400 `CONSENT_REQUIRED`(코드 확인 전에 검사), 401 `NOT_FOUND`(유효한 코드 없음·만료·이미 사용), 401 `TOO_MANY_ATTEMPTS`(코드당 5회 초과), 401 `INVALID_CODE`, 429 `TOO_MANY_REQUESTS`

### POST /api/auth/email/delete-reauth/request
이메일 전용 계정(Google 미연결)의 계정 삭제 재인증 코드 발송. 대상 주소는 항상 세션 계정의 이메일이다(본문으로 받지 않음).
- 인증: `requireAuth`. 횟수 제한은 `/email/request`와 같음(키는 로그인 계정).
- 본문: 없음
- 성공: 200 `EMAIL_CODE_SENT`
- 오류: 401 `UNAUTHORIZED`, 400 `NOT_EMAIL_ACCOUNT`(Google 연결 계정 — `GET /google/reauth`를 써야 함), 429 `RESEND_COOLDOWN`, 429 `TOO_MANY_REQUESTS`

### POST /api/auth/email/delete-reauth/verify
재인증 코드 확인 → 세션에 `deleteReauthAt` 기록.
- 인증: `requireAuth`
- 본문: `code`
- 성공: 200 `REAUTH_SUCCESS`
- 오류: 400 `INVALID_REQUEST`, 401 `UNAUTHORIZED`, 400 `NOT_EMAIL_ACCOUNT`, 401 `NOT_FOUND` / `TOO_MANY_ATTEMPTS` / `INVALID_CODE`

### POST /api/auth/logout
세션 파기.
- 인증: 없음(세션이 없어도 성공)
- 성공: 200 `LOGOUT_SUCCESS`

---

## 2. 내 정보·온보딩

### 2.0 학생 객체(`serializeStudent`)
`GET /api/me`, `PATCH /api/me`, `POST /api/me/consent`, `PUT /api/me/leave-periods`가 공통으로 `data`에 싣는 값이다.

| 필드 | 설명 |
|---|---|
| `id`, `name` | 닉네임이 없으면 `user{id}` |
| `role` | `student` / `admin`. 화면 노출용일 뿐 권한 검사는 서버가 다시 한다 |
| `hasGoogleAccount` | Google 연결 여부(계정 삭제 재인증 수단 분기) |
| `department`, `departmentId`, `track`, `trackId` | 학과·세부전공 |
| `onboardingCompleted` | 온보딩 완료 여부 |
| `admissionYear`, `enrollmentType` | 학번, `GENERAL` / `TRANSFER_ADMISSION` / `MAJOR_CHANGE` |
| `majorChangeGrade`, `majorChangeYear`, `majorChangeSemester`, `majorChangeRecognition` | 전과생만. 인정 신청은 `true`/`false`/`null` |
| `transferGrade`, `transferRecognizedCredits` | 편입생만(편입 학년 2~4, 인정학점) |
| `teachingCourse` | 교직과정 이수 `true`/`false`/`null` |
| `majorTrackType` | 광역 계열전공 이수유형 `DOUBLE_MAJOR`/`INTENSIVE`/`CONVERGENCE`/`UNDECIDED`/`null` |
| `secondDepartment`, `secondDepartmentId`, `secondMajorType` | 다전공(`DOUBLE` 복수전공 / `MINOR` 부전공) |
| `careerCounselingCount` | 자기계발심층상담 횟수 |
| `leaveSemesters`, `leavePeriods` | 휴학 학기 수, 휴학 기간 목록(`null`=답하지 않음, `[]`=휴학 없음) |
| `academicStanding` | 지금 학년·학기 `{ grade, gradeSemester, extended, extraTerms, onLeave, year, semester, enrolledTermNumber, source }` 또는 `null` |
| `leaveAnswerRequired`, `trackTypeAnswerRequired` | 온보딩 후 추가 질문 화면을 띄워야 하는지 |
| `homeLayout` | 홈 화면 편집 설정 또는 `null`(기본 배치) |
| `language` | `ko`/`en`/`null`(계정에 저장한 적 없음) |
| `consentRequired` | 현재 버전 동의가 없으면 `true` |

### GET /api/me
- 인증: `requireAuth`
- 성공: 200 `ME_SUCCESS`, `data`: 학생 객체
- 오류: 401 `UNAUTHORIZED`

### POST /api/me/consent
로그인 직후 동의 화면에서 현재 버전 동의를 기록한다.
- 인증: `requireAuth`
- 본문: `version`(현재 동의 버전)
- 성공: 200 `CONSENT_RECORDED`, `data`: 학생 객체
- 오류: 400 `INVALID_CONSENT_VERSION`

### PATCH /api/me
프로필 일부 수정. 보낸 필드만 바꾼다.
- 인증: `requireAuth`
- 본문(모두 선택)

| 필드 | 규칙 |
|---|---|
| `name` | 문자열, 50자 이하, 보이지 않는 문자·운영자 사칭 이름(`admin`, `관리자` 등) 불가, `user숫자` 형식 불가, 다른 계정과 중복 불가 |
| `departmentId` | 존재하는 학과 |
| `admissionYear` | 정수 1990 ~ 내년 |
| `enrollmentType` | `GENERAL` / `TRANSFER_ADMISSION` / `MAJOR_CHANGE` |
| `trackId` | 확정되는 학과 소속 세부전공, `null` 가능 |
| `majorChangeGrade`(1~4), `majorChangeYear`, `majorChangeSemester`(1~2) | 전과생만. 전과생인데 값이 비어 있으면 함께 보내야 함 |
| `majorChangeRecognition` | boolean, 전과생만 |
| `transferGrade` | 2~4, 편입생만. 유형을 편입생으로 바꿀 때 필수 |
| `transferRecognizedCredits` | 0~160 정수, 편입생만 |
| `teachingCourse` | boolean. 편입생·3학년 이상 전과생은 불가 |
| `majorTrackType` | 광역 계열전공 학생만 |
| `secondDepartmentId`, `secondMajorType` | 주전공과 달라야 함. 구분 없이 학과만 보내면 `DOUBLE` |
| `careerCounselingCount` | 정수 0~1000 |
| `leaveSemesters` | 정수 0~30. 휴학 기간을 입력한 계정은 불가 |
| `language` | `ko` / `en` |
| `homeLayout` | `{ tabs: [4칸, 각 'home'·'courses'·'graduation'·'career'·'community'·'inquiry' 또는 null, 중복 불가], showTabBar: boolean, menu?: [중복 없는 'courses'…'inquiry' 0~5개] }` 또는 `null`(기본 배치) |

- 부수 효과: 학과가 바뀌거나 교직을 이수할 수 없는 유형이 되면 보내지 않은 `teachingCourse`를 지운다. 계열 학생이 아니게 되면 `majorTrackType`을 지운다. 유형을 바꾸면 해당 없는 전과·편입 값을 지운다. 학번·유형·편입 학년이 바뀌면 휴학 기간을 다시 검증한다.
- 성공: 200 `ME_UPDATE_SUCCESS`, `data`: 학생 객체
- 오류(400): `REQUIRED_NAME`, `NAME_TOO_LONG`, `INVALID_NAME`, `RESERVED_NAME`, `INVALID_ADMISSION_YEAR`, `INVALID_CAREER_COUNSELING_COUNT`, `INVALID_ENROLLMENT_TYPE`, `INVALID_LANGUAGE`, `INVALID_LEAVE_SEMESTERS`, `INVALID_HOME_LAYOUT`, `USE_LEAVE_PERIODS`, `INVALID_MAJOR_CHANGE_GRADE`, `REQUIRED_MAJOR_CHANGE_GRADE`, `INVALID_MAJOR_CHANGE_YEAR`, `REQUIRED_MAJOR_CHANGE_YEAR`, `INVALID_MAJOR_CHANGE_SEMESTER`, `REQUIRED_MAJOR_CHANGE_SEMESTER`, `INVALID_MAJOR_CHANGE_RECOGNITION`, `INVALID_TRANSFER_GRADE`, `REQUIRED_TRANSFER_GRADE`, `INVALID_TEACHING_COURSE`, `TEACHING_COURSE_NOT_ALLOWED`, `INVALID_TRANSFER_RECOGNIZED_CREDITS`, `INVALID_DEPARTMENT_ID`, `MAJOR_CHANGE_CLOSED_DEPARTMENT`(의·치·한의예·약학으로 전과), `INVALID_MAJOR_TRACK_TYPE`, `MAJOR_TRACK_TYPE_NOT_ALLOWED`, `INVALID_SECOND_DEPARTMENT_ID`, `INVALID_SECOND_MAJOR_TYPE`, `REQUIRED_SECOND_DEPARTMENT`, `SECOND_DEPARTMENT_SAME_AS_PRIMARY`, `INVALID_TRACK_ID`
- 오류(그 밖): 401 `UNAUTHORIZED`, 409 `DUPLICATE_NAME`

### PUT /api/me/leave-periods
휴학 기간 저장. `{ periods: [] }`는 "휴학한 적 없음"이다. 저장하면 휴학 학기 수는 기간의 합계가 된다.
- 인증: `requireAuth`
- 본문: `periods`: `[{ startYear, startSemester(1|2), semesters(1~12) }]`, 최대 8개
- 성공: 200 `LEAVE_PERIODS_SAVED`, `data`: 학생 객체
- 오류(400): `INVALID_LEAVE_PERIODS`, `ONBOARDING_REQUIRED`(학번 없음), `LEAVE_BEFORE_ADMISSION`, `LEAVE_IN_FUTURE`(다음 학기보다 뒤), `LEAVE_PERIODS_OVERLAP`. 401 `UNAUTHORIZED`

### DELETE /api/me
계정 완전 삭제(수강·대화 기록 등은 FK `ON DELETE CASCADE`로 함께 삭제), 세션 파기.
- 인증: `requireAuth` + 5분 이내 재인증(`GET /api/auth/google/reauth` 왕복 또는 `POST /api/auth/email/delete-reauth/verify`)
- 성공: 200 `ACCOUNT_DELETE_SUCCESS`
- 오류: 401 `REAUTH_REQUIRED`, 401 `UNAUTHORIZED`

### GET /api/onboarding/departments
학과 목록(온보딩·프로필의 학과 선택용).
- 인증: 없음
- 성공: 200 `DEPARTMENTS_SUCCESS`, `data`: `[{ id, name, minAdmissionYear, maxAdmissionYear, coreMinAdmissionYear, coreMaxAdmissionYear, successors: [{ name, effectiveYear, confirmed }], tracks: [{ id, name }], teachingCourseYears: { min, max } | null, teacherCollege, college, former, collegeOrder }]`
  - `successors`: 개편으로 이어진 학과. `confirmed=false`면 이름 비슷함으로 이은 추정
  - `college`·`former`·`collegeOrder`: 학칙 [별표 1] 기준 소속 대학(자료를 못 읽으면 `college=null`)

### GET /api/onboarding/tracks
학과의 세부전공 목록(광역 계열 학과만 결과가 있고 그 밖은 빈 배열).
- 인증: 없음
- 쿼리: `departmentId`(필수)
- 성공: 200 `TRACKS_SUCCESS`, `data`: `[{ id, name }]`
- 오류: 400 `REQUIRED_DEPARTMENT_ID`

### POST /api/onboarding
최초 학사 정보 입력(한 번만).
- 인증: `requireAuth`
- 본문

| 필드 | 규칙 |
|---|---|
| `departmentId` | 필수, 존재하는 학과 |
| `admissionYear` | 필수, 1990 ~ 내년. 편입생은 "편입 연도 − 편입 학년 + 1" |
| `enrollmentType` | 필수, `GENERAL` / `TRANSFER_ADMISSION` / `MAJOR_CHANGE` |
| `majorChangeGrade`(1~4), `majorChangeYear`, `majorChangeSemester`(1~2) | 전과생 필수, 그 밖 유형은 보내면 오류 |
| `majorChangeRecognition` | 선택 boolean, 전과생만 |
| `transferGrade` | 편입생 필수(2~4), 그 밖 유형은 보내면 오류 |
| `transferRecognizedCredits` | 선택, 편입생만, 0~160 |
| `teachingCourse` | 선택 boolean |
| `majorTrackType` | 선택, 광역 계열 학과의 해당 학번만 |
| `trackId` | 선택, 그 학과 소속 세부전공 |

- 성공: 200 `ONBOARDING_SUCCESS`, `data`: `{ departmentId, admissionYear, enrollmentType, trackId, majorChangeGrade, majorChangeYear, majorChangeSemester, transferGrade, transferRecognizedCredits, teachingCourse, majorTrackType }`(없으면 `null`)
- 오류(400): `REQUIRED_DEPARTMENT_ID`, `REQUIRED_ADMISSION_YEAR`, `REQUIRED_ENROLLMENT_TYPE`, `INVALID_ENROLLMENT_TYPE`, `INVALID_DEPARTMENT_ID`, `INVALID_ADMISSION_YEAR`, `MAJOR_CHANGE_CLOSED_DEPARTMENT`, `REQUIRED_MAJOR_CHANGE_GRADE`, `INVALID_MAJOR_CHANGE_GRADE`, `REQUIRED_MAJOR_CHANGE_YEAR`, `INVALID_MAJOR_CHANGE_YEAR`, `REQUIRED_MAJOR_CHANGE_SEMESTER`, `INVALID_MAJOR_CHANGE_SEMESTER`, `INVALID_MAJOR_CHANGE_RECOGNITION`, `REQUIRED_TRANSFER_GRADE`, `INVALID_TRANSFER_GRADE`, `INVALID_TEACHING_COURSE`, `TEACHING_COURSE_NOT_ALLOWED`, `INVALID_TRANSFER_RECOGNIZED_CREDITS`, `INVALID_MAJOR_TRACK_TYPE`, `MAJOR_TRACK_TYPE_NOT_ALLOWED`, `INVALID_TRACK_ID`
- 오류(그 밖): 409 `ONBOARDING_ALREADY_COMPLETED`
- 메모: 휴학 기간은 이 요청이 아니라 `PUT /api/me/leave-periods`로 따로 저장한다.

---

## 3. 과목 카탈로그 (`/api/courses`)

### GET /api/courses/catalog
학기별 실제 개설 과목(`course_offerings`) 검색. 띄어쓰기 무시, 초성, 약칭, 교수명, 가벼운 오타를 허용한다. 같은 일치 정도 안에서는 내 세부전공 → 내 학과(통폐합 전후 포함) → 제2전공 → 나머지 순서다.
- 인증: `requireAuth`
- 쿼리: `year`(필수), `semester`(필수, 학기 코드 1~4 — 0.7), `keyword`(선택. 없으면 그 학기 전체)
- 성공: 200 `CATALOG_SEARCH_SUCCESS`, `data`: `[{ courseId, name, section, professor, credits, category, schedule: [{ day, period }] }]`
  - 검색어가 있으면 최대 200건. 0학점 과목은 `professor`가 `null`
- 오류: 400 `REQUIRED_YEAR`, 400 `REQUIRED_SEMESTER`

---

## 4. 내 과목 (`/api/my-courses`)
모든 경로 `requireAuth`.

### GET /api/my-courses/semesters
수강 기록이 있는 학기 전체(성적 입력 여부 무관, 학기 탭용).
- 성공: 200 `SEMESTERS_SUCCESS`, `data`: `[{ year, semester, courseCount }]`

### GET /api/my-courses/timetable
학기 시간표. 카탈로그 분반 시간과 직접 입력한 시간을 합친다.
- 쿼리: `year`, `semester`(둘 다 필수)
- 성공: 200 `TIMETABLE_SUCCESS`, `data`: `[{ day, period, courseId, name }]`
- 오류: 400 `REQUIRED_YEAR`, 400 `REQUIRED_SEMESTER`

### GET /api/my-courses/summary
학기별·전체 이수학점과 평점. 재수강으로 대체된 이전 기록은 빼고, F/NP는 이수학점에서 뺀다. P/NP는 평점에 넣지 않는다.
- 성공: 200 `GRADE_SUMMARY_SUCCESS`, `data`: `{ bySemester: [{ year, semester, earnedCredits, gpa }], total: { earnedCredits, gpa } }`(`gpa`는 평점 있는 과목이 없으면 `null`)

### GET /api/my-courses/retake-eligible
재수강 대상 안내(가장 최근 성적이 C+ 이하. F가 아니면서 이미 같은 이름으로 2번 이상 등록됐으면 제외).
- 성공: 200 `RETAKE_ELIGIBLE_SUCCESS`, `data`: `[{ id, name, credits, category, year, semester, letterGrade }]`(최신 학기 순)

### GET /api/my-courses
내 과목 목록.
- 쿼리: `year`, `semester`(선택, 거르기)
- 성공: 200 `MY_COURSES_SUCCESS`, `data`: `[{ id, courseId, name, professor, credits, category, year, semester, midterm, final, attendanceScore, assignment, etc, letterGrade, supersededByRetake, countedMajor?, countedMajorAuto? }]`
  - `countedMajor`(`PRIMARY` / `SECOND` / `GENERAL`)와 `countedMajorAuto`는 전과생·다전공 학생일 때만 붙는다.

### POST /api/my-courses
과목 한 개 추가. 카탈로그에서 고르거나 직접 입력한다.
- 본문
  - 공통: `year`(1990~2100), `semester`(1~4), `schedule`(선택, `[{ day: '월'~'금', period: 1 이상 정수 }]`, 같은 칸 중복 불가)
  - 카탈로그: `courseId`. 그 과목에 공식 시간표가 있으면 `schedule`은 무시한다.
  - 직접 입력: `name`(100자 이하), `credits`(0~9.5, 0.5 단위. 0 허용), `category`(`전공필수`·`전공선택`·`교양필수`·`교양선택`·`일반선택`)
- 성공: 201 `MY_COURSE_ADD_SUCCESS`, `data`: `{ id }`
- 오류: 400 `REQUIRED_YEAR`, `REQUIRED_SEMESTER`, `INVALID_YEAR`, `INVALID_SEMESTER`, `REQUIRED_NAME`, `ROW_NAME_TOO_LONG`(`data.name`), `REQUIRED_CREDITS`, `INVALID_CREDITS`, `REQUIRED_CATEGORY`, `INVALID_CATEGORY`, `INVALID_SCHEDULE`, `DUPLICATE_SCHEDULE_SLOT` / 404 `COURSE_NOT_FOUND` / 409 `COURSE_ALREADY_ADDED`(같은 학기 같은 이름) / 409 `SCHEDULE_CONFLICT`(`data: { day, period, conflictCourseName }`)

### POST /api/my-courses/import/pdf
"이수과목확인리스트" 또는 "전체성적조회" PDF 파싱(미리보기만, 저장 안 함). 문서 제목으로 종류를 판별한다.
- 요청: `multipart/form-data`, 필드 `file`(10MB 이하, mimetype `application/pdf` 또는 확장자 `.pdf`). 파일은 메모리에서만 처리하고 버린다.
- 횟수: 10분 10회 + AI 파싱 학기당 5회(0.6)
- 성공: 200 `PDF_IMPORT_PARSE_SUCCESS`, `data`: `{ docType: 'course_list' | 'full_transcript' | null, rows: [{ rawCategory, category, majorArea, name, year, semester, credits, isFail, letterGrade }], declaredTotalCredits, extractedTotalCredits, warnings: [string] }`
  - 한글이 전혀 없는 PDF는 `docType: null`, 빈 `rows`, 텍스트 붙여넣기 안내 경고를 준다(AI 호출 없음).
  - `category`를 판별하지 못한 행은 `null`(화면에서 사용자가 고름)
- 오류: 400 `REQUIRED_PDF_FILE`(파일 없음·PDF 아님), 422 `PDF_PARSE_FAILED`, 429 `PDF_IMPORT_LIMIT_EXCEEDED`(`data.limit`), 429 `TOO_MANY_REQUESTS`

### POST /api/my-courses/import/text
"전체성적조회" 화면을 복사해 붙여넣은 텍스트 파싱(iOS에서 PDF 한글이 빠지는 경우의 대체 경로). 규칙 기반 파싱이 문서 소계와 맞으면 그대로 쓰고, 아니면 AI로 넘긴다.
- 본문: `text`(필수, 50,000자 이하)
- 성공: 200 `PDF_IMPORT_PARSE_SUCCESS`, `data`: `{ docType: 'full_transcript', rows, declaredTotalCredits: null, extractedTotalCredits, warnings, parseMethod: 'rule' | 'ai' | null }`(`null`=AI 호출 실패)
- 오류: 400 `REQUIRED_TEXT`, 400 `TEXT_TOO_LONG`, 400 `TEXT_NOT_FULL_TRANSCRIPT`, 422 `PDF_PARSE_FAILED`, 429 `PDF_IMPORT_LIMIT_EXCEEDED`, 429 `TOO_MANY_REQUESTS`

### POST /api/my-courses/import/confirm
검토한 행 일괄 등록. 같은 학기·같은 이름이 이미 있으면 새로 넣지 않고, 기존 행에 등급이 없고 이번에 등급이 있으면 등급만 채운다.
- 본문: `rows`: 1~500개, 각 `{ name(string, 100자 이하), credits(0~9.5, 0.5 단위), category, year(1990~2100), semester(1~4), letterGrade?, majorArea? }`
  - `letterGrade`: `A+`·`A0`·`B+`·`B0`·`C+`·`C0`·`D+`·`D0`·`F`·`P`·`NP` 또는 `null`
  - `majorArea`: `기초`·`심화`·`응용` 또는 `null`(전공 과목일 때만 저장)
- 성공: 201 `PDF_IMPORT_CONFIRM_SUCCESS`, `data`: `{ inserted, skipped, gradesFilled }`
- 오류(400): `REQUIRED_ROWS`, `INVALID_ROW`, `INVALID_CATEGORY`, `INVALID_LETTER_GRADE`, `INVALID_MAJOR_AREA`, `ROW_NAME_TOO_LONG`(`data.name`), `INVALID_CREDITS`(`data: { name, credits }`)

### PATCH /api/my-courses/:id
성적·세부 점수·전공 구분 수정. 보낸 필드만 바꾼다.
- 본문(모두 선택): `letterGrade`(위 목록 또는 `null`=미입력으로 되돌림), `midterm`·`final`·`attendanceScore`·`assignment`·`etc`(0~999.99 숫자 또는 `null`), `countedMajor`(`PRIMARY`·`SECOND`·`GENERAL` 또는 `null`=자동)
- 성공: 200 `MY_COURSE_UPDATE_SUCCESS`, `data`: `{ id }`
- 오류: 400 `INVALID_COUNTED_MAJOR`, `INVALID_LETTER_GRADE`, `INVALID_SCORE` / 404 `MY_COURSE_NOT_FOUND`

### DELETE /api/my-courses
내 과목 전체 삭제(되돌릴 수 없음 — 화면에서 확인을 거친 뒤 호출).
- 성공: 200 `MY_COURSES_DELETE_ALL_SUCCESS`

### DELETE /api/my-courses/:id
과목 한 개 삭제.
- 성공: 200 `MY_COURSE_DELETE_SUCCESS`
- 오류: 404 `MY_COURSE_NOT_FOUND`

---

## 5. 졸업요건 진단 (`/api/graduation`)

### GET /api/graduation/status
학생 행(학과·학번·입학유형 등)과 내 과목으로 졸업요건을 계산한다. 기준일은 오늘(KST), 요건은 규정 엔진(`regulationEngine`)이 정한다.
- 인증: `requireAuth`
- 성공: 200 `GRADUATION_STATUS_SUCCESS`, `data` 주요 필드

| 필드 | 내용 |
|---|---|
| `totalRequiredCredits`, `totalEarnedCredits` | 졸업학점, 이수학점(요건 자료가 없는 학과는 들은 학점 합계) |
| `categories` | `[{ category, requiredCredits, earnedCredits, requiredCourses, areas? }]`. 교양필수는 영역 이수 여부(`areas`)가 붙을 수 있다 |
| `certifications` | 졸업논문·졸업인증제 `[{ category, description, requiredCourses, satisfied, optional?, conditionalExemption? }]` |
| `counseling` | 자기계발심층상담 기준(판정하지 않고 안내만) |
| `designatedMajorCourses` | 지정 전공 과목 안내(시행규칙 제9조 제1호 학과만, 그 밖 `null`) |
| `majorAreaCredits` | 광역 계열전공 기초·심화·응용 학점 `{ areas: [{ area, required, earned, satisfied }], unknownCredits, satisfied }` 또는 `null` |
| `liberalElectiveAreas` | 2025학번부터 교양기초 영역별 학점·교양선택 영역 수, 또는 `null` |
| `registrationTerms` | 졸업사정 등록 학기 `{ registered, required, earlyGraduation, estimated }` 또는 `null` |
| `priorMajorCourses` | 전과생의 전과 전 전공 과목 `{ recognitionApplied, demoted, recognized }` 또는 `null` |
| `secondMajor` | 다전공 판정 `{ type, departmentId, department, required, earned, satisfied, basis, thesis, courses }` 또는 `null` |
| `majorTrackType` | 계열전공 이수유형 |
| `regulation` | 근거 신뢰도 `{ confidence, confidenceLabel, flags: [{ code, level, message }], registrationCategory: { adjusted, unresolved }, liberalArtsCap: { applied, engineValue }, totalDefinitive, schedule4, basisBookletYear, adjustments, baseline }` |

  - `confidence`: `CONFIRMED` / `ESTIMATED` / `INSUFFICIENT` / `NO_DATA`. 플래그 `level`: `INFO` / `ESTIMATED` / `INSUFFICIENT` / `NO_DATA`.
  - `basisBookletYear`: 2025학번 이하에 최신 책자(학번별 이수기준표)를 적용했을 때 그 책자 학년도.
- 오류: 400 `ONBOARDING_REQUIRED`(학과 정보 없음)
- 메모: 세부 필드 구조는 `server/services/graduationService.js`의 `getGraduationStatus` 반환값 주석이 기준이다.

---

## 6. 챗봇 (`/api/chat`)
모든 경로 `requireAuth`.

### GET /api/chat/conversations/current
가장 최근 대화(없으면 새로 만듦)와 메시지 이력.
- 성공: 200 `CONVERSATION_SUCCESS`, `data`: `{ conversationId, messages: [{ id, role: 'user'|'assistant', content, citedChunkIds, createdAt }] }`

### POST /api/chat/messages
질문 한 건 → 답변. 질문 정규화·의도 분류 → 연도 해석 → 규정 판단 → 교육과정 구조화 조회 + 규정 문서 임베딩 검색(RAG) → Claude 답변 → 안내문·전화번호 검사 순서로 처리한다. 학생 프로필, 졸업요건 진단 결과, 다음 학기 학년·학기를 함께 참고한다.
- 동시 1건(`REQUEST_IN_PROGRESS`), 하루 20개
- 본문: `conversationId`(필수, 내 대화), `message`(필수, string, 2,000자 이하), `language`(선택, `ko`/`en`)
- 성공: 200 `CHAT_MESSAGE_SUCCESS`, `data`: `{ role: 'assistant', content, citedChunks: [{ chunkId, documentTitle, excerpt }] }`
  - 근거를 하나도 찾지 못하면 AI를 부르지 않고 고정 안내 문구를 `{ role, content }`로 준다(`citedChunks` 없음).
- 오류: 400 `REQUIRED_CONVERSATION_ID`, 400 `REQUIRED_MESSAGE`, 400 `INVALID_MESSAGE`, 404 `CONVERSATION_NOT_FOUND`, 429 `CHAT_DAILY_LIMIT_EXCEEDED`(`data.limit`=20), 429 `REQUEST_IN_PROGRESS`
- 메모: 질문은 하루 한도 검사 뒤 바로 저장되므로, 이후 단계에서 500이 나도 그날 횟수에 들어간다.

---

## 7. 진로 탐색 (`/api/career`)
고정 질문 → 자유 대화 → 진로 후보 → 확정·로드맵 흐름을 상담(세션) 단위로 다룬다. 모든 경로 `requireAuth`. POST·PATCH는 같은 사용자당 동시 1건(`REQUEST_IN_PROGRESS`). AI를 부르는 경로는 학과 정보가 없으면 400 `ONBOARDING_REQUIRED`. 상담 상태는 `IN_PROGRESS` → `CANDIDATES_READY` → `CONFIRMED`.

상담 상세 객체: `{ id, status, confirmedCareer, messages: [{ role, content }], candidates: [{ id, careerName, reasoning }], roadmap: [{ grade, semester, courseName, reason, syllabusUrl }] }`(`candidates`는 `IN_PROGRESS`가 아닐 때, `roadmap`은 `CONFIRMED`일 때만 채워진다)

### GET /api/career/sessions/latest
가장 최근 상담.
- 성공: 200 `CAREER_SESSION_SUCCESS`, `data`: 상담 상세 객체 또는 `null`

### GET /api/career/roadmap/latest
가장 최근에 확정한 진로와 로드맵(새 상담을 시작해도 볼 수 있게).
- 성공: 200 `CAREER_ROADMAP_SUCCESS`, `data`: `{ confirmedCareer, roadmap }` 또는 `null`

### GET /api/career/sessions/:id
- 성공: 200 `CAREER_SESSION_SUCCESS`, `data`: 상담 상세 객체
- 오류: 404 `CAREER_SESSION_NOT_FOUND`

### POST /api/career/sessions
새 상담 시작("다시 진단하기" 포함).
- 성공: 201 `CAREER_SESSION_CREATED`, `data`: `{ id }`
- 오류: 400 `ONBOARDING_REQUIRED`, 429 `CAREER_DAILY_SESSION_LIMIT`(하루 3개)

### POST /api/career/sessions/:id/fixed-answers
고정 질문 답 제출 → AI 첫 응답.
- 본문: `fixedAnswers`: 1~10개 `[{ question(string, 300자 이하), answer?(string 300자 이하 또는 null) }]`, `language`(선택). 질문·답은 화면 언어와 관계없이 한국어 원문으로 보낸다.
- 성공: 200 `CAREER_FIXED_ANSWERS_SUCCESS`, `data`: `{ messages: [{ role, content }] }`(상담 전체 메시지)
- 오류: 400 `REQUIRED_FIXED_ANSWERS`, 400 `ONBOARDING_REQUIRED`, 404 `SESSION_NOT_FOUND`, 409 `FIXED_ANSWERS_ALREADY_SUBMITTED`

### PATCH /api/career/sessions/:id/fixed-answers
대화 시작 후 고정 답 수정. 원래 답은 남기고 바뀐 내용을 기록한 뒤 AI가 한 번 응답한다(바뀐 답이 없으면 AI 호출 없음).
- 본문: `fixedAnswers`(위와 같음), `mode`(`CONTINUE` 기본 | `RESTART`), `language`
- 성공: 200 `CAREER_FIXED_ANSWERS_UPDATED`, `data`: `{ messages }`
- 오류: 400 `REQUIRED_FIXED_ANSWERS`, 400 `INVALID_UPDATE_MODE`, 400 `ONBOARDING_REQUIRED`, 404 `SESSION_NOT_FOUND` / `FIXED_ANSWERS_NOT_FOUND`, 409 `CAREER_TURN_LIMIT`

### POST /api/career/sessions/:id/messages
자유 대화 한 턴.
- 본문: `content`(필수, string, 1,000자 이하), `language`
- 성공: 200 `CAREER_MESSAGE_SUCCESS`, `data`: `{ messages }`
- 오류: 400 `REQUIRED_CONTENT`, 400 `INVALID_CONTENT`, 400 `ONBOARDING_REQUIRED`, 404 `SESSION_NOT_FOUND`, 409 `CAREER_TURN_LIMIT`(고정 질문 5 + 자유 대화 15턴 초과)

### POST /api/career/sessions/:id/candidates
대화를 종합해 진로 후보 생성. 다시 부르면 이전 후보를 지우고 새로 만든다.
- 본문: `language`(선택)
- 성공: 200 `CAREER_CANDIDATES_SUCCESS`, `data`: `{ candidates: [{ id, careerName, reasoning }] }`
- 오류: 400 `ONBOARDING_REQUIRED`, 404 `SESSION_NOT_FOUND`, 409 `CAREER_CRISIS_DETECTED`(최근 대화에 위기 신호 — 후보 대신 도움 안내), 429 `CAREER_CANDIDATE_LIMIT`(상담당 3회), 502 `CAREER_CANDIDATES_EMPTY`(후보를 만들지 못함 — 횟수는 되돌림)

### POST /api/career/sessions/:id/confirm
진로 확정 + 로드맵 생성. 로드맵 과목은 학과·세부전공의 가장 최근 편성 중 아직 듣지 않은 과목에서만 고른다.
- 본문: `careerName`(필수, string, 200자 이하, 후보 중 하나), `language`
- 성공: 200 `CAREER_CONFIRM_SUCCESS`, `data`: `{ roadmap: [{ grade, semester, courseName, reason, syllabusUrl }], confirmedCareer }`
- 오류: 400 `REQUIRED_CAREER_NAME`, 400 `INVALID_CAREER_NAME`, 400 `ONBOARDING_REQUIRED`, 404 `SESSION_NOT_FOUND` / `CAREER_CANDIDATE_NOT_FOUND`, 409 `CAREER_NOT_READY_TO_CONFIRM`(상태가 `CANDIDATES_READY`가 아님)

---

## 8. 커뮤니티 (`/api/community`)
스터디·프로젝트 모집 게시판. 모든 경로 `requireAuth` + 전면 정지(`scope='full'`) 계정 차단(조회 포함, 403 `SANCTIONED`). GET이 아닌 요청은 10분 40회. 글 작성·수정·신청은 경고성 정지(`post_apply`)도 막는다(403 `SANCTIONED`, `data: { scope, reason, endsAt }`).

- 글 상태: `pending`(승인 대기, 비공개) → `approved` / `rejected`. 새 글과 수정한 글은 `pending`이다.
- 모집 상태 `recruitState`: `closed`(글쓴이가 마감) / `ended`(마감일 지남) / `open`.
- 신청 상태: `pending` / `accepted` / `rejected`. 수락된 신청에만 상대 연락용 프록시 이메일(`contactEmail`)을 준다(실제 이메일은 내려주지 않음).
- 작성자·신청자는 닉네임(`author`, `applicant`)으로만 보인다.

### GET /api/community/my-sanction
지금 적용 중인 내 제재(경고성 정지 배너용).
- 성공: 200 `MY_SANCTION`, `data`: `{ scope, reason, endsAt }` 또는 `null`

### GET /api/community
승인된 글 목록(최신순). `q`가 있으면 제목·본문 검색(최대 100건, 검색어는 50자까지만 사용).
- 쿼리: `q`(선택)
- 성공: 200 `COMMUNITY_POSTS_LIST`, `data`: `[{ id, title, body, category, capacity, closedAt, createdAt, author, recruitEndDate, recruitState }]`

### POST /api/community
글 작성(`pending`으로 시작).
- 본문: `title`(1~20자), `body`(1~1,000자), `category`(`study` | `project`), `capacity`(선택, 1~999 정수), `recruitEndDate`(선택, `YYYY-MM-DD`, 오늘(KST)~365일 뒤)
- 성공: 201 `COMMUNITY_POST_CREATED`, `data`: `{ id }`
- 오류: 400 `INVALID_TITLE`, `INVALID_BODY`, `INVALID_CATEGORY`, `INVALID_CAPACITY`, `INVALID_RECRUIT_END` / 403 `SANCTIONED`

### GET /api/community/mine
내가 쓴 글 전부(상태 무관).
- 성공: 200 `COMMUNITY_MY_POSTS`, `data`: `[{ id, title, body, category, capacity, status, closedAt, createdAt, applicationCount, pendingApplicationCount, recruitEndDate, recruitState }]`

### GET /api/community/:id
글 상세. 승인된 글, 내 글, 또는 내가 수락된 신청이 있는 글만 볼 수 있다. 마지막 경우 승인 전 제목·본문은 가린다.
- 성공: 200 `COMMUNITY_POST_DETAIL`, `data`: `{ id, title, body, category, capacity, status, closedAt, createdAt, author, authorId?, recruitEndDate, recruitState, isMine, myApplication: { id, status, rejectReason } | null, rejectReason, contentHidden }`
  - `authorId`는 관리자에게만, `rejectReason`(글 반려 사유)은 글쓴이에게만 준다.
- 오류: 404 `POST_NOT_FOUND`

### PATCH /api/community/:id
글 수정(글쓴이만). 저장하면 `pending`으로 돌아가 재승인 전까지 목록에서 빠진다. 마감 여부·기존 신청은 그대로다.
- 본문: `POST /api/community`와 같음(모든 필드를 다시 보냄)
- 성공: 200 `COMMUNITY_POST_UPDATED`
- 오류: 400(작성과 같음), 403 `SANCTIONED`, 404 `POST_NOT_FOUND`(없거나 내 글 아님)

### DELETE /api/community/:id
글 삭제(글쓴이만, 상태 무관). 딸린 신청도 함께 삭제된다.
- 성공: 200 `COMMUNITY_POST_DELETED`
- 오류: 404 `POST_NOT_FOUND`

### POST /api/community/:id/close
모집 마감(글쓴이만). 승인된 글이고, 아직 마감 전이며, 신청이 1건 이상 있어야 한다. 대기 중이던 신청은 자동 반려된다.
- 성공: 200 `COMMUNITY_POST_CLOSED`
- 오류: 404 `POST_NOT_FOUND`(위 조건을 못 맞춘 경우 포함)

### POST /api/community/:id/report
글 신고. 승인된 남의 글만 대상이다. 접수 시점의 대상자·제목·본문을 신고에 함께 저장한다.
- 본문: `reason`(1~500자)
- 성공: 201 `COMMUNITY_REPORT_CREATED`, `data`: `{ id }`
- 오류: 400 `INVALID_REASON`, 400 `CANNOT_REPORT_OWN`, 404 `INVALID_TARGET`, 409 `DUPLICATE_REPORT`(같은 대상 재신고, 처리 상태 무관)

### POST /api/community/:id/apply
모집 글에 신청.
- 본문: `message`(1~1,000자)
- 성공: 201 `COMMUNITY_APPLICATION_CREATED`, `data`: `{ id }`
- 오류: 400 `INVALID_MESSAGE`, `CANNOT_APPLY_OWN_POST`, `POST_CLOSED`, `RECRUIT_ENDED` / 403 `SANCTIONED` / 404 `POST_NOT_FOUND` / 409 `DUPLICATE_APPLICATION`(대기·수락 중인 신청이 있음), 409 `APPLICATION_LIMIT_REACHED`(한 글에 상태 무관 3회)

### GET /api/community/:id/applications
이 글의 신청자 목록(글쓴이만).
- 성공: 200 `COMMUNITY_APPLICANTS_LIST`, `data`: `[{ id, message, status, createdAt, applicant, hasAppliedBefore, contactEmail, rejectReason }]`
- 오류: 403 `FORBIDDEN`, 404 `POST_NOT_FOUND`

### GET /api/community/applications/mine
내가 낸 신청 전체.
- 성공: 200 `COMMUNITY_MY_APPLICATIONS`, `data`: `[{ id, postId, postTitle, postCategory, postClosedAt, postRecruitState, message, status, createdAt, author, contactEmail }]`

### POST /api/community/applications/:id/accept
신청 수락(글쓴이만, 대기 중인 신청만). 양쪽 프록시 이메일을 만든다.
- 성공: 200 `APPLICATION_ACCEPTED`
- 오류: 404 `APPLICATION_NOT_FOUND`

### POST /api/community/applications/:id/reject
신청 반려(글쓴이만, 대기 중인 신청만).
- 본문: `reason`(선택, 500자 이하. 신청자에게 보임)
- 성공: 200 `APPLICATION_REJECTED`
- 오류: 400 `INVALID_REASON`, 404 `APPLICATION_NOT_FOUND`

### POST /api/community/applications/:id/report
신청 메시지 신고(그 글의 글쓴이만).
- 본문: `reason`(1~500자)
- 성공: 201 `COMMUNITY_REPORT_CREATED`, `data`: `{ id }`
- 오류: 403 `FORBIDDEN`, 400 `INVALID_REASON`, 400 `CANNOT_REPORT_OWN`, 404 `INVALID_TARGET`, 409 `DUPLICATE_REPORT`

### GET /api/community/reports/mine
내 신고 내역(신고 대상자·제재 여부는 주지 않는다).
- 성공: 200 `COMMUNITY_MY_REPORTS`, `data`: `[{ id, targetType: 'post'|'application', targetTitle, reason, status: 'pending'|'resolved', createdAt, resolvedAt, resolutionNote, isUnseen }]`

### GET /api/community/reports/unseen-count
아직 확인하지 않은 신고 처리 결과 수(탭 점 표시).
- 성공: 200 `COMMUNITY_UNSEEN_REPORT_COUNT`, `data`: `{ count }`

### POST /api/community/reports/seen
처리 결과를 확인한 것으로 표시.
- 성공: 200 `COMMUNITY_REPORTS_SEEN`, `data`: `{ updated }`(바뀐 건수)

---

## 9. 문의 (`/api/inquiries`)
버그·문제 제보 채널. 모든 경로 `requireAuth`. 관리자 처리는 10장.

### POST /api/inquiries
- 횟수: 1시간 20회
- 본문: `title`(1~50자), `content`(1~2,000자)
- 성공: 201 `INQUIRY_CREATED`, `data`: `{ id }`
- 오류: 400 `INVALID_TITLE`, 400 `INVALID_CONTENT`, 429 `TOO_MANY_REQUESTS`

### GET /api/inquiries/mine
- 성공: 200 `MY_INQUIRIES_LIST`, `data`: `[{ id, title, content, status: 'open'|'resolved', createdAt, resolvedAt, resolutionNote }]`

---

## 10. 관리자 (`/api/admin`)
모든 경로 `requireAuth` + `requireAdmin`(일반 계정은 403 `FORBIDDEN`).

### GET /api/admin/community/posts
- 쿼리: `status`(기본 `pending`. 값 검사는 없고 일치하는 글이 없으면 빈 배열)
- 성공: 200 `ADMIN_POSTS_LIST`, `data`: `[{ id, title, body, category, capacity, status, createdAt, author, rejectReason }]`(오래된 순)

### POST /api/admin/community/posts/:id/approve
대기 중인 글 승인.
- 성공: 200 `POST_APPROVED`
- 오류: 404 `POST_NOT_FOUND`(없거나 이미 처리됨)

### POST /api/admin/community/posts/:id/reject
대기 중인 글 반려.
- 본문: `reason`(선택, 500자 이하. 글쓴이에게 보임)
- 성공: 200 `POST_REJECTED`
- 오류: 400 `INVALID_REASON`, 404 `POST_NOT_FOUND`

### DELETE /api/admin/community/posts/:id
글 완전 삭제(상태 무관, 신청도 함께 삭제).
- 성공: 200 `POST_DELETED`
- 오류: 404 `POST_NOT_FOUND`

### DELETE /api/admin/community/applications/:id
신청 삭제(소유권 무관, 프록시 이메일도 함께 삭제).
- 성공: 200 `APPLICATION_DELETED`
- 오류: 404 `APPLICATION_NOT_FOUND`

### GET /api/admin/community/reports
신고함.
- 쿼리: `status`(기본 `pending`)
- 성공: 200 `ADMIN_REPORTS_LIST`, `data`: `[{ id, reporter, reason, status, createdAt, resolvedAt, resolutionNote, targetType, reportedStudent, reportedStudentId, targetTitle, targetBody, targetExists, targetPostId }]`(오래된 순. 대상 정보는 접수 시점 스냅샷)

### POST /api/admin/community/reports/:id/resolve
조치 없이 신고만 처리 완료("반려").
- 본문: `note`(선택, 500자 이하. 신고자에게 보이는 처리 안내)
- 성공: 200 `REPORT_RESOLVED`
- 오류: 400 `INVALID_RESOLUTION_NOTE`, 404 `REPORT_NOT_FOUND`(없거나 이미 처리됨)

### POST /api/admin/community/reports/:id/sanction
신고 대상 계정 제재 + 신고된 글·신청 삭제 + 신고 처리 완료를 한 번에 한다.
- 본문: `scope`(`post_apply` 경고성 | `full` 전면), `duration`(`1d`·`3d`·`7d`·`30d`·`permanent`), `reason`(필수. 제재받는 사용자에게 보임), `resolutionNote`(선택, 500자 이하. 신고자에게 보임)
- 성공: 200 `REPORT_SANCTIONED`
- 오류: 400 `INVALID_SCOPE`, `INVALID_DURATION`, `REQUIRED_REASON`, `INVALID_RESOLUTION_NOTE`, `NO_REPORTED_STUDENT`(대상 id가 없는 옛 신고) / 404 `REPORT_NOT_FOUND`
- 메모: 이미 처리된 신고에도 제재는 걸린다(신고 처리 단계만 아무 변화 없음).

### GET /api/admin/community/students/:id/summary
신고 대상자 요약(읽기 전용, 실제 이메일 등은 주지 않음).
- 성공: 200 `ADMIN_REPORTED_STUDENT_SUMMARY`, `data`: `{ id, nickname, department, admissionYear, joinedAt, postCount, applicationCount, reportsReceived: { pending, resolved, total }, sanctions: [{ id, scope, reason, startsAt, endsAt, liftedAt, state: 'active'|'expired'|'lifted' }] }`
- 오류: 404 `STUDENT_NOT_FOUND`

### POST /api/admin/community/students/:id/sanction
신고 없이 직접 제재(글에서 작성자를 눌러 조치). 글·신청 삭제나 신고 처리는 하지 않는다.
- 본문: `scope`, `duration`, `reason`(위와 같음)
- 성공: 200 `STUDENT_SANCTIONED`
- 오류: 400 `INVALID_SCOPE`, `INVALID_DURATION`, `REQUIRED_REASON`, `CANNOT_SANCTION_ADMIN` / 404 `STUDENT_NOT_FOUND`

### GET /api/admin/sanctions
현재 유효한 제재(해제 안 됐고 기간이 남았거나 영구).
- 성공: 200 `ADMIN_SANCTIONS_LIST`, `data`: `[{ id, student, reason, scope, startsAt, endsAt }]`

### POST /api/admin/sanctions/:id/lift
제재 조기 해제.
- 성공: 200 `SANCTION_LIFTED`
- 오류: 404 `SANCTION_NOT_FOUND`(없거나 이미 해제됨)

### GET /api/admin/inquiries
문의함.
- 쿼리: `status`(기본 `open`)
- 성공: 200 `ADMIN_INQUIRIES_LIST`, `data`: `[{ id, title, content, status, createdAt, resolvedAt, resolutionNote, student }]`

### POST /api/admin/inquiries/:id/resolve
문의 처리 완료.
- 본문: `note`(선택, 500자 이하. 문의자에게 보이는 답변)
- 성공: 200 `INQUIRY_RESOLVED`
- 오류: 400 `INVALID_RESOLUTION_NOTE`, 404 `INQUIRY_NOT_FOUND`(없거나 이미 처리됨)

### GET /api/admin/stats
대시보드 통계.
- 성공: 200 `ADMIN_STATS`, `data`: `{ activeSessions, pending: { reports, inquiries, posts }, last24h: { signups, chatQuestions, chatNotFound, activeStudents }, totalStudents }`
  - `activeSessions`: 최근 5분 안에 요청이 있었던 계정 수(`student_activity`)
  - `totalStudents`: 가입 수에서 옛 테스트 계정 수를 뺀 값

### GET /api/admin/stats/trend
지표 추이(그래프).
- 쿼리: `range`(`24h` 기본 | `30d` | `1y` | `all`)
- 성공: 200 `ADMIN_STATS_TREND`, `data`: `{ range, unit: 'hour'|'day', generatedAt, points: [{ at, signups, chatQuestions, chatNotFound }] }`(`at`: 시간 단위면 ISO 시각, 일 단위면 KST `YYYY-MM-DD`)
- 오류: 400 `INVALID_RANGE`

---

## 11. 기타

### POST /api/email-relay/inbound
Resend 인바운드 웹훅. 커뮤니티 매칭 프록시 주소로 온 메일을 실제 수신자에게 전달한다. 브라우저가 부르는 API가 아니다.
- 인증: 세션 없음. 요청 원문(`req.rawBody`)으로 Resend 서명을 검증한다.
- 본문: Resend 이벤트(`type`, `data.to`, `data.email_id`)
- 응답: 200 `RELAYED`(전달함), 200 `IGNORED`(`email.received`가 아닌 이벤트), 200 `PROXY_NOT_FOUND`(모르는 프록시 주소 — 재시도하지 않게 200), 400 `INVALID_SIGNATURE`. 전달 중 예외는 500(Resend가 재시도하고, 중복 발송은 idempotency key로 막는다).

### GET /api/version
지금 응답하는 서버의 배포 커밋 확인용.
- 인증: 없음
- 응답: 봉투 없이 `{ commit, branch }`(Railway가 넣는 `RAILWAY_GIT_COMMIT_SHA`·`RAILWAY_GIT_BRANCH`, 없으면 `'unknown'`)

### GET /
서버 동작 확인. 텍스트 `Wonkwang University AI Chat Server is Running`.

---

## 부록: 엔드포인트 한눈에 보기

인증 열: 없음 = 로그인 불필요, 로그인 = `requireAuth`, 관리자 = `requireAuth` + `requireAdmin`, 커뮤니티 = 로그인 + 전면 정지 차단, 서명 = Resend 웹훅 서명.

| 메서드 | 경로 | 인증 | 설명 |
|---|---|---|---|
| GET | `/api/auth/google` | 없음 | Google 로그인 시작(동의 버전 필수, 302) |
| GET | `/api/auth/google/reauth` | 로그인 | 계정 삭제 전 Google 재인증 시작(302) |
| GET | `/api/auth/google/callback` | 없음 | 로그인·재인증 공통 콜백(302) |
| POST | `/api/auth/email/request` | 없음 | 이메일 로그인 코드 발송 |
| POST | `/api/auth/email/verify` | 없음 | 이메일 코드 확인 → 로그인·가입 |
| POST | `/api/auth/email/delete-reauth/request` | 로그인 | 이메일 계정 삭제 재인증 코드 발송 |
| POST | `/api/auth/email/delete-reauth/verify` | 로그인 | 삭제 재인증 코드 확인 |
| POST | `/api/auth/logout` | 없음 | 로그아웃(세션 파기) |
| GET | `/api/me` | 로그인 | 내 정보 |
| POST | `/api/me/consent` | 로그인 | 약관·개인정보 동의 기록 |
| PATCH | `/api/me` | 로그인 | 프로필 수정 |
| PUT | `/api/me/leave-periods` | 로그인 | 휴학 기간 저장 |
| DELETE | `/api/me` | 로그인 + 재인증 | 계정 삭제 |
| GET | `/api/onboarding/departments` | 없음 | 학과 목록 |
| GET | `/api/onboarding/tracks` | 없음 | 세부전공 목록 |
| POST | `/api/onboarding` | 로그인 | 온보딩(최초 학사 정보) |
| GET | `/api/courses/catalog` | 로그인 | 학기별 개설 과목 검색 |
| GET | `/api/my-courses/semesters` | 로그인 | 수강 기록 있는 학기 목록 |
| GET | `/api/my-courses/timetable` | 로그인 | 학기 시간표 |
| GET | `/api/my-courses/summary` | 로그인 | 학기별·전체 학점·평점 |
| GET | `/api/my-courses/retake-eligible` | 로그인 | 재수강 대상 과목 |
| GET | `/api/my-courses` | 로그인 | 내 과목 목록 |
| POST | `/api/my-courses` | 로그인 | 과목 추가 |
| POST | `/api/my-courses/import/pdf` | 로그인 | PDF 파싱(미리보기) |
| POST | `/api/my-courses/import/text` | 로그인 | 붙여넣은 전체성적조회 텍스트 파싱 |
| POST | `/api/my-courses/import/confirm` | 로그인 | 파싱 결과 일괄 등록 |
| PATCH | `/api/my-courses/:id` | 로그인 | 성적·점수·전공 구분 수정 |
| DELETE | `/api/my-courses` | 로그인 | 내 과목 전체 삭제 |
| DELETE | `/api/my-courses/:id` | 로그인 | 과목 삭제 |
| GET | `/api/graduation/status` | 로그인 | 졸업요건 진단 |
| GET | `/api/chat/conversations/current` | 로그인 | 현재 대화와 메시지 |
| POST | `/api/chat/messages` | 로그인 | 챗봇 질문(하루 20개) |
| GET | `/api/career/sessions/latest` | 로그인 | 최근 진로 상담 |
| GET | `/api/career/roadmap/latest` | 로그인 | 최근 확정 진로·로드맵 |
| GET | `/api/career/sessions/:id` | 로그인 | 진로 상담 상세 |
| POST | `/api/career/sessions` | 로그인 | 새 진로 상담 |
| POST | `/api/career/sessions/:id/fixed-answers` | 로그인 | 고정 질문 답 제출 |
| PATCH | `/api/career/sessions/:id/fixed-answers` | 로그인 | 고정 질문 답 수정 |
| POST | `/api/career/sessions/:id/messages` | 로그인 | 자유 대화 한 턴 |
| POST | `/api/career/sessions/:id/candidates` | 로그인 | 진로 후보 생성 |
| POST | `/api/career/sessions/:id/confirm` | 로그인 | 진로 확정·로드맵 생성 |
| GET | `/api/community/my-sanction` | 커뮤니티 | 내 제재 상태 |
| GET | `/api/community` | 커뮤니티 | 승인된 글 목록·검색 |
| POST | `/api/community` | 커뮤니티 | 글 작성 |
| GET | `/api/community/mine` | 커뮤니티 | 내가 쓴 글 |
| GET | `/api/community/:id` | 커뮤니티 | 글 상세 |
| PATCH | `/api/community/:id` | 커뮤니티 | 글 수정(재승인) |
| DELETE | `/api/community/:id` | 커뮤니티 | 글 삭제 |
| POST | `/api/community/:id/close` | 커뮤니티 | 모집 마감 |
| POST | `/api/community/:id/report` | 커뮤니티 | 글 신고 |
| POST | `/api/community/:id/apply` | 커뮤니티 | 신청 |
| GET | `/api/community/:id/applications` | 커뮤니티 | 글의 신청자 목록(글쓴이) |
| GET | `/api/community/applications/mine` | 커뮤니티 | 내가 낸 신청 |
| POST | `/api/community/applications/:id/accept` | 커뮤니티 | 신청 수락 |
| POST | `/api/community/applications/:id/reject` | 커뮤니티 | 신청 반려 |
| POST | `/api/community/applications/:id/report` | 커뮤니티 | 신청 메시지 신고 |
| GET | `/api/community/reports/mine` | 커뮤니티 | 내 신고 내역 |
| GET | `/api/community/reports/unseen-count` | 커뮤니티 | 확인 안 한 신고 결과 수 |
| POST | `/api/community/reports/seen` | 커뮤니티 | 신고 결과 확인 표시 |
| POST | `/api/inquiries` | 로그인 | 문의 작성 |
| GET | `/api/inquiries/mine` | 로그인 | 내 문의 |
| GET | `/api/admin/community/posts` | 관리자 | 상태별 글 목록 |
| POST | `/api/admin/community/posts/:id/approve` | 관리자 | 글 승인 |
| POST | `/api/admin/community/posts/:id/reject` | 관리자 | 글 반려 |
| DELETE | `/api/admin/community/posts/:id` | 관리자 | 글 삭제 |
| DELETE | `/api/admin/community/applications/:id` | 관리자 | 신청 삭제 |
| GET | `/api/admin/community/reports` | 관리자 | 신고함 |
| POST | `/api/admin/community/reports/:id/resolve` | 관리자 | 신고 처리 완료(조치 없음) |
| POST | `/api/admin/community/reports/:id/sanction` | 관리자 | 신고 대상 제재·삭제·처리 |
| GET | `/api/admin/community/students/:id/summary` | 관리자 | 신고 대상자 요약 |
| POST | `/api/admin/community/students/:id/sanction` | 관리자 | 직접 제재 |
| GET | `/api/admin/sanctions` | 관리자 | 유효한 제재 목록 |
| POST | `/api/admin/sanctions/:id/lift` | 관리자 | 제재 해제 |
| GET | `/api/admin/inquiries` | 관리자 | 문의함 |
| POST | `/api/admin/inquiries/:id/resolve` | 관리자 | 문의 처리 완료 |
| GET | `/api/admin/stats` | 관리자 | 대시보드 통계 |
| GET | `/api/admin/stats/trend` | 관리자 | 지표 추이 |
| POST | `/api/email-relay/inbound` | 서명 | Resend 인바운드 메일 중계 |
| GET | `/api/version` | 없음 | 배포 커밋·브랜치 |
| GET | `/` | 없음 | 서버 동작 확인(텍스트) |
