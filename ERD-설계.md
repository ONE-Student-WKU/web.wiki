# ERD 설계 (v4.0 — 피벗판)

> [API-설계](API-설계) v4.0의 각 섹션 번호를 근거로 작성했습니다.
> 기존 v3.5(colleges/departments/professors/templates/course_offerings 등 20여 개 테이블, 인트라넷 전 영역)는 전부 폐기합니다.
> 컴퓨터·소프트웨어공학과 1개 학과, 화면 4개(로그인/홈/과목 관리/졸업요건 진단) 스코프에 맞춰 **12개 테이블**로 대폭 축소했습니다. MySQL 문법 기준.
> **2026-08-12 갱신**: 학칙 원문·이수규정을 실제로 확보하면서 학과 개편(2026학번부터 "공학3계열" 광역단위 모집으로 전환) 사실이 드러나 학과/트랙/졸업요건 관련 테이블을 다시 설계했습니다. 자세한 배경은 `db/regulations/`, `db/curriculum/` 참고.

## 1. 전체 구조 개요

| 테이블 | 설명 | 관계 |
|---|---|---|
| `departments` | 학과 마스터 (컴퓨터·소프트웨어공학과, 공학3계열 2건) | students(1:N), tracks(1:N), curriculum_requirements(1:N) |
| `tracks` | 세부전공(트랙) 마스터 — 광역단위 학과에서만 사용 | departments(N:1), students(1:N) |
| `students` | 학생 계정 | 아래 개인 데이터 전체(1:N) |
| `courses` | 개설과목 카탈로그 (분반 단위, 전공만 — 교양은 무카탈로그) | course_schedules(1:N), student_courses(1:N) |
| `course_schedules` | 과목별 요일/교시 | courses(N:1) |
| `student_courses` | 내 수강·성적 (통합) | students/courses(N:1) |
| `curriculum_requirements` | 졸업 이수요건 카테고리·기준학점 | curriculum_required_courses(1:N) |
| `curriculum_required_courses` | 카테고리별 필수 지정 과목 | curriculum_requirements(N:1) |
| `regulation_documents` | 학칙·이수규정 원문 메타 | regulation_chunks(1:N) |
| `regulation_chunks` | RAG 검색 대상 텍스트 조각 | regulation_documents(N:1) |
| `chat_conversations` | 챗봇 대화방 | students(N:1), chat_messages(1:N) |
| `chat_messages` | 챗봇 대화 메시지 (근거 인용 포함) | chat_conversations(N:1) |

`colleges`/`professors`/`templates`/`course_offerings`/`leave_requests`/`withdrawal_requests`/`refund_requests`/`tuition_*`/`attendance_records`/`official_leave_requests`/`course_evaluations`/`completed_course_items`/`home_shortcuts`/`shortcut_catalog`/`academic_calendar`는 전부 폐기 — 스코프에서 빠진 기능(학적변동/출결/등록금/교수시간표검색/수업평가/홈바로가기/공지사항)에만 쓰이던 테이블입니다.

---

## 2. 학과·트랙 마스터

```sql
CREATE TABLE departments (
  id    INT AUTO_INCREMENT PRIMARY KEY,
  name  VARCHAR(100) NOT NULL,

  CONSTRAINT uq_departments_name UNIQUE (name)
);

CREATE TABLE tracks (
  id             INT AUTO_INCREMENT PRIMARY KEY,
  department_id  INT NOT NULL,
  name           VARCHAR(100) NOT NULL,

  FOREIGN KEY (department_id) REFERENCES departments(id),
  CONSTRAINT uq_tracks_department_name UNIQUE (department_id, name)
);
```
- API 명세: 1.3(온보딩)
- **왜 학과가 2건인가**: "컴퓨터·소프트웨어공학과"(~2025학번, 졸업 136점 체계)와 "공학3계열"(2026학번~, 졸업 130점 체계)은 이수구조 자체가 달라서 같은 학과로 취급하면 학번 분기 로직이 꼬입니다. 원광대가 실제로 2026학번부터 광역단위 모집으로 개편한 사실을 학칙 원문·교육과정 책자로 확인했습니다.
- **tracks가 왜 필요한가**: 공학3계열처럼 광역단위로 입학해 2학년 진급 시 세부전공(컴퓨터·소프트웨어공학전공/게임콘텐츠학전공)을 선택하는 학과 대응. `departments`를 애초에 확장성 때문에 테이블로 분리했던 것과 같은 이유로, 세부전공도 문자열 컬럼이 아니라 FK로 통제된 값만 고르게 함(오타 방지, 2027학번부터 트랙이 "AI공학계열"로 다시 개편될 예정인 것도 이미 확인됨 — 그때 행만 추가하면 됨).

---

## 3. 학생 계정

```sql
CREATE TABLE students (
  id                       INT AUTO_INCREMENT PRIMARY KEY,
  email                    VARCHAR(255) NOT NULL,
  password                 VARCHAR(255) NOT NULL,
  name                     VARCHAR(50) NOT NULL,

  department_id            INT,
  track_id                 INT,     -- 공학3계열 등 광역단위 학과만 해당, 2학년 진급 시 선택. 그 외 NULL
  admission_year           INT,
  enrollment_type          ENUM('GENERAL', 'TRANSFER_ADMISSION', 'MAJOR_CHANGE'),  -- 일반재학생 / 편입생 / 전과생
  major_change_grade       TINYINT,  -- 전과생만 해당(몇 학년에 전과했는지). 1·2학년 전과는 전공 전액,
                                     -- 3·4학년 전과만 최소전공 48학점으로 완화되므로 필요. 그 외 NULL
  second_department_id     INT,      -- 복수전공 대상 학과. 복수전공 안 하면 NULL
  career_counseling_count  INT NOT NULL DEFAULT 0,  -- 자기계발심층상담 누적 참여 횟수
  onboarding_completed_at  TIMESTAMP NULL,

  created_at               TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  CONSTRAINT uq_students_email UNIQUE (email),
  FOREIGN KEY (department_id) REFERENCES departments(id) ON DELETE SET NULL,
  FOREIGN KEY (track_id) REFERENCES tracks(id) ON DELETE SET NULL,
  FOREIGN KEY (second_department_id) REFERENCES departments(id) ON DELETE SET NULL
);
```
- API 명세: 1.1(회원가입), 1.2(로그인), 1.3(온보딩), 2.1(`/api/me`)
- ~~`department`는 현재 학과가 1개뿐이라 별도 마스터 테이블 없이 고정 텍스트로 저장~~ → **정정**: 학과가 2건(구학과/공학3계열)으로 갈리면서 FK로 전환. v3.5의 `colleges`/`departments` FK 구조를 다시 쓰는 셈이지만, 이번엔 회원가입/온보딩 확장성 때문이 아니라 학번별 학과 개편 자체를 표현하기 위함입니다.
- `major_change_grade`는 전과가 이미 일어난 과거 사실이라 온보딩에서 `enrollmentType=MAJOR_CHANGE` 선택 시 조건부로 같이 받습니다(API-설계 1.3). 반면 `second_department_id`(복수전공)/`career_counseling_count`(상담 횟수)는 재학 중 계속 바뀌거나 늘어나는 값이라 온보딩 1회성이 아니라 홈 화면 프로필에서 별도로 갱신합니다(API-설계 2.2).
- 로그인은 `email` 기준(UNIQUE) — 학번 자동발급 로직도 폐기 (더 이상 학번 식별이 필요한 학적 관련 화면이 없음)

---

## 4. 과목 카탈로그

```sql
CREATE TABLE courses (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  section    VARCHAR(10),  -- 분반 (예: "01"), 없으면 NULL
  professor  VARCHAR(50),
  credits    DECIMAL(2,1) NOT NULL,
  category   ENUM('전공필수', '전공선택', '교양필수', '교양선택', '일반선택'),

  CONSTRAINT uq_courses_name_section UNIQUE (name, section)
);

CREATE TABLE course_schedules (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  course_id   INT NOT NULL,
  day         VARCHAR(10) NOT NULL,  -- 월/화/수/목/금
  period      INT NOT NULL,

  FOREIGN KEY (course_id) REFERENCES courses(id) ON DELETE CASCADE
);
```
- API 명세: 3.1(카탈로그 검색), 3.2(직접 입력 경로), 3.3(시간표형 조회)
- ~~`courses.id`: `학수번호-분반` 문자열 PK~~ → **정정**: 자동증가 정수로 전환. 학수번호는 단순 구분 코드일 뿐이라 앱 내부에서 저장할 이유가 없고(오히려 학수번호를 모르는 과목도 등록 가능해야 함 — 예: 구학과 "기업연계프로젝트2"), `(name, section)`을 자연키로 잡아 재시딩 idempotency를 확보했습니다.
- **교양은 이제 카탈로그를 두지 않습니다.** 전공은 카탈로그에서 검색·선택하지만, 교양은 과목 종류가 너무 방대해서 학생이 `student_courses`에 직접 입력합니다(아래 5번 참고). 그래서 `courses`는 전공 과목만 다룹니다.
- `category`를 `VARCHAR`가 아니라 `ENUM`으로 제한한 이유: 학과·트랙과 같은 논리 — 이수구분은 다섯 가지로 고정된 통제된 값이라 자유입력으로 둘 이유가 없습니다.
- `course_schedules`: 한 과목이 주 2회 이상 수업하면 행이 여러 개

---

## 5. 내 수강·성적 (통합)

```sql
CREATE TABLE student_courses (
  id                INT AUTO_INCREMENT PRIMARY KEY,
  student_id        INT NOT NULL,
  course_id         INT,              -- 전공(카탈로그 선택)만 채워짐, 교양 자유입력이면 NULL
  name              VARCHAR(100) NOT NULL,
  credits           DECIMAL(2,1) NOT NULL,
  category          ENUM('전공필수', '전공선택', '교양필수', '교양선택', '일반선택') NOT NULL,
  year              INT NOT NULL,
  semester          TINYINT NOT NULL,
  midterm           DECIMAL(5,2),
  final             DECIMAL(5,2),
  attendance_score  DECIMAL(5,2),
  assignment        DECIMAL(5,2),
  etc               DECIMAL(5,2),
  gpa               DECIMAL(3,2),
  letter_grade      VARCHAR(5),

  FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE,
  FOREIGN KEY (course_id) REFERENCES courses(id) ON DELETE SET NULL
);
```
- API 명세: 3.2(목록 조회/추가/수정/삭제), 3.4(전체 성적 요약)
- v3.5의 `student_courses`(등록 여부만) + `grades`(점수) 두 테이블을 **한 테이블로 통합** — Figma에서 "과목 관리" 화면 자체를 하나로 합치기로 한 결정과 대응
- **`course_id`는 이제 nullable입니다.** 전공은 카탈로그에서 고르면 `course_id`가 채워지고 그 시점의 `name`/`credits`/`category`가 스냅샷으로 복사됩니다(카탈로그가 나중에 바뀌어도 이미 등록한 이수 기록은 안 변함). 교양(또는 카탈로그에 없는 전공 과목)은 `course_id` 없이 `name`/`credits`/`category`를 학생이 직접 입력합니다. 즉 `course_id`는 "카탈로그에서 골랐다는 참고용 연결고리"일 뿐, 실제 이수 기록에 필요한 값은 항상 이 테이블 자체에 있어 `course_id` 유무와 무관하게 조회·학점계산이 가능합니다.
- 점수 컬럼은 전부 NULL 허용 — 학기 초 과목만 추가하고 성적은 나중에 입력하는 경우 지원
- 학기별 집계(3.4)는 이 테이블을 `year`/`semester`로 `GROUP BY`해서 계산, 별도 요약 테이블 없음
- 시간표(3.3)는 `course_schedules`가 있어야 나오므로, `course_id`가 없는 교양 자유입력 과목은 시간표에 표시되지 않습니다(시간 정보 자체가 없으므로 정상 동작).

---

## 6. 졸업 이수요건

```sql
CREATE TABLE curriculum_requirements (
  id                  INT AUTO_INCREMENT PRIMARY KEY,
  department_id       INT NOT NULL,
  category            VARCHAR(30) NOT NULL,  -- 전공필수/전공선택/교양필수/교양선택/일반선택
  required_credits    DECIMAL(4,1) NOT NULL,
  description         VARCHAR(255),

  min_admission_year  INT,  -- NULL이면 하한 없음
  max_admission_year  INT,  -- NULL이면 상한 없음
  enrollment_type     ENUM('GENERAL', 'TRANSFER_ADMISSION', 'MAJOR_CHANGE'),  -- NULL이면 전체 공통
  min_course_count    INT,  -- "이 중 최소 N개" 식 OR 조건 (졸업인증제 등). NULL이면 미적용

  FOREIGN KEY (department_id) REFERENCES departments(id)
);

CREATE TABLE curriculum_required_courses (
  id             INT AUTO_INCREMENT PRIMARY KEY,
  requirement_id INT NOT NULL,
  course_name    VARCHAR(100) NOT NULL,

  FOREIGN KEY (requirement_id) REFERENCES curriculum_requirements(id) ON DELETE CASCADE
);
```
- API 명세: 4.1(졸업요건 진단)
- `min_admission_year`/`max_admission_year`: 같은 학과라도 학번 구간별로 전공 총계 학점이 다릅니다(2010~2016학번 72점 / 2017~2025학번 75점 / 2026학번~ 72점 — 산출 근거도 서로 다름). 이 두 컬럼으로 구간을 표현합니다.
- `enrollment_type`: 전과(3·4학년)/편입/복수전공생은 일반 재학생과 다른 완화된 최소전공 학점(공학계열 48점)을 적용받습니다(학칙시행규칙 제7·8조로 확인). 같은 `department_id`·학번 구간에 대해 `enrollment_type`별로 별도 행을 둘 수 있게 했습니다.
- `min_course_count`: `required_credits`(학점 총량) 방식으로 표현이 안 되는 "졸업인증제"류 요건 대응 — 전공현장실습/캡스톤디자인/사회봉사 중 **최소 1개**만 이수하면 되는 것 같은 OR 조건을 `curriculum_required_courses`에 연결된 과목 목록 + 이 컬럼으로 표현합니다.
- `curriculum_required_courses.course_name`을 과목명 텍스트로 둔 이유: 이수규정 원문이 학수번호 대신 과목명으로 필수과목을 지정하는 경우가 많아서(종교와원불교, 졸업논문 등도 이 구조로 표현)
- ~~**미수집 상태**: 컴퓨터·소프트웨어공학과 이수규정 원문 확보 전까지 이 두 테이블은 빈 상태~~ → **부분 해결**: 이수규정 원문은 확보됨(`db/regulations/`, `db/curriculum/`) — 졸업학점·전공학점·최소전공 학점·개별 필수과목까지 대부분 정리 완료. 다만 아직 DB에 시드는 안 된 상태이고, 2017~2025학번의 교양 학점 세부 분해(교양필수/교양선택 각 몇 학점)는 원문 자체가 구조적으로 확보 불가능한 것으로 확인됨(6번 항목 참고).

---

## 7. 학칙·규정 문서 (AI 챗봇 RAG)

```sql
CREATE TABLE regulation_documents (
  id             INT AUTO_INCREMENT PRIMARY KEY,
  title          VARCHAR(255) NOT NULL,
  category       VARCHAR(30),  -- 학칙 / 이수규정 등
  source_type    ENUM('CURATED', 'VERBATIM') NOT NULL,  -- 정리 문서 / 원문
  source_url     VARCHAR(500),
  effective_date DATE
);

CREATE TABLE regulation_chunks (
  id            INT AUTO_INCREMENT PRIMARY KEY,
  document_id   INT NOT NULL,
  chunk_index   INT NOT NULL,
  content       TEXT NOT NULL,
  embedding     JSON,  -- 임베딩 벡터. 서버에서 코사인 유사도 계산용

  FOREIGN KEY (document_id) REFERENCES regulation_documents(id) ON DELETE CASCADE
);
```
- API 명세: 2.3(챗봇 대화), 0.5(근거 없으면 모른다고 답하기 원칙)
- `regulation_documents.effective_date`: 원문 개정 시 수동 갱신하는 걸 감안해 "이 데이터가 언제 기준인지" 표시용
- ~~**미수집 상태**: 학칙 원문 확보 전~~ → **해결**: 원광대학교 통합규정관리시스템(rule.wonkwang.ac.kr)에서 학칙·학칙시행규칙·수업관리규정 전문(2026.06.26 개정본)을 확보해 `db/regulations/_source/`에 원본(hwpx/hwp)과 추출 텍스트로 저장해뒀습니다.
- **RAG 소스 전략(확정)**: `db/regulations/*.md`(주제별 정리 문서, 19건)를 주 소스로, `db/regulations/_source/*.txt`(학칙·시행규칙 원문)를 보조 소스로 함께 임베딩하는 하이브리드 방식으로 갑니다. 정리 문서만 쓰면 우리가 안 다룬 주제는 원문에 답이 있어도 챗봇이 불필요하게 "모른다"고 답하게 되고, 원문만 쓰면 조항 간 상호참조가 많아 청크 하나만 봐서는 맥락이 끊기는 경우가 많아서입니다. `source_type`으로 두 소스를 구분합니다.
- **청크 분할 기준(확정)**: 정리 문서는 `###` 소제목 단위, 원문은 `제N조(...)` 패턴 기준 조 단위로 코드에서 결정론적으로 분할합니다(LLM이 매번 판단하지 않음).
- **임베딩 저장 방식(확정)**: 현재 규모(청크 수백 개 수준)에서는 외부 벡터 DB가 오버킬이라, `regulation_chunks.embedding`에 벡터를 JSON으로 직접 저장하고 검색 시 서버(Node.js)에서 코사인 유사도를 계산합니다. 청크가 수만 개 이상으로 커지면 재검토가 필요합니다.
- `regulation_documents`/`regulation_chunks` 실제 시드(청킹 스크립트 실행, 임베딩 생성)는 아직 미착수.

---

## 8. 챗봇 대화

```sql
CREATE TABLE chat_conversations (
  id              INT AUTO_INCREMENT PRIMARY KEY,
  student_id      INT NOT NULL,
  created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_active_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE
);

CREATE TABLE chat_messages (
  id                INT AUTO_INCREMENT PRIMARY KEY,
  conversation_id   INT NOT NULL,
  role              VARCHAR(20) NOT NULL,  -- user / assistant
  content           TEXT,
  cited_chunk_ids   JSON,  -- regulation_chunks.id 배열, 근거 표시 UI용

  created_at        TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (conversation_id) REFERENCES chat_conversations(id) ON DELETE CASCADE
);
```
- API 명세: 2.3(챗봇 대화)
- `cited_chunk_ids`: 답변마다 근거로 쓴 청크를 기록해서, 화면에서 "출처 보기" 클릭 시 원문을 다시 보여줄 수 있게 함

---

## 9. 남은 확인 사항
- `curriculum_requirements`/`curriculum_required_courses` 실제 시드 — 원문은 확보됐으나 DB에는 아직 안 넣음
- 2017~2025학번의 교양 학점 세부 분해 — 구조적으로 학칙/교육과정 책자 어디에도 없는 것으로 확인됨(전부개정으로 옛 판본이 폐기됨). 학과 사무실 문의가 유일한 경로
- ~~전과/복수전공/자기계발상담 횟수를 학생이 언제·어떤 화면에서 입력·갱신하는지~~ → **확정**: 전과 학년은 온보딩(1.3)에서 조건부로, 그 외(복수전공/상담횟수/학과·전과·트랙 자체 변경)는 홈 화면 프로필 영역(API-설계 2.2)에서 `PATCH /api/me` 하나로 통일. 온보딩은 최초 1회 전용 유지(재요청 409). 챗봇 대화로 상담 횟수를 자동 증가시키는 연동은 추후 과제로 미룸. "이번 학기 상담 완료" 같은 시각적 표시(초록불 등)는 세션별 로그를 안 남기기로 한 결정과 맞지 않아 하지 않기로 함
- ~~학칙 원문은 확보됐으나 청크 분할 기준(조항 단위 등) 확정~~ → **확정**: 7번 섹션 참고 (하이브리드 소스 + 결정론적 분할 규칙)
- ~~임베딩 저장/검색 방식 확정~~ → **확정**: 7번 섹션 참고 (`regulation_chunks.embedding` JSON 컬럼 + 서버 코사인 유사도)
- `regulation_documents`/`regulation_chunks` 실제 시드(청킹 스크립트 실행, 임베딩 생성)는 아직 미착수
- 마이크로디그리는 스코프에서 제외하기로 결정 (졸업 필수요건이 아닌 순수 선택 인증이라 판단)
- 광역단위(공학3계열) 학생의 이수유형(복수전공형/전공심화형/전공융합형) 중 전공심화형만 지원, 나머지 두 유형(제2전공/마이크로디그리 조합)은 스코프 제외
- Claude API 모델: 우선 Haiku 4.5로 시작(검색된 근거를 요약·답변하는 작업이라 저비용 모델로 충분할 것으로 판단), 품질 이슈 있으면 Sonnet으로 승격 검토
