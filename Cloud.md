# 📚 직무별 작업 프로세스 문서(배포 인프라 구축)

## 📌 1. 개요 및 목적

본 문서는 **Vercel(프론트엔드) ↔ Railway(백엔드) ↔ Railway MySQL(DB)** 구조로 서비스 전체를 배포하고, 그 과정에서 실제로 발생했던 오류와 오판 과정까지 포함해 정리한 문서입니다.

원래는 Vercel(프론트엔드) + Aiven(클라우드 MySQL DB) 구조로 1차 배포를 마쳤으나, 백엔드(Express)를 Railway에 올리는 2차 작업 과정에서 다수의 이슈가 발생했고, 그 해결 과정에서 **DB를 Aiven에서 Railway MySQL로 이전**하는 등 원래 계획에 없던 큰 구조 변경이 있었습니다. 이 문서는 최종적으로 확정된 배포 구조를 기준으로, 지금 이 문서만 보고 처음부터 다시 배포하더라도 동일한 결과에 도달할 수 있도록 순서대로 작성되었습니다.

---

## 👤 2. 기본 정보

- **작성자:** 배포 담당자
- **대상 서비스:** Web Client (Vite/React on Vercel), Express Backend (Railway 상시 구동), MySQL Database
- **최종 인프라 스택:**
  - **Frontend & Edge Hosting:** Vercel (Global Edge Network, Auto SSL)
  - **Backend Hosting:** Railway (Node/Express, 상시 구동 서비스, `main` 브랜치 추적 자동배포)
  - **Database Infrastructure:** Railway MySQL 플러그인 (백엔드와 동일 프로젝트 내부에 위치, 내부 네트워크 연결로 SSL 미사용)
  - **CI/CD & Version Control:** GitHub Repository (`develop` & `main` 브랜치 전략), 프론트엔드는 GitHub Actions + Vercel CLI 기반 자동 배포, 백엔드(Railway)는 GitHub 연동을 통한 자동 배포
  - **Security & Env Management:** Vercel Environment Variables, Railway Variables (프로젝트 간 자동 참조 변수는 사용하지 않고 값을 직접 복사해 각 서비스 Variables에 수동 입력하는 방식 채택)

> ⚠️ 과거에 사용했던 **Aiven for MySQL은 더 이상 사용하지 않습니다.** 아래 3장 아키텍처와 4장 구축 프로세스는 현재 기준(Railway 통합)으로 작성되어 있으며, Aiven 관련 이력은 6장 "설계 변경 이력"에서 별도로 다룹니다.

---

## 🏗️ 3. 전체 시스템 배포 아키텍처 (최종)

```text
[사용자 브라우저 (Client)]
       │
       │ (1) HTTPS (443) / Global Edge CDN (Auto SSL)
       ▼
[Vercel Cloud Platform]
   ├── [Vite/React Static Web App (client/)]
   │       │
   │       └── (2) Static Assets Serving (index.html)
   │
   └── (3) /api/* 요청 → 프록시(rewrite) → Railway 백엔드로 전달
                   ▼
      [Railway Project]
        ├── [Express Backend Service (프로젝트 루트 기준 배포)]
        │       │
        │       └── (4) mysql2 커넥션 (내부 네트워크, SSL 미사용)
        │               ▼
        └── [MySQL Plugin (동일 Railway 프로젝트 내부)]
```

---

## 🔄 4. 단계별 구축 작업 프로세스

### Phase 1. 프론트엔드(Vercel) 배포 및 CI/CD 구성
- **작업 내용**: Vite/React 클라이언트를 Vercel에 배포하고 GitHub Actions 기반 PR Preview 체계 구축.
- **진행 과정**:
  1. Vercel 프로젝트 생성 시 Root Directory를 `client`로 지정, Production Branch를 기본 브랜치로 세팅.
  2. Vercel `Settings → Git`에서 저장소 직접 연결(Direct Git Connection)을 해제(Disconnect).
  3. `npx vercel link` 실행 후 `.vercel/project.json`의 `orgId`, `projectId` 확인, GitHub Actions Secrets(`VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`)에 등록.
  4. `client/vercel.json`에 SPA 404 방지용 rewrite 설정: `{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }`
  5. PR → GitHub Actions(`.github/workflows/vercel-deploy.yml`) 자동 트리거 → Preview URL 생성 → 검수 → merge.
- **결과**: 프론트엔드는 `develop`/`main` 머지 시 자동으로 배포되는 구조 확립. (사이트: `https://wku-six.vercel.app`)

### Phase 2. Railway 백엔드 서비스 생성 및 배포
- **작업 내용**: Express 백엔드를 Railway에 상시 구동 서비스로 배포.
- **진행 과정**:
  1. https://railway.app 에서 GitHub 계정으로 로그인, 대상 레포(`ONE-Student-WKU/web`) 접근 권한 허용.
  2. `New Project → Deploy from GitHub repo`로 해당 레포 연결.
  3. **Root Directory는 별도로 지정하지 않고 비워둡니다.** `db` 폴더가 `server` 하위가 아니라 프로젝트 루트에 위치한 구조이기 때문에, Root Directory를 `server`로 지정하면 `db/schema.sql` 및 루트 기준 경로를 참조하는 마이그레이션/시드 스크립트가 정상 동작하지 않습니다. Railway `Settings → Source`에서 Root Directory 값이 비어 있으면(=`Add Root Directory` 버튼만 있고 값이 채워지지 않은 상태) 저장소 루트 기준으로 빌드/배포되는 것이 맞는 상태입니다.
  4. `Settings → Source → Branch connected to production`에서 `main`을 지정하고 `Auto deploys when pushed to GitHub`를 활성화합니다. 이렇게 해두면 `main`에 push될 때마다 Railway가 자동으로 재빌드·재배포합니다.
  5. Start Command는 자동 인식되면 그대로 두고, 안 잡히면 `npm start`로 지정.
  6. 서버가 Railway가 주입하는 포트 환경변수를 읽도록 코드가 사전 수정되어 있어야 함(`process.env.PORT` 기반 리슨).
- **결과**: Railway가 `main` 브랜치 변경을 감지해 자동 빌드·배포하는 백엔드 서비스 확보.

### Phase 3. DB를 Railway MySQL로 구성 (Aiven → Railway 이전)
- **작업 내용**: 기존 Aiven MySQL 대신 Railway MySQL 플러그인을 신설하고 스키마/데이터를 이전.
- **진행 과정**:
  1. Railway 프로젝트 화면에서 `+ New → Database → MySQL` 추가 (백엔드와 동일 프로젝트 내부).
  2. MySQL 서비스의 `Variables` 탭에서 접속 정보(Host, Port, User, Password, Database Name) 확인 — **자동 참조 변수는 사용하지 않고, 값을 그대로 복사하여** 백엔드 서비스의 `Variables`에 `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSL` 형태로 직접 입력.
  3. `DB_SSL`은 `false`로 설정합니다. 같은 Railway 프로젝트 내부의 서비스 간 연결이라 별도의 CA 인증서 검증 없이도 안전하게 연결되며, `server/db.js`의 커넥션 설정도 이를 그대로 반영합니다.
```js
     ssl: process.env.DB_SSL === 'true' ? { ca: process.env.DB_CA, rejectUnauthorized: true } : undefined
```
     `DB_SSL=false`이므로 `ssl: undefined`로 연결되며, Aiven 때 쓰던 CA 인증서 기반 검증 로직(`DB_CA`)은 코드에 남아 있지만 현재는 사용되지 않는 분기입니다. 이후 다른 클라우드 DB로 다시 옮기게 되면 `DB_SSL=true`와 `DB_CA` 값만 채워 넣으면 재사용할 수 있도록 그대로 남겨둔 것입니다.
  4. Railway MySQL 대시보드의 `Console` 탭(`mysql` CLI)에서 `db/schema.sql`의 DDL을 실행해 12개 테이블(`departments`, `tracks`, `students`, `course_offerings`, `student_courses`, `curriculum_requirements`, `regulation_documents` 등) 생성.
  5. `SHOW TABLES;`로 스키마 생성 검증.
- **결과**: DB가 Railway 내부로 통합되어 백엔드-DB 간 지연시간 감소 및 관리 포인트 단순화.

### Phase 4. 시드 데이터 적재 (4종, 순서 중요)
- **작업 내용**: 스키마만으로는 애플리케이션이 정상 동작하지 않으므로 4종 시드 스크립트를 정해진 순서로 실행.
- **실행 순서 (의존성 있음, 반드시 이 순서로)**:
  1. `npm run seed:course-offerings --workspace=server` — 학기별 개설과목 적재 (사전에 `departments` 마스터 데이터 필요)
  2. `npm run seed --workspace=server` — 학생/학과/수강내역 적재 (개설과목 참조 필수)
  3. `npm run seed:curriculum --workspace=server` — 졸업요건 판정 기준 데이터 적재
  4. `npm run seed:regulations --workspace=server` — 학칙 RAG 임베딩 데이터 적재
- **검증**: `UNION ALL` + `COUNT(*)` 쿼리로 핵심 테이블 데이터 건수가 0이 아님을 확인. (2017년 1학기~2026년, 약 9년 치 개설과목 데이터 정상 적재 확인) 4종 스크립트 모두 반영된 상태를 유지하는 것이 이후 400/500 에러 재발을 막는 데 가장 중요합니다.
- **반영 특성**: 스키마/시드 변경은 백엔드 재배포 없이 즉시 조회에 반영됨 (DB는 실시간 쿼리 방식이므로).

### Phase 5. 프론트-백엔드 연동 (프록시, CORS, 세션)
- **작업 내용**: 서로 다른 도메인(Vercel ↔ Railway) 간 API 통신 및 로그인 세션 유지 설정.
- **진행 과정**:
  1. Vercel이 `/api/*` 요청을 Railway 백엔드로 그대로 전달하도록 프록시(rewrite) 설정.
  2. 백엔드 CORS 설정에 자격증명(Credentials) 허용 추가, 세션 쿠키를 배포 환경(`secure`, `sameSite` 등)에 맞게 조정.
  3. Railway 백엔드 `Variables`에 `CLIENT_ORIGIN` 등록. 값은 따옴표(`"`, `'`)와 끝 슬래시(`/`)를 제거하고 `https://` 프로토콜을 포함한 `https://wku-six.vercel.app` 형태로 등록.
- **결과**: 실사용 테스트에서 401/409/500 등 실제 서버 응답 상태코드가 정상적으로 브라우저 콘솔에 표시됨 → CORS/세션 문제 해결 확인. (CORS가 막혀 있었다면 상태코드 자체가 안 뜨고 "CORS 에러"만 떴을 것)

### Phase 6. 한글 인코딩 정규화 (utf8mb4)
- **작업 내용**: 회원가입 시 한글 이름 등이 DB에 깨진 문자로 저장되는 문제 해결.
- **원인**: 서버가 DB에 접속할 때 utf8mb4 문자셋 지정이 빠져 있었음 + 콘솔 입력 시 문자셋 불일치로 UTF-8 바이트가 Latin-1으로 잘못 해석되어 `ì»´í“¨í„°...` 형태의 오염 데이터가 적재됨.
- **해결 절차**:
  1. 데이터베이스 및 전체 테이블 문자셋을 `utf8mb4 COLLATE utf8mb4_unicode_ci`로 일괄 변환.
```sql
     ALTER DATABASE wku_ai_chat CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
     ALTER TABLE students CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
     -- 이하 전체 테이블에 동일하게 반복
```
  2. `FOREIGN_KEY_CHECKS = 0`으로 외래키 제약 해제 후, 이미 깨진 채로 저장된 더미 데이터는 복구가 불가능하므로 `TRUNCATE`.
  3. 기본 학과(`id: 1` 컴퓨터·소프트웨어공학과, `id: 2` 공학3계열) 등 마스터 데이터를 UTF-8로 재삽입.
  4. 백엔드 DB 커넥션 풀 설정(`server/db.js`)에 `charset: 'utf8mb4'` 명시.
  5. Phase 4의 4종 시드 스크립트 재실행.
- **참고**: Railway 웹 콘솔 자체가 한글 렌더링을 지원하지 않아 콘솔 화면에는 `?`로만 보일 수 있음. 이 경우 `LENGTH()`/`CHAR_LENGTH()` 바이트 수 비교나 공개 API(`/api/onboarding/departments`) 응답으로 실제 저장 상태를 판별.
- **결과**: 회원가입 한글 이름이 정상 저장/조회됨을 확인. 정규화 작업 당시 오염된 채로 남아 있던 테스트 계정들은 이후 정리되어 현재는 남아 있지 않습니다.

### Phase 7. 최종 배포 검증
1. Railway 백엔드 `CLIENT_ORIGIN` 등록 및 재배포 대기.
2. `https://wku-six.vercel.app` 접속 → 로그아웃 → 재로그인 (세션 캐시 갱신 목적, Phase 8 참고).
3. 브라우저 개발자 도구(F12) Network 탭에서 `/api/my-courses/summary`, `/api/graduation/status`가 `200 OK`로 응답하는지 확인.
4. 온보딩 드롭다운, 학과 정보, 학칙 챗봇 응답 텍스트의 한글이 정상 표기되는지 확인.

---

## 🔀 5. 설계 변경 이력 (원래 계획과 달라진 부분)

### 5.1. DB: Aiven → Railway MySQL
- **원래 계획**: Aiven for MySQL을 그대로 운영 DB로 유지.
- **바뀐 이유**: 백엔드를 Railway로 옮기는 과정에서 DB 인코딩 문제를 손보고, 시드 데이터 재적재를 반복해야 하는 상황이 잦아지면서, 백엔드와 DB를 같은 Railway 프로젝트 안에 두는 것이 관리·네트워크 지연·트러블슈팅 측면에서 유리하다고 판단해 Railway MySQL 플러그인으로 이전.
- **영향**: 기존 문서의 SSL CA 인증서(`DB_CA`) 기반 신원 검증 설정(6.1절 참고)은 Railway MySQL에는 그대로 적용되지 않으며, Railway 내부 네트워크 연결 방식에 맞춰 별도 SSL 정책이 필요합니다. (본 문서 작성 시점 기준 미확정 — 실제 적용 여부는 추후 확인 필요)

### 5.2. 백엔드 배포처: GCP VM 계획 → Railway로 대체
- **원래 계획**: 기존 문서(5장)에 있던 대로 GCP e2-micro VM + PM2 + nginx + certbot 기반 상시 서버 구성을 계획했었음.
- **바뀐 이유**: 팀원의 이슈 요청으로 우선 Railway 기반 배포가 먼저 진행되었고, 정상 동작이 확인되면서 별도의 VM 인프라 관리 부담(서버 유지보수, TLS 갱신, nginx 설정 등)을 지지 않아도 되는 Railway 방식을 최종 채택. GCP VM 로드맵은 폐기됨.

### 5.3. Railway Root Directory: `server` → 프로젝트 루트
- **최초 안내(이슈)**: Root Directory를 `server`로 지정.
- **실제 정답**: 프로젝트 루트로 지정(=값을 비워둠). `db` 폴더가 `server` 하위가 아니라 리포지토리 루트에 위치하는 구조이기 때문에, `server`를 루트로 잡으면 `db/schema.sql` 경로 및 루트 기준으로 작성된 마이그레이션/시드 스크립트가 모듈을 찾지 못함. 실제 작업 시 프로젝트 루트 기준으로 배포해야 시드 스크립트들이 정상 동작함을 확인.

---

## 💡 6. 주요 설계 원칙 및 배포 가이드라인

### 6.1. 환경변수 관리 방식 (자동 참조 미사용)
- Railway 백엔드 서비스와 MySQL 서비스는 같은 프로젝트 안에 있어 Railway의 서비스 간 자동 참조 변수(`${{ServiceName.VAR}}` 형태) 기능을 사용할 수 있으나, **본 프로젝트에서는 사용하지 않고 MySQL 서비스의 `Variables` 값을 확인해 백엔드 서비스의 `Variables`에 직접 값으로 복사해 입력하는 방식**을 채택함.
- 이 방식의 트레이드오프: 자동 참조 대비 값이 바뀔 때(예: DB 비밀번호 로테이션) 수동으로 다시 복사해야 하는 번거로움이 있으나, 각 서비스의 설정값이 서로 암묵적으로 얽히지 않고 명시적으로 드러난다는 장점이 있음.

### 6.2. 직무 간 역할 침범 경계 명확화
- **허용 영역 (배포 담당자)**: 배포용 환경변수 수신 구문, 배포 전용 설정 파일(`client/vercel.json`), `.env.example`, Vercel/Railway 대시보드 환경변수 등록, CORS/프록시/세션 배포 설정.
- **금지 영역 (배포 담당자)**: 백엔드 비즈니스 로직, 라우터, SQL 쿼리문, DB 스키마 DDL 설계, 팀원 개인 로컬 `.env` 값.

### 6.3. 환경변수 이원화 구조
- 로컬 PC는 로컬 `.env`로 로컬 DB에 접근하고, 배포된 서비스는 각 플랫폼(Vercel/Railway) 대시보드에 등록된 환경변수로 각자의 운영 DB(현재는 Railway MySQL)에 접근. `.env` 파일은 Git에 커밋되지 않음. `server/db.js`는 `npm workspace` 실행 시 작업 디렉터리가 `server/`로 바뀌어도 항상 리포지토리 루트의 `.env`를 절대경로로 찾아 로드하도록 작성되어 있어, Root Directory를 프로젝트 루트로 두는 배포 구조와 로컬 개발 환경 양쪽 모두에서 동일하게 동작함.

### 6.4. DB 반영은 무재배포 실시간
- 백엔드는 매 요청마다 DB를 실시간 쿼리하므로, 스키마 변경이나 시드 데이터 추가는 백엔드 재배포 없이 즉시 반영됨. (트러블슈팅 시 "재배포부터 하고 볼" 필요가 없다는 뜻이므로 혼동 주의)

### 6.5. GitHub Actions 배포 워크플로우 최적화 (프론트엔드)
- `marocchino/sticky-pull-request-comment@v2` + `header` 식별 태그로 PR 댓글이 매 커밋마다 새로 쌓이지 않고 갱신되도록 처리.
- `push`와 `pull_request(synchronize)` 이벤트 중복 트리거를 방지하기 위해 `push` 트리거를 제거하고 `pull_request` 이벤트로 통일.
- `deploy` job에 `timeout-minutes` 지정, `concurrency.group`을 `${{ github.workflow }}-${{ github.head_ref || github.ref_name }}`으로 조정해 동일 브랜치 중복 실행 자동 취소.
- PR 병합 시에는 checkout `ref`를 base 브랜치로 명시 지정해 정확한 커밋이 배포되도록 처리.

---

## 🚨 7. 실전 배포 트러블슈팅 및 이슈 해결 이력

### 문제 1. 프론트엔드가 백엔드를 아예 못 찾는 문제
- **상황**: `https://wku-six.vercel.app`는 화면만 뜨고 로그인이 되지 않음.
- **원인**: 클라이언트는 `/api`로 상대경로 요청을 보내는데, Vercel에 이를 Railway로 넘겨주는 라우팅이 없어 요청이 Vercel 자기 자신에게 감.
- **해결**: Vercel이 `/api/*` 요청을 Railway 백엔드로 그대로 전달하도록 프록시 설정.

### 문제 2. 로그인 세션이 유지되지 않는 문제
- **원인**: 백엔드가 쿠키를 `secure: false`로 고정, CORS도 자격증명(Credentials) 허용이 안 되는 기본값이라 서로 다른 도메인 간 세션 쿠키가 막힐 가능성이 높았음.
- **해결**: CORS 자격증명 허용 및 쿠키 보안 설정을 배포 환경에 맞게 조정. 이후 브라우저 콘솔에 401/409/500 등 실제 상태코드가 정상적으로 찍히는 것으로 해결 확인 (CORS가 막혀 있었다면 "CORS 에러"만 뜨고 상태코드 자체가 안 보였을 것).

### 문제 3. 500 에러 — DB 테이블 자체가 없음
- **상황**: 로그인 이후 `/api/my-courses/summary`, `/api/graduation/status`가 500 에러.
- **원인**: Railway MySQL을 새로 만든 직후라 DDL이 적용되지 않아 `course_offerings`, `student_courses` 등 테이블이 아예 존재하지 않음 (`ER_NO_SUCH_TABLE`).
- **해결**: Railway MySQL Console에서 `db/schema.sql` DDL을 실행해 12개 테이블 및 마스터 데이터 생성, `SHOW TABLES;`로 검증.

### 문제 4. 400 에러(ONBOARDING_REQUIRED) — 오진단 후 재조사
- **1차 진단(당시엔 이렇게 판단함)**: `/api/graduation/status` 호출 시 400 에러 발생. API 설계 문서상 이 코드는 학생의 `department_id`, `admission_year` 등 온보딩 정보가 비어 있을 때 반환되는 응답이었기 때문에, "회원가입 후 온보딩을 완료하지 않은 계정 문제"로 단정하고 DB `students` 테이블의 해당 학생 레코드만 수동으로 업데이트(`UPDATE students SET department_id = ..., admission_year = ...`)하고 로그아웃 후 재로그인해 세션을 갱신함.
- **실제로 알고 보니**: 이 조치로 일부 계정은 정상화됐지만, 근본 원인은 개별 계정의 온보딩 누락이 아니라 **DB 시딩 자체가 애초에 제대로 안 되어 있던 것**이었음. 개설과목/졸업요건 등 핵심 테이블이 비어 있는 상태였기 때문에, 온보딩 정보를 보정해도 다른 계정이나 다른 API에서는 여전히 400/500이 재현됨.
- **최종 해결**: Phase 4의 4종 시드 스크립트를 순서대로 (재)실행하고, `UNION ALL` + `COUNT(*)`로 각 핵심 테이블에 데이터가 실제로 적재됐는지 확인.
- **배운 점**: 400/500 에러가 특정 계정에서만이 아니라 여러 계정·여러 API에 걸쳐 반복된다면, 개별 계정 데이터 보정보다 **먼저 시드 데이터 적재 상태(4종 스크립트 실행 여부)를 확인하는 것이 우선**이다. API 응답 코드의 표면적 의미(예: "온보딩 필요")만 보고 원인을 단정하면 근본 원인을 놓칠 수 있다.

### 문제 5. 한글 인코딩 깨짐 (Mojibake)
- **상황**: 회원가입 시 한글 이름이 `????` 형태로 DB에 저장됨.
- **원인**: 서버-DB 접속 시 utf8mb4 문자셋 지정 누락 + 콘솔 입력 시 문자셋 불일치로 UTF-8 바이트가 Latin-1으로 잘못 해석됨.
- **해결**: DB/전체 테이블 문자셋을 utf8mb4로 일괄 전환, 백엔드 커넥션 풀에 `charset: 'utf8mb4'` 명시, 오염된 더미 데이터는 복구 불가하므로 삭제 후 시드 재실행.

### 문제 6. Railway Root Directory 설정 오류
- **상황**: 최초 안내에서는 Railway Root Directory를 `server`로 지정하도록 되어 있었음.
- **원인**: `db` 폴더 및 일부 스크립트가 프로젝트 루트 기준 경로로 작성되어 있는데, Root Directory를 `server`로 지정하면 이 경로들을 찾지 못함.
- **해결**: Root Directory를 지정하지 않고 프로젝트 루트 기준으로 재설정.
- **배운 점**: 모노레포/폴더 구조가 바뀌거나 처음 안내와 실제 코드 구조가 다를 수 있으므로, Railway Root Directory 지정 전 `db`, `server`, 시드 스크립트들이 참조하는 경로를 먼저 확인해야 함.

### 문제 7. `main` 배포됐는데 백엔드에 신기능이 반영 안 됨
- **상황**: `main`에 머지된 신기능(PDF 이수과목 가져오기 등)이 프론트엔드에는 보이지만, 실제 호출 시 `POST /api/my-courses/import/pdf → 404`로 백엔드에는 반영이 안 되어 있었음. 기존 기능(졸업요건 진단)도 응답은 오지만 `categories: []`로 비어 있어 DB도 최신이 아닌 것으로 확인됨.
- **원인 파악**: 당시에는 리포에 Railway 자동배포 설정 파일(`railway.json`, 관련 워크플로우)이 없어, GitHub 연동 자동배포인지/브랜치 추적 오류인지/애초에 수동 배포 구조인지 코드만으로는 판단할 수 없었음.
- **해결**: Railway `Settings → Source`에서 `main` 브랜치를 Production 브랜치로 명시적으로 연결하고 `Auto deploys when pushed to GitHub`를 활성화. 이후로는 `main` push 시 자동으로 재배포됨.
- **배운 점**: 프론트엔드(Vercel)는 자동 배포가 당연하게 동작하지만, 백엔드(Railway)는 브랜치 추적/자동배포 설정을 별도로 점검하지 않으면 "코드는 머지됐는데 서버는 예전 버전"인 상태를 놓치기 쉽다.

### 문제 8. Sticky Comment 전환 후 PR 댓글 2개 생성 (프론트엔드 CI)
- **원인**: sticky-comment 액션은 자신이 심어둔 숨겨진 HTML 마커가 있는 댓글만 인식해서 갱신하는데, 전환 이전 댓글에는 마커가 없어 별도로 남고 새 sticky 댓글이 추가 생성됨.
- **해결**: 과거 스타일 댓글 수동 삭제. 이후 신규 PR에서는 sticky 댓글 1개로만 갱신되는 것 확인.

### 문제 9. 이벤트 중복 트리거로 인한 배포 무한 대기 (프론트엔드 CI)
- **원인**: 같은 커밋에 `pull_request(synchronize)`와 `push` 이벤트가 거의 동시에 발생해 워크플로우가 2번 실행, ref 값이 달라 취소되지 않고 Vercel 빌드 큐에 배포 2건이 겹쳐 CLI 타임아웃 없이 무한 대기.
- **해결**: `push` 트리거 제거, `pull_request` 이벤트로 통일. `timeout-minutes` 지정. `concurrency.group`을 브랜치 기준으로 조정. PR 병합 시 checkout `ref`를 base 브랜치로 명시.

---

## ✅ 8. 최종 배포 상태 요약

| 구성 요소 | 플랫폼 | 비고 |
|---|---|---|
| 프론트엔드 | Vercel | `client/` 디렉터리, 자동 CI/CD, `https://wku-six.vercel.app` |
| 백엔드 | Railway | Root Directory 미지정(=프로젝트 루트), `main` 브랜치 자동배포 활성화 |
| DB | Railway MySQL | 백엔드와 동일 프로젝트, Aiven에서 이전 완료, `DB_SSL=false`(내부 네트워크) |
| 환경변수 관리 | Vercel Variables / Railway Variables | 서비스 간 자동 참조 미사용, 값 직접 복사 방식 |