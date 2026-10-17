# ERD 설계

> **마지막 갱신 2026-10-17** · 기준: `db/schema.sql` + `db/migrate.js` (`develop` 21e8d8f)
> 이 페이지는 예전 **v4.0(피벗판, 12개 테이블)** 문서를 대체한다. 지금 스키마는 **41개 테이블**이다.
> 컬럼 정의의 원본은 언제나 `db/schema.sql`이다. 스키마를 바꾸면 이 페이지와 `db/ERD.md`를 같이 고친다.
> DBMS는 MySQL(문자셋 `utf8mb4`, 정렬 `utf8mb4_unicode_ci`), 데이터베이스 이름은 `wku_ai_chat`으로 고정이다.

## 1. 전체 구조

```mermaid
erDiagram
    departments ||--o{ tracks : "세부전공"
    departments |o--o{ students : "소속 학과"
    departments |o--o{ students : "제2전공 학과"
    tracks |o--o{ students : "세부전공"

    departments ||--o{ course_offerings : "개설"
    tracks |o--o{ course_offerings : "트랙 과목"
    course_offerings ||--o{ course_offering_schedules : "요일·교시"
    students ||--o{ student_courses : "수강·성적"
    course_offerings |o--o{ student_courses : "카탈로그 선택"
    student_courses ||--o{ student_course_schedules : "직접 입력 시간"

    departments ||--o{ curriculum_requirements : "졸업요건"
    curriculum_requirements ||--o{ curriculum_required_courses : "지정 과목"
    departments ||--o{ curriculum_courses : "편성표"
    tracks |o--o{ curriculum_courses : "트랙 편성"
    departments |o--o{ department_lineage : "이전·이후 학과"
    tracks |o--o{ department_lineage : "이전·이후 트랙"
    departments |o--o{ course_lineage : "변경 학과"
    departments |o--o{ curriculum_changes : "대상·후속 학과"
    tracks |o--o{ curriculum_changes : "대상·후속 트랙"
    linked_majors ||--o{ linked_major_courses : "과목"
    micro_degrees ||--o{ micro_degree_courses : "과목"

    regulation_versions |o--o{ regulation_versions : "대체한 판본"
    regulation_versions ||--o{ regulation_articles : "조문"
    regulation_articles |o--o{ regulation_applicability : "적용범위"
    regulation_articles ||--o{ regulation_relations : "출발 조문"
    regulation_articles |o--o{ regulation_relations : "대상 조문"
    departments |o--o{ course_equivalences : "동일과목"
    departments |o--o{ course_category_overrides : "이수구분 예외"

    regulation_documents ||--o{ regulation_chunks : "RAG 청크"
    students ||--o{ chat_conversations : "챗봇 대화"
    chat_conversations ||--o{ chat_messages : "메시지"

    students ||--o{ career_sessions : "진로 상담"
    career_sessions ||--o{ career_messages : "메시지"
    career_sessions ||--o{ career_candidates : "진로 후보"
    career_sessions ||--o{ career_roadmap_items : "과목 로드맵"

    students ||--o{ community_posts : "작성"
    community_posts ||--o{ community_applications : "신청"
    students ||--o{ community_applications : "신청자"
    community_applications ||--o{ community_email_proxies : "프록시 2개"
    students ||--o{ community_email_proxies : "수신자"
    students ||--o{ community_reports : "신고자"
    students |o--o{ community_reports : "피신고자"
    students ||--o{ student_sanctions : "제재 대상"
    students ||--o{ student_sanctions : "제재한 관리자"
    community_reports |o--o{ student_sanctions : "근거 신고"

    students ||--o{ inquiries : "문의"
    students ||--o| student_activity : "최근 활동"
    students ||--o{ pdf_import_logs : "PDF 가져오기"

    departments {
        int id PK
        varchar name UK
    }
    tracks {
        int id PK
        int department_id FK
        varchar name
    }
    students {
        int id PK
        varchar email UK
        varchar name UK
        int department_id FK
        int track_id FK
        int second_department_id FK
        int admission_year
        enum enrollment_type
    }
    course_offerings {
        int id PK
        int department_id FK
        int track_id FK
        int year
        tinyint semester
        varchar course_code
        varchar course_name
    }
    course_offering_schedules {
        int id PK
        int offering_id FK
        varchar day
        int period
    }
    student_courses {
        int id PK
        int student_id FK
        int course_id FK
        varchar name
        enum category
        int year
        tinyint semester
    }
    student_course_schedules {
        int id PK
        int student_course_id FK
        varchar day
        int period
    }
    curriculum_requirements {
        int id PK
        int department_id FK
        varchar category
        decimal required_credits
        varchar rule_key
    }
    curriculum_required_courses {
        int id PK
        int requirement_id FK
        varchar course_name
    }
    curriculum_courses {
        int id PK
        int department_id FK
        int track_id FK
        tinyint grade
        varchar semester
        varchar course_key
    }
    department_lineage {
        int id PK
        int from_department_id FK
        int from_track_id FK
        int to_department_id FK
        int to_track_id FK
        enum relation
    }
    course_lineage {
        int id PK
        varchar from_course_key
        varchar to_course_key
        int department_id FK
    }
    curriculum_changes {
        int id PK
        enum subject_type
        varchar subject_key
        int department_id FK
        int track_id FK
        int successor_department_id FK
        int successor_track_id FK
    }
    linked_majors {
        int id PK
        varchar name
    }
    linked_major_courses {
        int id PK
        int linked_major_id FK
        varchar course_name
    }
    micro_degrees {
        int id PK
        varchar name
    }
    micro_degree_courses {
        int id PK
        int micro_degree_id FK
        varchar course_name
    }
    regulation_versions {
        int id PK
        varchar doc_code
        varchar version_label
        int supersedes_version_id FK
    }
    regulation_articles {
        int id PK
        int version_id FK
        varchar article_key
    }
    regulation_applicability {
        int id PK
        varchar rule_code UK
        int article_id FK
        enum scope
    }
    regulation_relations {
        int id PK
        int from_article_id FK
        int to_article_id FK
        enum relation
    }
    course_equivalences {
        int id PK
        int department_id FK
        varchar from_course_key
        varchar to_course_key
    }
    course_category_overrides {
        int id PK
        int department_id FK
        varchar course_key
        int academic_year
    }
    regulation_documents {
        int id PK
        varchar title
        enum source_type
        int book_year
    }
    regulation_chunks {
        int id PK
        int document_id FK
        json embedding
    }
    chat_conversations {
        int id PK
        int student_id FK
    }
    chat_messages {
        int id PK
        int conversation_id FK
        varchar role
        json cited_chunk_ids
    }
    career_sessions {
        int id PK
        int student_id FK
        enum status
    }
    career_messages {
        int id PK
        int session_id FK
    }
    career_candidates {
        int id PK
        int session_id FK
        varchar career_name
    }
    career_roadmap_items {
        int id PK
        int session_id FK
        varchar course_name
    }
    community_posts {
        int id PK
        int author_id FK
        varchar status
    }
    community_applications {
        int id PK
        int post_id FK
        int applicant_id FK
    }
    community_email_proxies {
        int id PK
        int application_id FK
        int owner_id FK
        varchar proxy_email UK
    }
    community_reports {
        int id PK
        int reporter_id FK
        int reported_student_id FK
        varchar target_type
        int target_id
    }
    student_sanctions {
        int id PK
        int student_id FK
        int created_by FK
        int report_id FK
    }
    inquiries {
        int id PK
        int student_id FK
        varchar status
    }
    student_activity {
        int student_id PK
        datetime last_seen_at
    }
    pdf_import_logs {
        int id PK
        int student_id FK
        varchar period
    }
    sessions {
        varchar session_id PK
        int expires
    }
    email_login_tokens {
        int id PK
        varchar email
        varchar code_hash
    }
```

`sessions`, `email_login_tokens`는 다른 테이블과 FK가 없는 독립 테이블이다. `community_reports.target_id`는 글/신청을 가리키는 다형 참조라 FK가 없다.

**도메인 묶음**

| 묶음 | 테이블 | 절 |
|---|---|---|
| 학과·교육과정 | `departments`, `tracks`, `curriculum_courses`, `department_lineage`, `course_lineage`, `curriculum_changes`, `linked_majors`, `linked_major_courses`, `micro_degrees`, `micro_degree_courses` | 2 |
| 학생 | `students` | 3 |
| 과목·수강 | `course_offerings`, `course_offering_schedules`, `student_courses`, `student_course_schedules` | 4 |
| 졸업요건·규정 판단 | `curriculum_requirements`, `curriculum_required_courses`, `regulation_versions`, `regulation_articles`, `regulation_applicability`, `regulation_relations`, `course_equivalences`, `course_category_overrides` | 5 |
| 챗봇·RAG | `regulation_documents`, `regulation_chunks`, `chat_conversations`, `chat_messages` | 6 |
| 진로 | `career_sessions`, `career_messages`, `career_candidates`, `career_roadmap_items` | 7 |
| 커뮤니티 | `community_posts`, `community_applications`, `community_email_proxies`, `community_reports`, `student_sanctions` | 8 |
| 문의·관리 | `inquiries`, `student_activity` | 9 |
| 로그인·세션 | `sessions`, `email_login_tokens` | 10 |
| 기타 | `pdf_import_logs` | 11 |

학과·교육과정 묶음은 학교 책자·시간표에서 시딩하는 **기준 데이터**다. 학생·수강·챗봇·진로·커뮤니티·문의 묶음은 서비스 사용 중에 쌓이는 **사용자 데이터**이고, 거의 모두 `students`에 `ON DELETE CASCADE`로 묶여 계정을 지우면 함께 지워진다(예외: `student_sanctions.created_by`, 아래 8절). 규정 판단 묶음의 `regulation_*`(7.5절) 테이블은 챗봇 검색용 `regulation_documents`/`regulation_chunks`와 일부러 분리했다(재시딩 주기와 키가 달라서, `docs/regulation-engine/DECISIONS.md` D-24).

### 스키마가 운영 DB에 반영되는 방식

- `db/schema.sql`은 전부 `CREATE TABLE IF NOT EXISTS`다. 이미 있는 테이블에는 새 컬럼이 들어가지 않는다.
- 그래서 기존 테이블 변경은 `db/migrate.js`의 guard 함수가 `INFORMATION_SCHEMA`를 확인한 뒤 필요할 때만 `ALTER`한다(멱등). 운영에서는 백엔드 배포의 Pre-Deploy Command와 재시딩 크론 첫 단계에서 `node db/migrate.js`가 돈다.
- 새 컬럼을 추가할 때는 `schema.sql`의 `CREATE TABLE`과 `migrate.js`의 guard를 **둘 다** 고친다.

### schema.sql과 migrate.js가 다른 곳

| 항목 | 차이 | 영향 |
|---|---|---|
| `community_reports.reported_student_id` FK | `schema.sql`은 이름 없는 FK, `migrate.js`는 `fk_reports_reported_student`라는 이름으로 추가 | 동작은 같다. 제약 이름만 DB마다 다를 수 있다 |
| `student_courses.semester`, `course_offerings.semester` | `migrate.js`가 2학기 값을 2→3으로 한 번만 바꾸고 컬럼 코멘트 `season_semester_renumbered_v1`을 표식으로 남긴다. `schema.sql`에는 이 코멘트가 없다 | 표식이 없는 DB에 `migrate.js`를 처음 돌리면 `semester = 2`인 행이 3이 된다. 빈 DB에서는 영향 없음 |
| `students.uq_students_name` | `schema.sql`에는 항상 있다. `migrate.js`는 기존 DB에 닉네임 중복이 있으면 제약 추가를 **건너뛰고** 경고만 남긴다 | 운영 DB에 이 제약이 실제로 걸려 있는지는 이 문서에서 확인하지 않았다 |
| `students`의 일부 컬럼 위치 | `migrate.js`는 `language`, `consented_at`, `consent_version`, `leave_periods`, `home_layout`, `oauth_*`, `role`을 위치 지정 없이(맨 뒤에) 추가한다 | 컬럼 순서만 다르다. 동작 영향 없음 |
| `student_courses.counted_major` 값 | 스키마 주석은 `PRIMARY`·`SECOND`만 적었지만 `server/services/secondMajorCredits.js`는 `GENERAL`(일반선택으로 셈)도 받는다 | 아래 4절 표는 코드 기준으로 적었다 |
| `schema.sql` 머리 주석 | v3.5 폐기 목록에 `course_offerings`가 있지만, 같은 이름의 테이블을 2026-08-15에 새 의미로 다시 만들었다 | 지금의 `course_offerings`는 살아 있는 테이블이다(4절) |

---

## 2. 학과·교육과정

### `departments` — 학과 마스터
학과·계열 한 곳당 한 행. 개편으로 이수구조가 달라진 학과는 별개 행이다(예: `컴퓨터·소프트웨어공학과` ~2025학번 / `공학3계열` 2026학번~).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `name` | VARCHAR(100) | NOT NULL, UNIQUE `uq_departments_name` | 학과·계열 이름. 시드의 자연키 |

`schema.sql` 끝에서 `컴퓨터·소프트웨어공학과`, `공학3계열`과 그 두 트랙을 기본으로 넣는다. 나머지 학과는 `db/seed/departments.json`(126개)에서 시딩한다.

### `tracks` — 세부전공(트랙)
광역 계열에서 2학년 진급 때 고르는 세부전공, 또는 학과 안의 전공 구분(예: `약학과(2+4년제)`).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `department_id` | INT | NOT NULL, FK → `departments.id` | 소속 학과 |
| `name` | VARCHAR(100) | NOT NULL | 세부전공 이름 |

UNIQUE `uq_tracks_department_name (department_id, name)`.

### `curriculum_courses` — 학년·학기 교육과정 편성표
책자의 학과별 "전공과목 이수" 표를 행으로 옮긴 것. "1학년 2학기 과목 전부"처럼 빠짐없이 나열해야 하는 질문은 RAG가 아니라 이 테이블로 답한다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `department_id` | INT | NOT NULL, FK → `departments.id` | |
| `track_id` | INT | NULL, FK → `tracks.id` | 트랙별 편성일 때만. 없으면 NULL |
| `min_admission_year` | INT | NULL | 적용 학번 하한(학년도 책자 단위) |
| `max_admission_year` | INT | NULL | 적용 학번 상한 |
| `grade` | TINYINT | NOT NULL | 학년 |
| `semester` | VARCHAR(5) | NOT NULL | `"1"`, `"2"`, 또는 `"1,2"`(두 학기 개설) — `FIND_IN_SET`으로 조회 |
| `category` | VARCHAR(20) | NOT NULL | 이수구분 원문 |
| `course_code` | VARCHAR(20) | NULL | 학수번호 |
| `course_name` | VARCHAR(100) | NOT NULL | |
| `course_name_en` | VARCHAR(150) | NULL | 영문 과목명 |
| `credits` | DECIMAL(3,1) | NULL | |
| `remarks` | VARCHAR(100) | NULL | 비고 |
| `course_key` | VARCHAR(120) | NULL | 학년도를 넘어 같은 과목을 잇는 키. 학수번호가 있으면 `C:학수번호`, 없으면 `N:정규화한 과목명`(`server/services/curriculumKeys.js` `buildCourseKey`) |

인덱스: `idx_curriculum_courses_course_key (course_key)`, `idx_curriculum_courses_dept_track_year (department_id, track_id, min_admission_year)`.
앞으로 들을 과목은 입학 연도가 아니라 학과·세부전공의 **가장 최근 편성**에서 고른다(`curriculumService.resolveCourseListYear`, DECISIONS D-56).

### `department_lineage` — 학과 계보
개편으로 이름·소속이 바뀐 학과(+선택적으로 트랙)의 "이전 → 이후" 간선. 이름이 그대로 이어지는 학과는 같은 행이라 간선이 없다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `from_department_id` | INT | NULL, FK → `departments.id` CASCADE | NULL이면 신설 |
| `from_track_id` | INT | NULL, FK → `tracks.id` CASCADE | |
| `to_department_id` | INT | NULL, FK → `departments.id` CASCADE | NULL이면 폐지 |
| `to_track_id` | INT | NULL, FK → `tracks.id` CASCADE | |
| `relation` | ENUM | NOT NULL | `RENAME` 이름변경 / `REORG` 다른 학과·계열 전공으로 편입 / `MERGE` 통합 / `SPLIT` 분리 / `ABOLISH` 폐지 / `REPLACE` 대체 |
| `effective_year` | INT | NOT NULL | "이후" 구조가 처음 적용되는 입학학번 |
| `source` | ENUM | NOT NULL | `DOC` 책자·학칙 명시 / `NAME_MATCH` 전공명이 학과명과 같아 이은 것(추정 — 챗봇이 "추정"으로 안내) / `MANUAL` 사람이 확인 |
| `note` | VARCHAR(255) | NULL | |

인덱스: `idx_department_lineage_from (from_department_id, effective_year)`, `idx_department_lineage_to (to_department_id, effective_year)`.

### `course_lineage` — 과목 계보
`course_key` 자체가 달라진 과목 변경만 담는다(이름만 바뀐 과목은 키가 같아 `curriculum_changes`에 남는다).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `from_course_key` | VARCHAR(120) | NULL | NULL이면 신설 |
| `to_course_key` | VARCHAR(120) | NULL | NULL이면 폐지 |
| `from_name` | VARCHAR(100) | NULL | |
| `to_name` | VARCHAR(100) | NULL | |
| `department_id` | INT | NULL, FK → `departments.id` CASCADE | 변경이 일어난 학과(없으면 전체) |
| `relation` | ENUM | NOT NULL | `RENAME`(학수번호만 바뀜, 자동 감지) / `REPLACE` / `MERGE` / `SPLIT` / `ABOLISH` |
| `effective_year` | INT | NOT NULL | 처음 적용되는 입학학번 |
| `source` | ENUM | NOT NULL | `AUTO`(변경이력 생성 스크립트) / `MANUAL`(`db/seed/course_lineage.json`) |
| `note` | VARCHAR(255) | NULL | |

인덱스: `idx_course_lineage_from`, `idx_course_lineage_to`.

### `curriculum_changes` — 교육과정 변경 이력
학년도별 스냅샷(`curriculum_requirements`, `curriculum_courses`)을 인접 학번 구간끼리 비교해 만든 "무엇이 언제 바뀌었나" 기록(`server/scripts/generateCurriculumChanges.js`, 재실행하면 `AUTO` 행만 다시 만든다).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `subject_type` | ENUM | NOT NULL | `REQUIREMENT`(rule_key 또는 합산 키 `GRAD_TOTAL`·`MAJOR_TOTAL`·`LIBERAL_TOTAL`) / `COURSE`(course_key) / `DEPARTMENT`(학과 개편) |
| `subject_key` | VARCHAR(160) | NOT NULL | 예: `경영학과\|MAJOR_REQUIRED\|GENERAL`, `C:169041` |
| `display_name` | VARCHAR(150) | NULL | |
| `department_id` | INT | NULL, FK → `departments.id` CASCADE | 대상("이전" 쪽) 학과 |
| `track_id` | INT | NULL, FK → `tracks.id` CASCADE | |
| `successor_department_id` | INT | NULL, FK → `departments.id` SET NULL | 개편을 건너 이어진 변경일 때 "이후" 학과 |
| `successor_track_id` | INT | NULL, FK → `tracks.id` SET NULL | |
| `from_year` | INT | NULL | 변경 전 값이 마지막으로 적용된 학번. 신설(ADDED)이면 NULL |
| `to_year` | INT | NULL | 변경 후 값이 처음 적용된 학번. 폐지면 처음 없어진 학번 |
| `field` | VARCHAR(40) | NOT NULL | `required_credits` / `course_name` / `credits` / `category` / `grade` / `semester` / `course_code` / `existence` / `structure` |
| `change_type` | ENUM | NOT NULL | `CHANGED` / `ADDED` / `REMOVED` |
| `old_value` | VARCHAR(255) | NULL | |
| `new_value` | VARCHAR(255) | NULL | |
| `note` | VARCHAR(255) | NULL | |
| `source` | ENUM | NOT NULL | `AUTO` / `MANUAL` |

인덱스: `idx_curriculum_changes_subject (subject_type, subject_key)`, `idx_curriculum_changes_dept_year (department_id, to_year)`.

### `linked_majors` — 연계·복합전공
특정 학과 소속이 아니라 여러 학과가 공동 편성하는 부가 전공이라 `departments`와 FK가 없다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `name` | VARCHAR(100) | NOT NULL | |
| `program_group` | VARCHAR(50) | NULL | 일반 / 글로벌K-컬처사업단 / JST공유대학 / K-치유힐링융합인재양성사업단 |
| `required_credits` | DECIMAL(4,1) | NULL | 복수전공으로 이수할 때 필요 학점 |
| `minor_required_credits` | DECIMAL(4,1) | NULL | 연계·복합 부전공 학점(전 프로그램 공통 21) |
| `lead_professor` | VARCHAR(50) | NULL | 주관 교수 |
| `participating_departments` | VARCHAR(255) | NULL | 참여학과(자유 텍스트) |

### `linked_major_courses` — 연계·복합전공 과목

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `linked_major_id` | INT | NOT NULL, FK → `linked_majors.id` CASCADE | |
| `semester` | VARCHAR(5) | NULL | |
| `category` | VARCHAR(20) | NOT NULL | |
| `course_code` | VARCHAR(20) | NULL | |
| `course_name` | VARCHAR(100) | NOT NULL | |
| `credits` | DECIMAL(3,1) | NULL | |
| `offering_department` | VARCHAR(50) | NULL | 주관학부(과) |

### `micro_degrees` — 마이크로디그리전공

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `name` | VARCHAR(100) | NOT NULL | |
| `program_group` | VARCHAR(50) | NULL | 지방대학활성화사업단 / JST공유대학 / K-치유힐링융합인재양성사업단 / 글로벌K-컬처선도융합인재양성사업단 |
| `required_credits` | DECIMAL(4,1) | NULL | |
| `lead_professor` | VARCHAR(50) | NULL | |

### `micro_degree_courses` — 마이크로디그리 과목

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `micro_degree_id` | INT | NOT NULL, FK → `micro_degrees.id` CASCADE | |
| `semester` | VARCHAR(5) | NULL | |
| `category` | VARCHAR(20) | NOT NULL | |
| `course_code` | VARCHAR(20) | NULL | |
| `course_name` | VARCHAR(100) | NOT NULL | |
| `credits` | DECIMAL(3,1) | NULL | |
| `offering_department` | VARCHAR(50) | NULL | |

---

## 3. 학생

### `students` — 학생 계정
로그인은 Google OAuth와 이메일 인증코드다(비밀번호 로그인 폐지). 가입과 온보딩이 분리돼 있어 학적 관련 컬럼은 모두 NULL을 허용하고, `onboarding_completed_at`으로 온보딩 완료를 구분한다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE `uq_students_email` | |
| `password` | VARCHAR(255) | NULL | 레거시 비밀번호 계정 호환용. 신규 계정은 항상 NULL |
| `name` | VARCHAR(50) | NULL, UNIQUE `uq_students_name` | 닉네임. NULL이면 화면에 `user{id}`로 표시(`studentService.serializeStudent`). 대소문자 구분 없이 중복 금지 |
| `oauth_provider` | VARCHAR(20) | NULL | 예: `google` |
| `oauth_id` | VARCHAR(255) | NULL | provider 고유 ID(Google ID 토큰의 `sub`) |
| `role` | VARCHAR(20) | NOT NULL, DEFAULT `'student'` | `student` / `admin` |
| `department_id` | INT | NULL, FK → `departments.id` SET NULL | 소속 학과 |
| `track_id` | INT | NULL, FK → `tracks.id` SET NULL | 세부전공(광역 계열 등만) |
| `admission_year` | INT | NULL | 학번. **편입생은 "편입 연도 − 편입 학년 + 1"**(같은 학년이던 당초 입학자의 학번)을 저장한다 |
| `enrollment_type` | ENUM | NULL | `GENERAL` 일반 / `TRANSFER_ADMISSION` 편입 / `MAJOR_CHANGE` 전과 |
| `major_change_grade` | TINYINT | NULL | 전과생: 전과한 학년(1~4). 3·4학년 전과만 최소전공이 완화된다 |
| `major_change_year` | INT | NULL | 전과생: 전과 연도(교양 기준이 전과 시점으로 갈림) |
| `major_change_semester` | TINYINT | NULL | 전과생: 전과 학기(1 또는 2) |
| `major_change_recognition` | TINYINT(1) | NULL | 전과생: 전공학점 인정 신청 여부. NULL = 답하지 않음(신청 안 한 것으로 봄, D-77) |
| `transfer_grade` | TINYINT | NULL | 편입생: 편입 학년(2~4). 편입 연도 = `admission_year + transfer_grade − 1`. NULL인 편입생은 옛 방식 입력 → 엔진이 3학년 편입으로 가정하고 "추정" 표시 |
| `transfer_recognized_credits` | SMALLINT | NULL | 편입생: 인정받은 전적대학 학점. NULL이면 학교 표의 인정학점으로 가정 |
| `teaching_course` | TINYINT(1) | NULL | 교직과정: 1 = 이수 중, 0 = 이수 안 함(사범대 교직 포기 포함), **NULL = 답하지 않음**. 편입생·3학년 이상 전과생은 교직을 이수할 수 없어 NULL(`server/services/teachingCourse.js`) |
| `major_track_type` | VARCHAR(16) | NULL | 광역 계열전공 이수유형(시행규칙 제7조②): `DOUBLE_MAJOR` / `INTENSIVE` / `CONVERGENCE` / `UNDECIDED`. NULL = 아직 묻지 않음 |
| `second_department_id` | INT | NULL, FK → `departments.id` SET NULL | 제2전공(복수전공·부전공) 학과. 하나만 |
| `second_major_type` | VARCHAR(16) | NULL | `DOUBLE` 복수전공 / `MINOR` 부전공. 학과가 있는데 NULL이면 옛 행 → 복수전공으로 봄 |
| `career_counseling_count` | INT | NOT NULL, DEFAULT 0 | 자기계발심층상담 누적 참여 횟수 |
| `leave_semesters` | INT | NOT NULL, DEFAULT 0 | 누적 휴학 학기 수(학년 계산 보정). `leave_periods`를 입력하면 그 합계로 채운다 |
| `leave_periods` | JSON | NULL | 휴학 기간 `[{startYear, startSemester, semesters}]`. NULL = 아직 답하지 않음, `[]` = 휴학 없음 |
| `home_layout` | JSON | NULL | 홈 화면 편집 설정 `{tabs, showTabBar, menu?}`. NULL = 기본 배치(`server/services/homeLayout.js`) |
| `language` | VARCHAR(5) | NULL | 화면·챗봇 답변 언어 `ko` / `en`. NULL = 계정에 저장된 선택 없음(브라우저 값 사용) |
| `consented_at` | TIMESTAMP | NULL | 이용약관·개인정보 동의 시각 |
| `consent_version` | VARCHAR(20) | NULL | 동의한 약관 버전. `server/services/consent.js`의 `CURRENT_CONSENT_VERSION`과 같아야 동의로 인정 |
| `onboarding_completed_at` | TIMESTAMP | NULL | 온보딩 완료 시각 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

UNIQUE `uq_students_oauth (oauth_provider, oauth_id)` — NULL끼리는 서로 다른 값이라 OAuth 미연결 행이 여러 개여도 된다.

---

## 4. 과목·수강

### `course_offerings` — 학기별 개설 분반
원광대 공개 전공시간표에서 옮긴 "특정 학기에 실제로 개설된 분반". 2017-1학기부터 검색할 수 있다. 교양은 카탈로그가 없다(`student_courses`에 직접 입력).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `department_id` | INT | NOT NULL, FK → `departments.id` | |
| `track_id` | INT | NULL, FK → `tracks.id` | 트랙별로 갈리는 3·4학년 과목만 |
| `year` | INT | NOT NULL | 학년도 |
| `semester` | TINYINT | NOT NULL | **1 = 1학기, 2 = 여름 계절학기, 3 = 2학기, 4 = 겨울 계절학기** (학사력 시간순) |
| `grade` | TINYINT | NULL | 권장 학년 |
| `raw_category` | VARCHAR(10) | NULL | 원문 "구분" 코드(교필/기전/선전/계필/기초 등) 그대로 |
| `category` | ENUM | NULL | `전공필수`/`전공선택`/`교양필수`/`교양선택`/`일반선택` — `raw_category`의 정규화값(`server/services/categoryMap.js`, 일부는 추정 매핑) |
| `course_code` | VARCHAR(20) | NULL | 학수번호 |
| `course_name` | VARCHAR(100) | NOT NULL | |
| `section` | VARCHAR(10) | NULL | 분반 |
| `credits` | DECIMAL(3,1) | NULL | |
| `professor` | VARCHAR(50) | NULL | |
| `room` | VARCHAR(150) | NULL | 강의실 |
| `competency` | VARCHAR(50) | NULL | 역량 태그 원문 |
| `time_raw` | VARCHAR(50) | NULL | 원문 시간 표기(예: `월34화56`) |

UNIQUE `uq_course_offerings (year, semester, course_code, course_name, section, professor, time_raw)` — 같은 분반 번호에 교수·시간이 다른 실제 개설 건이 있어 교수·시간까지 자연키에 넣었다.

### `course_offering_schedules` — 개설 분반의 요일·교시
`time_raw`를 파싱한 값. 주 2회 이상이면 여러 행이고, 시간이 없는 과목은 행이 없다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `offering_id` | INT | NOT NULL, FK → `course_offerings.id` CASCADE | |
| `day` | VARCHAR(10) | NOT NULL | `월`~`금` |
| `period` | INT | NOT NULL | 교시 |

UNIQUE `uq_course_offering_schedules (offering_id, day, period)`.

### `student_courses` — 내 수강·성적
수강 기록과 성적을 한 행에 둔다. 전공은 카탈로그에서 골라 `course_id`가 채워지고 이름·학점·구분을 **선택 시점 값으로 복사**(스냅샷)한다. 교양·직접 입력은 `course_id`가 NULL이다. 학점 계산은 `course_id` 유무와 무관하게 이 테이블 값만으로 한다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `student_id` | INT | NOT NULL, FK → `students.id` CASCADE | |
| `course_id` | INT | NULL, FK → `course_offerings.id` SET NULL | 카탈로그 선택일 때만 |
| `name` | VARCHAR(100) | NOT NULL | 과목명 |
| `credits` | DECIMAL(2,1) | NOT NULL | |
| `category` | ENUM | NOT NULL | `전공필수`/`전공선택`/`교양필수`/`교양선택`/`일반선택` |
| `major_area` | ENUM(`기초`,`심화`,`응용`) | NULL | 광역 계열전공 과목의 원래 이수구분(시행규칙 제7조③). NULL = 모름(편성표에서 과목명으로 찾음) |
| `counted_major` | VARCHAR(16) | NULL | 다전공 학생이 이 과목을 어느 쪽으로 셀지 고친 값: `PRIMARY` 주전공 / `SECOND` 제2전공 / `GENERAL` 일반선택. **NULL = 자동**(`server/services/secondMajorCredits.js`) |
| `year` | INT | NOT NULL | 수강 학년도 |
| `semester` | TINYINT | NOT NULL | **1 = 1학기, 2 = 여름 계절학기, 3 = 2학기, 4 = 겨울 계절학기**. 재수강 판정이 "연도·학기 오름차순 마지막 = 최신 성적"으로 보므로 이 순서가 학사력과 같아야 한다 |
| `midterm` | DECIMAL(5,2) | NULL | 중간 |
| `final` | DECIMAL(5,2) | NULL | 기말 |
| `attendance_score` | DECIMAL(5,2) | NULL | 출석 |
| `assignment` | DECIMAL(5,2) | NULL | 과제 |
| `etc` | DECIMAL(5,2) | NULL | 기타 |
| `gpa` | DECIMAL(3,2) | NULL | 평점 |
| `letter_grade` | VARCHAR(5) | NULL | 등급(A+ 등) |

UNIQUE `uq_student_courses_name (student_id, name, year, semester)` — 같은 학기에 같은 과목명은 하나만(분반이 달라도). 인덱스 `idx_student_courses_course_id (course_id)`.

### `student_course_schedules` — 직접 입력 과목의 시간표
카탈로그와 연결되지 않은 과목도 시간표에 보이게 하는 선택 입력.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `student_course_id` | INT | NOT NULL, FK → `student_courses.id` CASCADE | |
| `day` | VARCHAR(10) | NOT NULL | `월`~`금` |
| `period` | INT | NOT NULL | 교시 |

UNIQUE `uq_student_course_schedules (student_course_id, day, period)`.

---

## 5. 졸업요건·규정 판단

### `curriculum_requirements` — 졸업 이수요건
학과 × 학번 구간 × 입학유형별 이수기준 한 줄. 2025학번 이하 일반 요건은 **최신(2026) 책자의 학번별 이수기준표**에 맞춰져 있다(아래 12절).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `department_id` | INT | NOT NULL, FK → `departments.id` | |
| `category` | VARCHAR(30) | NOT NULL | `전공필수`/`전공선택`/`전공`/`교양필수`/`교양선택`/`일반선택`/`졸업논문`/`졸업인증제`/`교직기본이수` |
| `required_credits` | DECIMAL(4,1) | NOT NULL | 기준 학점 |
| `description` | VARCHAR(255) | NULL | |
| `min_admission_year` | INT | NULL | 학번 하한(NULL = 없음) |
| `max_admission_year` | INT | NULL | 학번 상한(NULL = 없음) |
| `enrollment_type` | ENUM | NULL | `GENERAL`/`TRANSFER_ADMISSION`/`MAJOR_CHANGE`. **NULL = 입학유형 무관 공통** |
| `min_course_count` | INT | NULL | "지정 과목 중 최소 N개"(졸업인증제 등). NULL이면 미적용 |
| `rule_key` | VARCHAR(150) | NULL | 학년도를 넘어 같은 규정을 잇는 키 `학과명\|카테고리코드\|입학유형`(예: `경영학과\|MAJOR_REQUIRED\|GENERAL`). 재시딩해도 유지(`curriculumKeys.buildRuleKey`) |

인덱스 `idx_curriculum_requirements_rule_key (rule_key)`. 카테고리 코드: 전공필수 `MAJOR_REQUIRED`, 전공선택 `MAJOR_ELECTIVE`, 전공 `MAJOR`, 교양필수 `LIBERAL_REQUIRED`, 교양선택 `LIBERAL_ELECTIVE`, 일반선택 `GENERAL_ELECTIVE`, 졸업논문 `THESIS`, 졸업인증제 `CERTIFICATION`, 교직기본이수 `TEACHING_BASIC`.

### `curriculum_required_courses` — 요건별 지정 과목

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `requirement_id` | INT | NOT NULL, FK → `curriculum_requirements.id` CASCADE | |
| `course_name` | VARCHAR(100) | NOT NULL | 지정 과목명 |

### `regulation_versions` — 규정 판본
문서(`doc_code`) × 판본 한 건당 한 행. 레포에는 현행 원문만 있어 과거 판본은 본문 없이 날짜만(모르면 NULL) 둔다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `doc_code` | VARCHAR(40) | NOT NULL | `ACADEMIC_REGULATIONS`(학칙) / `ENFORCEMENT_RULES`(학칙시행규칙) / `CLASS_MANAGEMENT`(수업관리규정) |
| `title` | VARCHAR(150) | NOT NULL | |
| `version_label` | VARCHAR(40) | NOT NULL | 부칙 날짜 그대로(예: `2026.06.26.`) |
| `promulgated_on` | DATE | NULL | 공포일 |
| `effective_from` | DATE | NULL | 시행일(경과조치 판단 기준) |
| `effective_to` | DATE | NULL | 다음 판본 시행 전날. 현행이면 NULL |
| `supersedes_version_id` | INT | NULL, FK → `regulation_versions.id` SET NULL | 이 판본이 대체한 직전 판본 |
| `text_held` | TINYINT(1) | NOT NULL, DEFAULT 0 | 1 = 본문을 레포에 보유(현행 최종본만) |
| `source_file` | VARCHAR(255) | NULL | |
| `date_confidence` | ENUM | NOT NULL | `CONFIRMED` / `ESTIMATED` / `UNKNOWN` |
| `note` | VARCHAR(255) | NULL | |

UNIQUE `uq_regulation_versions (doc_code, version_label)`.

### `regulation_articles` — 조문 본문

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `version_id` | INT | NOT NULL, FK → `regulation_versions.id` CASCADE | |
| `article_key` | VARCHAR(60) | NOT NULL | 판본 안 고유 키: `제13조`, `부칙(2026.04.10.)제2조`, `별표4-3` |
| `article_no` | INT | NULL | 조 번호(별표는 NULL) |
| `section` | ENUM | NOT NULL | `BODY` 본문 / `ADDENDUM` 부칙 / `SCHEDULE` 별표 |
| `title` | VARCHAR(200) | NULL | |
| `chapter` | VARCHAR(100) | NULL | 소속 장(본문만) |
| `body` | MEDIUMTEXT | NOT NULL | |
| `amendment_markers` | JSON | NULL | `<개정 …>`/`<신설 …>` 표시 파싱 결과 `[{kind, dates}]` |
| `last_amended_on` | DATE | NULL | 표시 중 가장 늦은 날짜. NULL은 "개정 없음"이 아니라 "표시 없음" |
| `ord` | INT | NOT NULL | 원문 등장 순서 |

UNIQUE `uq_regulation_articles (version_id, article_key)`.

### `regulation_applicability` — 규칙 적용범위
"이 규칙이 누구에게, 언제부터 적용되나"를 조문과 분리해 둔 데이터. `curriculum_requirements`의 학번 범위가 "그 학번 책자에 적힌 값"이라면, 이 테이블은 "개정이 이미 입학한 학번에 소급되는지"다(D-25).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `rule_code` | VARCHAR(80) | NOT NULL, UNIQUE `uq_regulation_applicability_rule` | 규칙 코드 |
| `article_id` | INT | NULL, FK → `regulation_articles.id` SET NULL | 시드가 `article_ref`로 찾아 채움(못 찾으면 NULL + 경고) |
| `article_ref` | VARCHAR(120) | NOT NULL | `ENFORCEMENT_RULES:제13조` 형식 |
| `paragraph` | VARCHAR(20) | NULL | `①` 등. 조 전체면 NULL |
| `scope` | ENUM | NOT NULL | `COHORT_ONLY` 특정 학번만 / `ALL_ENROLLED` 시행일 이후 재학생 전원 / `TRANSITIONAL` 경과조치 |
| `applies_from` | DATE | NULL | 효력 발생일 |
| `min_admission_year` | INT | NULL | |
| `max_admission_year` | INT | NULL | |
| `enrollment_type` | ENUM | NULL | NULL이면 전체 |
| `condition_code` | VARCHAR(60) | NULL | 판단 함수(`resolveApplicableRules`)가 해석하는 조건 이름 |
| `condition_params` | JSON | NULL | 조건 인자 |
| `effect` | VARCHAR(255) | NOT NULL | 효과 요약(원문 인용 아님) |
| `confidence` | ENUM | NOT NULL | `CONFIRMED` / `ESTIMATED` / `UNKNOWN` |
| `critical` | TINYINT(1) | NOT NULL, DEFAULT 1 | 0이면 결과에 보여주되 전체 신뢰도 계산에서 뺀다 |
| `note` | VARCHAR(255) | NULL | |

### `regulation_relations` — 조문 사이 관계

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `from_article_id` | INT | NOT NULL, FK → `regulation_articles.id` CASCADE | |
| `relation` | ENUM | NOT NULL | `REFERS` 참조 / `DELEGATES_TO` 위임 / `OVERRIDES` 특칙 / `AMENDS` 개정 |
| `to_article_id` | INT | NULL, FK → `regulation_articles.id` CASCADE | |
| `to_ref` | VARCHAR(160) | NULL | 조문으로 못 잇는 대상(보유하지 않은 종전 부칙 등) |
| `source` | ENUM | NOT NULL | `PARSED` / `MANUAL` |
| `note` | VARCHAR(255) | NULL | |

인덱스: `idx_regulation_relations_from`, `idx_regulation_relations_to`.

### `course_equivalences` — 동일과목 지정
학칙시행규칙 제15조의 학교 지정 동일과목. 자동 추정(`course_lineage`)과 섞이지 않게 분리했다. **지정 목록 자료가 없어 지금은 비어 있고**, 학교 문서로 확인한 것만 사람이 넣는다(시드 스크립트가 건드리지 않음).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `department_id` | INT | NULL, FK → `departments.id` CASCADE | |
| `from_course_key` | VARCHAR(120) | NOT NULL | |
| `to_course_key` | VARCHAR(120) | NOT NULL | |
| `designated_year` | INT | NULL | 지정 학년도 |
| `basis_article_ref` | VARCHAR(120) | NOT NULL, DEFAULT `'ENFORCEMENT_RULES:제15조'` | 근거 조문 |
| `source` | ENUM | NOT NULL | `DOC` / `MANUAL` |
| `note` | VARCHAR(255) | NULL | |

인덱스: `idx_course_equivalences_from`, `idx_course_equivalences_to`.

### `course_category_overrides` — 이수구분 예외
학칙시행규칙 제13조④(이수구분이 바뀐 과목은 수강신청 당시의 구분을 따름) 중 학과가 개별 공지한 예외만. **지금은 비어 있고** 자동 생성하지 않는다. 기본 판단은 `curriculum_changes`의 category 변경 + 수강 학기로 한다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `department_id` | INT | NULL, FK → `departments.id` CASCADE | |
| `course_key` | VARCHAR(120) | NOT NULL | |
| `academic_year` | INT | NOT NULL | |
| `semester` | TINYINT | NULL | NULL이면 그 학년도 전체 |
| `category` | VARCHAR(30) | NOT NULL | 적용할 이수구분 |
| `basis_article_ref` | VARCHAR(120) | NOT NULL, DEFAULT `'ENFORCEMENT_RULES:제13조④'` | |
| `source` | ENUM | NOT NULL | `DOC` / `MANUAL` |
| `note` | VARCHAR(255) | NULL | |

인덱스 `idx_course_category_overrides_course (course_key, academic_year)`.

---

## 6. 챗봇·RAG

### `regulation_documents` — 검색용 규정 문서
정리 문서(`CURATED`)를 주 소스로, 학칙·시행규칙 원문(`VERBATIM`)을 보조 소스로 함께 임베딩한다. 재시딩(`--force`)마다 통째로 지우고 다시 만든다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `title` | VARCHAR(255) | NOT NULL | |
| `category` | VARCHAR(30) | NULL | 정리 문서는 `db/regulations/` 하위 폴더명(교육과정, 교직, 등록금, 수강신청, 전공선택, 졸업, 출석성적, 학적변동), 원문은 학칙 / 학칙시행규칙 / 수업관리규정 |
| `source_type` | ENUM | NOT NULL | `CURATED` 정리 문서 / `VERBATIM` 원문 |
| `source_url` | VARCHAR(500) | NULL | |
| `effective_date` | DATE | NULL | |
| `book_year` | INT | NULL | 교육과정 책자 학년도. 현행 규정 문서는 NULL. 검색이 질문의 학번·학년도에 맞는 책자만 고르는 데 쓴다 |

인덱스 `idx_regulation_documents_book_year (book_year)`.

### `regulation_chunks` — RAG 청크
정리 문서는 `###` 소제목 단위, 원문은 `제N조` 단위로 코드에서 결정적으로 나눈다. 벡터는 JSON으로 저장하고 서버(Node.js)에서 코사인 유사도를 계산한다(외부 벡터 DB 없음).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `document_id` | INT | NOT NULL, FK → `regulation_documents.id` CASCADE | |
| `chunk_index` | INT | NOT NULL | 문서 안 순서 |
| `content` | TEXT | NOT NULL | |
| `embedding` | JSON | NULL | 임베딩 벡터(Voyage) |

### `chat_conversations` — 챗봇 대화방

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `student_id` | INT | NOT NULL, FK → `students.id` CASCADE | |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |
| `last_active_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

### `chat_messages` — 챗봇 메시지

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `conversation_id` | INT | NOT NULL, FK → `chat_conversations.id` CASCADE | |
| `role` | VARCHAR(20) | NOT NULL | `user` / `assistant` |
| `content` | TEXT | NULL | |
| `cited_chunk_ids` | JSON | NULL | 근거로 쓴 `regulation_chunks.id` 배열(출처 표시용, FK 아님 — 재시딩 뒤에는 옛 id일 수 있다) |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

---

## 7. 진로

고정 질문의 답을 대화 앞부분으로 흡수하고 이어서 자유 대화를 붙이는 단일 트랜스크립트 구조다. 고정 질문은 프론트(`CareerExploration.jsx`)에 있어 테이블이 없다.

### `career_sessions` — 진로 상담

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `student_id` | INT | NOT NULL, FK → `students.id` CASCADE | |
| `status` | ENUM | NOT NULL, DEFAULT `'IN_PROGRESS'` | `IN_PROGRESS` 대화 중 → `CANDIDATES_READY` 후보 제시 → `CONFIRMED` 진로 확정·로드맵 생성 |
| `confirmed_career` | VARCHAR(100) | NULL | 확정한 진로명(후보에서 복사) |
| `candidate_requests` | INT | NOT NULL, DEFAULT 0 | 이 상담에서 "추천받기"를 쓴 횟수(상한은 `careerService.js`) |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |
| `updated_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE | |

### `career_messages` — 상담 메시지

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `session_id` | INT | NOT NULL, FK → `career_sessions.id` CASCADE | |
| `role` | VARCHAR(20) | NOT NULL | `user` / `assistant` |
| `content` | TEXT | NOT NULL | |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

### `career_candidates` — 진로 후보

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `session_id` | INT | NOT NULL, FK → `career_sessions.id` CASCADE | |
| `career_name` | VARCHAR(100) | NOT NULL | |
| `reasoning` | TEXT | NOT NULL | 추천 이유 |
| `sort_order` | INT | NOT NULL, DEFAULT 0 | 제시 순서(적합한 순) |

### `career_roadmap_items` — 과목 로드맵
확정한 진로에 맞춘, 아직 듣지 않은 과목 추천. `course_name`은 서버가 `curriculum_courses`에 실제로 있는 값인지 확인한 것만 저장한다(지어낸 과목명 차단).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `session_id` | INT | NOT NULL, FK → `career_sessions.id` CASCADE | |
| `grade` | TINYINT | NOT NULL | 편성표의 학년 |
| `semester` | TINYINT | NOT NULL | 편성표의 학기 |
| `course_name` | VARCHAR(100) | NOT NULL | |
| `reason` | TEXT | NULL | |
| `sort_order` | INT | NOT NULL, DEFAULT 0 | |

---

## 8. 커뮤니티

스터디·프로젝트 모집 게시판(관리자 승인제). 닉네임만 공개하고, 매칭되면 실제 이메일 대신 프록시 주소를 서로 공개한다(1:1 채팅 없음).

### `community_posts` — 모집 글

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `author_id` | INT | NOT NULL, FK → `students.id` CASCADE | |
| `title` | VARCHAR(100) | NOT NULL | |
| `body` | TEXT | NOT NULL | |
| `category` | VARCHAR(20) | NOT NULL, DEFAULT `'study'` | `study` / `project` |
| `capacity` | INT | NULL | 모집 인원(표시용, 자동 마감 없음) |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT `'pending'` | `pending` / `approved` / `rejected` |
| `closed_at` | DATETIME | NULL | NULL = 모집 중, 값 = 글쓴이가 마감 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |
| `decided_at` | DATETIME | NULL | 관리자 승인·반려 시각 |
| `reject_reason` | TEXT | NULL | 반려 사유(선택). 승인 시 NULL |
| `recruit_end_date` | DATE | NULL | 모집 마감일(그날까지 모집). NULL = 글쓴이가 마감할 때까지. 작성·수정 시 오늘부터 1년 이내만 |

인덱스 `idx_community_posts_status (status)`.

### `community_applications` — 참여 신청
신청 메시지는 글쓴이만 볼 수 있다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `post_id` | INT | NOT NULL, FK → `community_posts.id` CASCADE | |
| `applicant_id` | INT | NOT NULL, FK → `students.id` CASCADE | |
| `message` | TEXT | NOT NULL | |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT `'pending'` | `pending` / `accepted` / `rejected` |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |
| `decided_at` | DATETIME | NULL | |
| `reject_reason` | TEXT | NULL | 거부 메시지(선택). 수락 시 항상 NULL |

### `community_email_proxies` — 매칭 연락용 프록시 이메일
신청을 수락하면 신청자 몫·글쓴이 몫으로 한 쌍(2행)이 생긴다. `owner_id`는 그 프록시로 온 메일을 실제로 받을 사람이다. 인바운드 웹훅(`server/routes/emailRelay.js`)이 이 매핑으로 실제 수신자를 찾는다. "신청당 2행"은 DB 제약이 아니라 수락 트랜잭션이 지킨다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `application_id` | INT | NOT NULL, FK → `community_applications.id` CASCADE | |
| `owner_id` | INT | NOT NULL, FK → `students.id` CASCADE | 실제 수신자 |
| `proxy_email` | VARCHAR(255) | NOT NULL, UNIQUE `uq_community_email_proxies_email` | 무작위 토큰 주소 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

### `community_reports` — 신고
글 또는 신청 메시지 신고. `target_type`으로 대상을 구분하는 다형 참조라 `target_id`에는 FK가 없다(검증은 `communityService.createReport`).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `reporter_id` | INT | NOT NULL, FK → `students.id` CASCADE | 신고자 |
| `target_type` | VARCHAR(20) | NOT NULL | `post` / `application` |
| `target_id` | INT | NOT NULL | 대상 id(FK 없음) |
| `reported_student_id` | INT | NULL, FK → `students.id` SET NULL | 신고 시점 스냅샷: 글이면 작성자, 신청이면 신청자 |
| `target_title` | VARCHAR(50) | NULL | 스냅샷: 글 제목 |
| `target_body` | TEXT | NULL | 스냅샷: 글 본문 또는 신청 메시지 |
| `reason` | TEXT | NOT NULL | |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT `'pending'` | `pending` / `resolved` |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |
| `resolved_at` | DATETIME | NULL | |
| `resolution_note` | TEXT | NULL | 처리 안내(신고자 본인에게만 보임) |
| `resolution_seen_at` | DATETIME | NULL | 신고자가 결과를 확인한 시각. `resolved`인데 NULL이면 "읽지 않은 결과" |

인덱스 `idx_community_reports_status (status)`.

### `student_sanctions` — 사용자 제재
신고에서 이어지거나 관리자가 직접 내리는 계정 단위 정지. 이력을 남기려고 별도 테이블로 둔다. 지금 유효한 제재는 `lifted_at`이 비어 있고 `ends_at`이 지나지 않은 것 중 가장 최근 것이다(`sanctionService.js`).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `student_id` | INT | NOT NULL, FK → `students.id` CASCADE | 제재 대상 |
| `reason` | TEXT | NOT NULL | |
| `scope` | VARCHAR(20) | NOT NULL | `post_apply` 글쓰기·신청만 금지 / `full` 커뮤니티 진입 차단 |
| `starts_at` | DATETIME | NOT NULL | |
| `ends_at` | DATETIME | NULL | NULL = 영구정지 |
| `lifted_at` | DATETIME | NULL | 관리자 조기 해제 시각 |
| `created_by` | INT | NOT NULL, FK → `students.id` (ON DELETE 미지정) | 제재한 관리자. 제재를 건 적 있는 관리자 계정은 이 FK 때문에 그대로 삭제되지 않는다 |
| `report_id` | INT | NULL, FK → `community_reports.id` SET NULL | 근거 신고 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

---

## 9. 문의·관리

### `inquiries` — 문의하기
버그·문제 제보용 범용 채널. 첨부파일 없이 텍스트만 받는다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `student_id` | INT | NOT NULL, FK → `students.id` CASCADE | |
| `title` | VARCHAR(50) | NOT NULL | |
| `content` | TEXT | NOT NULL | |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT `'open'` | `open` / `resolved` |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |
| `resolved_at` | DATETIME | NULL | |
| `resolution_note` | TEXT | NULL | 관리자 답변(문의자 본인에게만 보임). NULL = 답변 없이 처리 |

### `student_activity` — 계정별 최근 활동
관리자 대시보드의 "현재 접속자" 계산용. 요청마다 `server/middleware/activityTracker.js`가 갱신하고, 최근 N분 안에 값이 있는 계정 수를 센다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `student_id` | INT | PK, FK → `students.id` CASCADE | 계정당 한 행 |
| `last_seen_at` | DATETIME | NOT NULL | 마지막 요청 시각 |

---

## 10. 로그인·세션

### `sessions` — 세션 저장소
`express-mysql-session` 기본 스키마 그대로. 자동 생성을 끄고(`createDatabaseTable: false`) 여기서 관리한다. 서버 재배포 때 전원 로그아웃되지 않게 세션을 DB에 둔다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `session_id` | VARCHAR(128) `utf8mb4_bin` | PK | |
| `expires` | INT(11) UNSIGNED | NOT NULL | 만료 시각(Unix 초) |
| `data` | MEDIUMTEXT `utf8mb4_bin` | NULL | 세션 데이터 |

### `email_login_tokens` — 이메일 인증코드
Google OAuth와 함께 쓰는 두 번째 로그인 수단. 도메인 제한이 없다. 코드는 평문 없이 SHA-256 해시로만 저장한다(`server/services/emailAuthService.js`).

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `email` | VARCHAR(255) | NOT NULL | |
| `code_hash` | VARCHAR(64) | NOT NULL | SHA-256(코드) |
| `purpose` | VARCHAR(20) | NOT NULL, DEFAULT `'login'` | 용도. 예: `login`, `delete_reauth`(계정 삭제 재인증) — 용도가 다른 코드끼리 섞이지 않게 한다 |
| `attempts` | INT | NOT NULL, DEFAULT 0 | 대입 시도 횟수(상한 있음) |
| `expires_at` | DATETIME | NOT NULL | |
| `consumed_at` | DATETIME | NULL | 사용한 시각(재사용 방지) |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

인덱스 `idx_email_login_tokens_email (email)`.

---

## 11. 기타

### `pdf_import_logs` — PDF 가져오기 사용 로그
성적표 PDF 파싱(Claude API 호출)마다 한 행. 학기당 5회 한도 판정에 쓴다.

| 컬럼 | 타입 | 제약/기본값 | 설명 |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `student_id` | INT | NOT NULL, FK → `students.id` CASCADE | |
| `period` | VARCHAR(10) | NOT NULL | `YYYY-1` / `YYYY-2`(3~8월 = 1학기, 9~12월 = 2학기, 1~2월 = 전년도 2학기). `courseService.getCurrentAcademicPeriod()`와 같은 형식. **`student_courses.semester`의 4단계 코드와 다른 체계**다 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | |

---

## 12. 데이터 출처와 갱신

### 테이블별 출처

| 테이블 | 시드 명령(`server` 워크스페이스) | 원본 |
|---|---|---|
| `departments`, `tracks` | `seed:reference-data` | `db/seed/departments.json`(학과 126개 + 트랙). `schema.sql` 끝의 기본 INSERT 2학과·2트랙 |
| `curriculum_requirements`, `curriculum_required_courses` | `seed:reference-data` | `db/seed/curriculum_requirements.json`. 2025학번 이하 일반 요건은 `db/curriculum/_source/2026_학번별_이수기준.json`(2026 책자 학번별 표)에서 `node scripts/audit/applyLatestBookletCohortTables.js --apply`로 맞춘다. **시드를 손으로 고치거나 옛 책자 값으로 "되돌리지" 않는다** |
| `curriculum_courses` | `seed:curriculum` | `db/curriculum/*.md`(컴퓨터·소프트웨어공학과, 공학3계열 두 전공) |
| `curriculum_courses` | `seed:curriculum-2017` ~ `seed:curriculum-2026` | `db/curriculum/_source/YYYY_학과별_전공과목_원본.json`(학년도별 교육과정 책자의 학과별 전공과목 표) |
| `linked_majors`, `linked_major_courses`, `micro_degrees`, `micro_degree_courses` | `seed:linked-majors` | `db/seed/linked_majors.json`, `db/seed/micro_degrees.json` |
| `department_lineage`, `course_lineage`(MANUAL) | `seed:lineage` | `db/seed/department_lineage.json`, `db/seed/course_lineage.json` |
| `curriculum_changes`, `course_lineage`(AUTO) | `generate:curriculum-changes` | DB의 학년도별 스냅샷을 비교해 생성 |
| `course_offerings`, `course_offering_schedules` | `seed:course-offerings` | `db/curriculum/_source/전공시간표_2017-2026.json`, `전공시간표_2026-2_전학과.json`(사람이 공개 조회 화면을 직접 조회·저장한 것, 2026-10-13) |
| `regulation_documents`, `regulation_chunks` | `seed:regulations -- --force` | `db/regulations/**/*.md`(정리 문서. `교육과정/`에 2017~2026 책자 정리본 포함) + `db/regulations/_source/*_전문.txt`(학칙·학칙시행규칙·수업관리규정 원문). 임베딩은 Voyage |
| `regulation_versions`, `regulation_articles`, `regulation_relations`, `regulation_applicability` | `seed:regulation-articles` | `db/regulations/_source/*.txt` + `db/regulation-engine/applicability.json` |
| `course_equivalences`, `course_category_overrides` | 없음 | 학교 문서로 확인한 것만 사람이 넣는다. 지금은 비어 있음 |
| `students`, `student_courses` | `seed`(`seed.js` 전체) | `db/seed/students.json`, `student_courses.json` — **로컬·CI용 가짜 계정. 운영 금지** |
| 그 밖의 사용자 테이블 | 없음 | 서비스 사용 중 앱이 쓴다 |

`db/regulation-engine/schedule1_colleges.json`, `schedule4_credits.json`(학칙 별표 1·4)은 DB에 넣지 않고 서비스가 파일을 직접 읽는다.

### 운영 DB 갱신

- **스키마**: 백엔드 배포 때 Railway Pre-Deploy Command가 `node db/migrate.js`를 실행한다(멱등).
- **기준 데이터(재시딩)**: `main`에 `db/regulations/**`, `db/curriculum/**`, `db/seed/curriculum_requirements.json`, `linked_majors.json`, `micro_degrees.json`, `department_lineage.json`, `course_lineage.json` 변경이 push되면 `.github/workflows/db-reseed.yml`이 시작된다. Actions 탭에서 `db-reseed` 환경을 **승인**해야 진행되고, 이 환경은 `main` 브랜치만 허용한다. 승인되면 Railway Cron Job `reseed-SAFE-ONLY-no-seed-js`가 `migrate.js` → 위 시드 명령들 → `seed:regulations -- --force` → `seed:regulation-articles` 순서로 돈다. 단계와 완료 문구는 `docs/deployment.md` 참고.
- 반영 시점은 `develop` 머지가 아니라 **`main` 반영**이다.
- **운영 서버에서 `seed` 명령을 직접 실행하지 않는다.** 크론 Start Command에 `npm run seed --workspace=server`(`seed.js` 전체)를 넣으면 가짜 학생 계정이 운영 DB에 들어간다.
- `--force`는 규정 문서 **전체를 다시 임베딩**한다(Voyage 비용·시간, 실행 중 일부 문서가 잠깐 검색에서 빠짐).
- `db/` 아래 새 경로에 파일을 추가하면 `db-reseed.yml`의 `paths:` 필터에 걸리는지 확인한다(PR의 `DB Reseed Guard`가 경고).
- 시간표·교육과정조회·규정 개정·새 책자는 학기마다 **사람이** 다시 확인해 파일로 저장한다. 학교 사이트에 자동으로 접근하는 코드는 만들거나 실행하지 않는다(교육혁신과 답변 C-4). 절차는 `docs/data-maintenance.md`.

---

## 13. 폐기된 테이블

`db/migrate.js`에는 `DROP TABLE`이 없다. 예전 DB에 아래 테이블이 남아 있어도 자동으로 지워지지 않는다.

**v3.5에서 폐기** (인트라넷 전 영역 → 학사 도우미로 범위 축소, `schema.sql` 머리 주석)
- `colleges` — 단과대학 마스터
- `professors` — 교수 정보
- `templates` — 템플릿
- `course_offerings`(v3.5판) — 옛 개설강좌. 지금의 같은 이름 테이블은 2026-08-15에 새로 정의한 것(4절)
- `leave_requests` — 휴학 신청
- `withdrawal_requests` — 자퇴 신청
- `refund_requests` — 환불 신청
- `tuition_*` — 등록금 관련 테이블들
- `attendance_records` — 출결
- `official_leave_requests` — 공결 신청
- `course_evaluations` — 수업평가
- `completed_course_items` — 이수 과목 항목
- `home_shortcuts` — 홈 바로가기
- `shortcut_catalog` — 바로가기 목록
- `academic_calendar` — 학사일정
- `notices` — 공지사항
- `grades` — 성적. `student_courses`에 병합

**v4.0 이후 폐기**
- `courses` — 학기 구분 없는 단일 스냅샷 카탈로그. 2026-08-15 `course_offerings`로 교체
- `course_schedules` — `courses`의 요일·교시. 2026-08-15 `course_offering_schedules`로 교체
