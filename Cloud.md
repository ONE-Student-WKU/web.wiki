# 📚 직무별 작업 프로세스 문서(배포 인프라 구축)

## 📌 1. 개요 및 목적

본 문서는 **Vercel(프론트엔드)과 Aiven(클라우드 MySQL DB)을 연동하고 GitHub 자동 배포 파이프라인(CI/CD)을 구축**하여, 개발팀 소스코드가 `develop` 및 `main` 브랜치에 머지되는 즉시 **무상 HTTPS 적용, PR 단위 사전 테스트(Preview), 인프라 관리 공수 제로(0)화가 보장되는 고가용성 무중단 배포 환경**을 수립하는 표준 구축 과정과 협업 지침을 기록한 기술 문서입니다.

---

## 👤 2. 기본 정보

- **작성자:** 배포 담당자
- **대상 서비스:** Web Client (Vite/React on Vercel), Express Backend (PM2 상시 구동 서버), MySQL Database Monorepo
- **주요 인프라 스택:** 
  - **Frontend & Edge Hosting:** Vercel (Global Edge Network, Auto SSL)
  - **Database Infrastructure:** Aiven for MySQL 8.0 (Cloud Native Managed Database, SSL/TLS Encrypted with CA Verification)
  - **CI/CD & Version Control:** GitHub Repository (`develop` & `main` 브랜치 전략, GitHub Actions workflow)
  - **Security & Env Management:** Vercel Environment Variables, GitHub Actions Secrets, `.env.example` 템플릿 관리

---

## 🏗️ 3. 전체 시스템 배포 아키텍처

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
   └── [Serverless Functions / API Layer]
           │
           └── (3) Strict Encrypted MySQL Connection (SSL/TLS + CA Cert, Port: <DB_PORT>)
                   ▼
      [Aiven Cloud Platform (SaaS)]
            └── [MySQL 8.0 Database (<DB_NAME>)] ── (Volume: Cloud Storage)
```

---

## 🔄 4. 단계별 구축 작업 프로세스

### Phase 1. 클라우드 MySQL DB 개설 및 스키마 자동 주입
- **작업 내용**: 24시간 무상 가동되는 클라우드 MySQL DB 인스턴스를 확보하고 애플리케이션 스키마 구축.
- **진행 과정**:
  1. **독립된 Aiven 인스턴스 확보**: Aiven Cloud에서 무료 MySQL 8.0 인스턴스를 생성하고 5가지 접속 자격 증명(Host, Port, User, Password, Database Name) 및 프로젝트 CA 인증서(`ca.pem`) 확보.
  2. **모노레포 패키지 사전 설치**: 스크립트 실행 전 모노레포 의존성을 보장하기 위해 루트 디렉터리에서 패키지 일괄 설치(`npm install`) 수행.
  3. **마이그레이션 스크립트 실행을 통한 스키마 주입**:
     - Aiven for MySQL 콘솔의 환경 특성(웹 SQL 에디터 미탑재)에 맞춰, 로컬 Node.js + `mysql2` 기반의 1회성 마이그레이션 스크립트 작성.
     - 모노레포 구조 상 모듈 미탐색 에러(`MODULE_NOT_FOUND`)를 방지하기 위해 `path.join(__dirname, ...)` 기반의 절대 경로로 모듈 및 `db/schema.sql` 파일을 탐색하도록 스크립트 작성.
     - `DB_HOST=... DB_PASSWORD=... node scratch/init-aiven-db.js` 형태의 명령을 통해 지정된 클라우드 DB에 `db/schema.sql` 전체 DDL을 전송하고 테이블 생성을 자동 검증.
- **결과**: 기존 `db/schema.sql`과 백엔드 `mysql2` 커넥션 구조를 그대로 유지하는 클라우드 DB 확보 완료.

### Phase 2. 배포 파이프라인 대응을 위한 파일 수정
- **작업 내용**: 백엔드 및 프론트엔드가 클라우드 배포 환경에서 안정적으로 구동될 수 있도록 최소한의 보조 설정 파일 정비 및 보안 강화.
- **수정 및 생성된 파일 상세**:
  1. **`server/db.js` 수정 (SSL CA 신원 검증 적용)**:
     - 단순히 암호화만 수행하는 `rejectUnauthorized: false` 방식을 지양하고, Aiven 콘솔에서 발급받은 CA 인증서(`DB_CA`)를 주입받아 상대 DB 서버의 신원까지 검증하는 구문 작성: `ssl: process.env.DB_SSL === 'true' ? { ca: process.env.DB_CA, rejectUnauthorized: true } : undefined`
     - 로컬 개발 환경(`localhost:3306`)에는 영향을 주지 않도록 환경 변수 기반 폴백(Fallback) 구조 유지.
  2. **`client/vercel.json` 파일 신규 생성 (SPA 404 라우팅 방지)**:
     - Vite/React 배포 후 주소창 직접 접근이나 새로고침 시 404 에러가 나는 문제를 예방하기 위해 `{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }` 구문 작성.
  3. **`.env.example` 템플릿 최신화**:
     - 공유용 템플릿에 `DB_PORT=3306`, `DB_SSL=false` 및 `DB_CA` 가이드 주석/포맷 예시(`DB_CA="-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\"`)를 추가하여 팀원 간 SSL 세팅 혼선 방지.
- **결과**: 기존 개발 환경을 해치지 않으면서 클라우드 DB 통신의 보안성과 배포 조건을 완벽히 수용.

### Phase 3. Vercel 디커플링 연동 및 대시보드 / GitHub Secrets 환경 변수 주입
- **작업 내용**: 호스팅 서비스와의 직접적 Git 결합을 해제하여 보안성을 높이고, Vercel 및 GitHub Secrets에 보안 키 주입.
- **진행 과정**:
  1. **Vercel 모노레포 프로젝트 설정**: Vercel 프로젝트 생성 시 모노레포 구조에 맞춰 Root Directory를 `client`로 지정하고 Production Branch를 기본 브랜치로 세팅.
  2. **보안성 강화를 위한 Git 저장소 직접 연결 해제 (Disconnect)**:
     - 제3자 호스팅 서비스에 저장소 직접 제어 권한을 상시 허용하는 것을 방지하기 위해 Vercel 프로젝트 `Settings` ➔ `Git` 탭에서 연결 해제(Disconnect) 수행.
  3. **Vercel 대시보드 런타임 환경 변수 주입**:
     - Vercel 대시보드 `Environment Variables` 메뉴에 클라우드 DB 접속 정보(`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSL=true`) 및 **Aiven CA 인증서 텍스트 전체 (`DB_CA`)** 등록.
     - Vite 번들러가 Vercel 환경 변수를 감지하도록 `client/vite.config.js`에 `define` 주입 설정 추가.
  4. **GitHub Actions 인증용 3대 Secrets 등록**:
     - Vercel 개인 계정 토큰(`VERCEL_TOKEN`)을 Vercel Account Settings ➔ Tokens에서 생성.
     - 프로젝트 터미널에서 `npx vercel link`를 실행하여 `.vercel/project.json`에 기록된 `"orgId"` 및 `"projectId"` 값 확인.
     - GitHub 저장소 `Settings` ➔ `Secrets and variables` ➔ `Actions`에 `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` 3가지 비밀키 등록.
- **결과**: 저장소 권한 남용 없는 최소 권한 원칙의 디커플링 보안 호스팅 레이어 구축 완료.

### Phase 4. PR 생성 및 GitHub Actions 기반 Vercel Preview 시각적 검수
- **작업 내용**: 배포 세팅 코드를 PR로 제출하고 GitHub Actions가 자동 생성해 주는 독립된 시각적 배포 화면을 사전 검수.
- **진행 과정**:
  1. 작업 브랜치에서 통합 브랜치(`develop`) 방향으로 PR(Pull Request) 오픈.
  2. PR 오픈 시 GitHub Actions 워크플로우(`.github/workflows/vercel-deploy.yml`)가 자동으로 트리거되어 Vercel CLI 빌드/배포 수행.
  3. 워크플로우가 완료되면 GitHub Actions가 PR 댓글로 **독립된 임시 Preview URL**을 자동 작성.
  4. 해당 Preview URL에 접속하여 화면 UI 및 라이브 동작 사전 검수 수행.
  5. 검수 완료 후, PR 승인 및 Merge(`Squash and merge`) 절차를 거쳐 통합 브랜치로 반영.
- **보안 및 외부 비공개 정책 (Security & Privacy)**:
  - **검색 엔진 차단**: Vercel이 `X-Robots-Tag: noindex`를 자동 설정하여 Preview 및 스테이징 사이트 노출 방지.
  - **주소 난수화**: 추측 불가능한 무작위 해시 URL로 생성되어 외부인의 무단 접근 차단.
  - **Private 저장소 보호**: Private 저장소 환경에서는 PR 댓글의 Preview 링크 조회를 허용된 구성원으로 제한.
- **결과**: 배포 담당자 수준에서 미리 동작을 완전히 검증한 안전한 PR 제출 체계 확립.

### Phase 5. 향후 기능 확장 및 개발 지속성에 대한 무중단 대응 체계 정립
- **작업 내용**: 선제 구축된 인프라 위에서 향후 기능 구현, DB 마이그레이션, 신규 환경 변수 추가 작업이 마찰 없이 수용되는 지속적 확장 구조 정립.
- **진행 과정**:
  1. **직무별 독립적인 개발 환경 보장**: 직무 관계없이 기존과 동일하게 개인 브랜치(`feature/*`)에서 로컬 코드를 자유롭게 작성 및 테스트 가능.
  2. **환경 변수 및 신규 API 주입 확장성**: 향후 외부 API 키나 신규 기능 키가 필요할 경우, Vercel 대시보드에 환경 변수만 추가 등록해 두면 소스코드 및 클라우드 DB 연동이 자동으로 유지됨.
  3. **자동화된 무중단 릴리즈(CD)**: 통합 브랜치에 코드가 머지되는 순간 Vercel 및 GitHub Actions가 라이브 배포 사이트를 최신 상태로 자발적 갱신하여 릴리즈 공수를 제로화.
- **결과**: 향후 모든 기능 개발이 지속적으로 라이브 서버에 반영되는 완성형 배포 기반 확립.

---

## 🔜 5. 향후 계획: 백엔드 상시 서버 배포 (Phase 6)

- **현재 상태**: 프론트엔드(Vercel)와 DB(Aiven)는 배포 완료. 백엔드(Express, `server/`)는 GCP VM 기반 상시 구동으로 배포 방향을 정하고 아래 로드맵으로 진행 예정. 세부 단계는 진행 중 변경될 수 있습니다.

| 단계 | 내용 | 상태 |
|---|---|---|
| 1 | `server/app.js` 정리 (PORT, trust proxy, CORS, 쿠키, health check) | 대기 |
| 2 | PM2 fork 모드 설정 | 대기 |
| 3 | GCP 계정 생성 + e2-micro VM 생성 | 대기 |
| 4 | VM 초기 세팅 (Node, nginx, certbot, PM2 설치) | 대기 |
| 5 | nginx 리버스 프록시 + sslip.io 기반 TLS 발급 | 대기 |
| 6 | GitHub Actions SSH 배포 워크플로우 신설 | 대기 |
| 7 | `client/vercel.json`에 `/api → VM 도메인` rewrite 추가 | 대기 |
| 8 | 검증 | 대기 |

- **진행 상태**: 설계 완료, 실행 예정. 완료 시 별도 문서("백엔드 상시 서버 배포 가이드")로 분리 기록.

---

## 💡 6. 주요 설계 원칙 및 배포 가이드라인

본 문단은 인프라 구성 과정에서 확립한 아키텍처 원칙과 협업 가이드라인을 설명합니다. 정상적인 배포와 안정성 확보를 위해 다음 규칙들을 준수하여 개발을 진행합니다.

### 6.1. 직무 간 역할 침범 경계 명확화 (`db.js` 및 `.env` 파일 설정)
- **개요**: 배포 환경 세팅 과정에서 백엔드의 비즈니스 로직 및 로컬 환경 설정을 침범하는 오해를 방지하고자 명확한 직무 경계를 설정합니다.
- **허용 영역 (배포 담당자)**: 클라우드 배포용 환경 변수 수신 구문(`process.env.DB_PORT || 3306`, `process.env.DB_SSL`, `process.env.DB_CA`), 배포 전용 설정 파일(`client/vercel.json`), 공유 템플릿(`.env.example`), Vercel 대시보드 환경 변수 등록.
- **금지 영역 (배포 담당자)**: 백엔드의 비즈니스 로직, 라우터, SQL 쿼리문, DB 담당자의 스키마 DDL(`schema.sql`), 백엔드 개발자 개인의 로컬 `.env` 내부 설정값.
- **의의**: 백엔드 담당자의 로컬 PC 개발 환경(`localhost:3306`)에 영향을 주지 않는 유연한 폴백(Fallback) 통로를 마련하며, 애플리케이션이 다양한 환경에서 안전하게 구동되도록 환경 변수 통로만 제어하는 DevOps 메커니즘을 확립합니다.

### 6.2. 환경 변수 이원화 구조 (`.env` 미업로드 대응)
- **개요**: 핵심 보안 정보인 `.env` 파일이 Git 커밋에서 제외되어도 배포가 성공하는 이유와 이원화 구조를 이해합니다.
- **원리**: 로컬 PC는 로컬 `.env` 파일을 통해 로컬 DB로 접근하고, Vercel 클라우드 서버는 Vercel 대시보드 웹에 등록된 환경 변수를 통해 Aiven DB로 접근합니다.
- **의의**: `.env` 파일을 Git 저장소에 올리지 않으면서도 대시보드 환경 변수 주입을 통해 보안과 배포 성공을 동시에 챙기는 표준 메커니즘입니다.

### 6.3. 클라우드 DB 마이그레이션 스크립트 자동화
- **개요**: Aiven for MySQL 등 일부 클라우드 DB는 보안 및 아키텍처 상 콘솔 내 웹 SQL 에디터를 기본 제공하지 않습니다.
- **원리**: 애플리케이션의 DB 드라이버(`mysql2`)를 활용하는 1회성 마이그레이션 스크립트를 작성하여, CLI/Node.js 명령어 한 줄로 SSL 포트를 거쳐 전체 DDL을 클라우드 DB로 전송하고 자동 검증합니다.
- **의의**: 웹 GUI에 의존하지 않고 DDL 스키마를 프로그래밍 방식으로 전달함으로써 수동 입력 실수를 방지하고 높은 안정성을 보장합니다.

### 6.4. Vercel 직접 연결 해제 및 GitHub Actions 보안 분리
- **개요**: 제3자 호스팅 서비스(Vercel)에 저장소 전체에 대한 직접 액세스 권한(Direct Git Connection)을 상시 허용하는 것을 지양합니다.
- **원리**: Vercel 대시보드에서 Git 저장소 직접 연결을 해제(Disconnect)하고, 최소 권한 원칙(Principle of Least Privilege)에 따라 Vercel 계정 토큰 및 프로젝트 ID를 GitHub Actions Secrets에 주입하여 배포 파이프라인을 수립합니다.
- **의의**: 호스팅 플랫폼과 코드 저장소 간의 직접 결합을 분리하여 보안성과 자동화 배포 기능을 동시에 달성합니다.

### 6.5. DB SSL 통신 및 Aiven CA 인증서 기반 신원 검증
- **개요**: 단순 암호화를 위해 `ssl: { rejectUnauthorized: false }`를 사용할 경우, 대상 서버의 신원 검증이 생략되어 이론상 중간자 공격(MITM)에 취약해질 수 있습니다.
- **원리**: Vercel 대시보드 환경 변수에 `DB_CA` 키로 인증서 문자열을 등록하고, `ssl: { ca: process.env.DB_CA, rejectUnauthorized: true }` 설정을 적용합니다.
- **의의**: 클라우드 간 통신(Vercel ↔ Aiven)에서도 단순 SSL 암호화에 그치지 않고 대상 서버 신원까지 철저히 검증하는 프로덕션 환경의 보안 표준을 적용합니다. (적용 후, 통신 수립 및 데이터 시딩 쿼리를 직접 실행하여 인증서 파싱 유효성 검증 완료)

### 6.6. GitHub Actions 배포 워크플로우 운영 최적화
- **개요**: 배포 파이프라인의 편의성과 안정성을 높이기 위해 PR 리뷰 피드백을 반영하여 워크플로우를 고도화했습니다.
- **최적화 내역**:
  - `marocchino/sticky-pull-request-comment@v2` + `header` 식별 태그로 전환하여 매 커밋마다 신규 댓글이 쌓이지 않고 기존 댓글을 갱신하도록 변경.
  - `vercel pull` 명령의 `--debug` 플래그 제거 및 job 전역 `env`만 남긴 채 각 명령의 `--token` 인자 중복 제거.
  - `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true }` 추가로 동일 PR 연속 푸시 시 이전 실행 자동 취소 처리.

---

## 🚨 7. 실전 배포 트러블슈팅 및 이슈 해결 이력

본 문단은 실제 배포 파이프라인 구축 및 연동 과정에서 발생한 에러(Error) 및 이슈의 원인과 해결 과정을 기록합니다.

### 문제 1. DB SSL 통신 시 `rejectUnauthorized: false`로 인한 검증 미비 및 Aiven CA 인증서 적용
* **상황**: 초기에 `ssl: { rejectUnauthorized: false }` 설정으로 SSL 암호화를 적용했으나, 대상 서버(Aiven)의 신원 검증이 생략되어 이론상 중간자 공격(MITM)에 취약할 수 있다는 리뷰 피드백 발생.
* **원인**: 인증서 파일(`ca.pem`) 없이 임시로 SSL 연결을 맺기 위해 신원 검증을 미적용 상태로 둔 구성을 사용함.
* **해결 방법**:
  1. Aiven 콘솔에서 프로젝트 CA 인증서(`ca.pem`) 다운로드 및 텍스트 데이터 추출.
  2. Git 저장소에 비밀 키가 직접 포함되는 것을 방지하기 위해 Vercel 대시보드의 `Environment Variables`에 `DB_CA` 키로 인증서 문자열 등록.
  3. `server/db.js`에 `ssl: process.env.DB_SSL === 'true' ? { ca: process.env.DB_CA, rejectUnauthorized: true } : undefined` 설정을 적용하여, SSL 암호화와 더불어 대상 서버 신원까지 철저히 검증하도록 보안 강화 완료.
* **배운 점**: 클라우드 간 통신(Vercel ↔ Aiven)에서도 단순 SSL 암호화에 그치지 않고 CA 인증서 기반 신원 검증(`rejectUnauthorized: true`)까지 적용하는 것이 프로덕션 환경의 보안 표준임을 정립함.

### 문제 2. 클라우드 DB 웹 콘솔 에디터 부재 시 마이그레이션 스크립트 자동화
* **상황**: 클라우드 DB 인스턴스 개설 후 웹 콘솔 화면에서 스키마 DDL(`schema.sql`)을 직접 복사/붙여넣기하여 실행할 수 있는 웹 Query Editor 메뉴가 존재하지 않음.
* **원인**: 일부 클라우드 DB(Aiven for MySQL 등)는 보안 및 아키텍처 상 콘솔 내 웹 SQL 에디터를 기본 제공하지 않음.
* **해결 방법**: 애플리케이션의 DB 드라이버(`mysql2`)를 활용하는 1회성 마이그레이션 스크립트를 작성하여, CLI/Node.js 명령어 한 줄로 SSL 포트를 거쳐 전체 DDL을 클라우드 DB로 안전하게 전송하고 테이블 생성을 자동 검증함.
* **배운 점**: 웹 GUI에 의존하지 않고 DDL 스키마를 프로그래밍 방식/CLI로 전달하는 자동화 마이그레이션이 수동 입력 실수를 방지하고 훨씬 높은 안정성을 보장함을 파악함.

### 문제 3. Vercel Direct Git Connection 해제 및 GitHub Actions 기반 보안 분리
* **상황**: Vercel 서비스에 Git 저장소 전체에 대한 직접 액세스 권한(Direct Git Connection)을 부여하는 것에 대한 보안 우려 발생.
* **원인**: 제3자 호스팅 서비스에 저장소 직접 제어 권한을 상시 허용하는 것을 지양하고자 함.
* **해결 방법**: Vercel 대시보드에서 Git 저장소 직접 연결(Direct Integration)을 해제(Disconnect)하고, 최소 권한 원칙(Principle of Least Privilege)에 따라 Vercel 계정 토큰(`VERCEL_TOKEN`), 조직 ID(`VERCEL_ORG_ID`), 프로젝트 ID(`VERCEL_PROJECT_ID`)를 GitHub Actions Secrets에 주입. GitHub Actions 워크플로우가 직접 CLI로 빌드/배포를 수행하고 PR 댓글로 Preview URL을 남기는 디커플링 보안 파이프라인 수립.
* **배운 점**: 호스팅 플랫폼과 코드 저장소 간의 직접 결합을 분리하고, CI/CD 파이프라인의 암호화 토큰 제어를 통해 보안성과 자동화 배포 기능을 동시에 달성하는 인프라 보안 패턴을 습득함.

### 문제 4. Sticky Comment 전환 후 PR 댓글 2개 생성 현상
- **상황**: 워크플로우에 sticky-comment를 적용한 이후에도 PR 페이지에 배포 URL 댓글이 1개가 아닌 2개로 표시됨.
- **원인**: sticky-comment 액션은 자신이 심어둔 숨겨진 HTML 마커(`<!-- Sticky Pull Request Comment... -->`)가 있는 댓글만 인식해서 갱신함. 전환 이전 `actions/github-script`로 생성된 과거 댓글에는 마커가 없어 그대로 남았고, 전환 이후 새 sticky 댓글이 추가로 생성됨.
- **해결 방법**: 과거 스타일 댓글은 GitHub에서 수동 삭제. 이후 발생하는 모든 배포는 sticky 댓글 1개에서만 갱신되는 것을 실제 댓글 이력(작성 시각, 마커 유무)으로 확인. (새로 생성되는 PR은 문제 재발 없음)

### 문제 5. 이벤트 중복 트리거로 인한 배포 무한 대기
- **상황**: PR 머지 시점에 Vercel 배포가 25분 이상 멈추는 현상 발생.
- **원인**: 같은 커밋에 대해 `pull_request`(synchronize)와 `push` 이벤트가 거의 동시에 발생하며 워크플로우가 2번 실행됨. 두 실행의 ref 값이 달라 취소되지 않고 동시 실행되면서 Vercel 프로젝트에 배포 2건이 겹쳐 빌드 큐에 걸렸으나 CLI에 타임아웃이 없어 무한 대기 상태에 빠짐.
- **해결 방법**:
  - `push` 트리거 제거, `pull_request` 이벤트로 배포 트리거를 통일하여 이중 트리거 원천 차단.
  - `deploy` job에 `timeout-minutes`를 지정하여 무한 대기 대신 일정 시간 후 자동 실패 처리되도록 구성.
  - `concurrency.group`을 `${{ github.workflow }}-${{ github.head_ref || github.ref_name }}`로 조정하여 동일 브랜치에 대한 중복 실행을 안정적으로 취소.
  - PR 병합 완료 시 실행에서는 checkout `ref`를 base 브랜치로 명시 지정하여 정확한 커밋이 배포되도록 수정.