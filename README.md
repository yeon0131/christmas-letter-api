# 🎄 크리스마스 익명 편지 | 백엔드

크리스마스 트리 생성, 편지 등록, 크리스마스 자정 본문 열람을 담당하는 Spring Boot REST API입니다. 계정 없이 공개 링크를 공유할 수 있고, 관리 키를 가진 트리 주인에게만 공개 시점 이후의 편지 본문을 반환합니다. 작성자가 입력한 표시 이름은 공개 트리에 바로 나타납니다.

[배포 사이트](https://christmas-letter-web.vercel.app/) · [프론트엔드 저장소](https://github.com/yeon0131/christmas-letter-web)

## 🏗️ 아키텍처

```mermaid
flowchart LR
    Browser["사용자 브라우저"] -->|웹 화면| Web["Vercel · React SPA"]
    Browser -->|HTTPS JSON API| Api["Northflank · Spring Boot"]
    Api -->|JPA / JDBC| DB[("Neon · PostgreSQL")]
```

컨트롤러에서 요청 DTO를 검증하고, 서비스에서 관리 권한과 편지 공개 시각을 판단합니다. 저장과 조회는 JPA Repository가 담당합니다. 운영에서는 Flyway가 DB 스키마 변경을 적용하고, Hibernate는 `ddl-auto=validate`로 매핑이 맞는지 검사합니다.

## 🧰 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 언어 및 API | ![Java 21](https://img.shields.io/badge/Java%2021-34343A?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot 4](https://img.shields.io/badge/Spring%20Boot%204-417613?style=flat-square&logo=springboot&logoColor=white)<br>Spring MVC, Spring Data JPA |
| 데이터베이스 및 마이그레이션 | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-A92720?style=flat-square&logo=flyway&logoColor=white) |
| 실행 및 상태 확인 | ![Docker](https://img.shields.io/badge/Docker-0866A3?style=flat-square&logo=docker&logoColor=white) Spring Boot Actuator |

## 🗃️ DB 관계도 (ERD)

```mermaid
erDiagram
    TREES ||..o{ LETTERS : receives

    TREES {
        bigserial id PK
        varchar(12) slug UK
        varchar(30) owner_name
        varchar(20) theme
        varchar(30) favorite_fish
        varchar(64) admin_key_hash
        timestamptz reveal_at
        timestamptz created_at
    }

    LETTERS {
        bigserial id PK
        bigint tree_id FK
        varchar(20) sender_name
        varchar(500) content
        varchar(30) ornament_type
        integer position_x
        integer position_y
        boolean identity_revealed
        timestamptz created_at
    }
```

- 트리 하나에는 편지가 0개 이상 달리고, 편지 하나는 반드시 트리 하나에 속합니다.
- `letters.tree_id`는 `trees.id`를 참조합니다. 트리별 조회에 `idx_letters_tree_id` 인덱스를 두고, DB에서 트리를 삭제하면 관련 편지가 함께 삭제되도록 `ON DELETE CASCADE`를 지정했습니다.
- 스키마 기준은 [V1 테이블 생성](src/main/resources/db/migration/V1__create_trees_and_letters.sql)과 [V2 컬럼 추가](src/main/resources/db/migration/V2__add_favorite_fish_to_trees.sql)입니다. `favorite_fish`와 `identity_revealed`는 이전 기능에서 추가되어 현재 스키마에 남은 필드입니다.

## 🔌 주요 API

| 메서드 | 경로 | 역할 | 관리 키 |
| --- | --- | --- | :---: |
| POST | `/api/trees` | 트리 생성 및 공개·관리 링크 정보 발급 | |
| GET | `/api/trees/{slug}` | 공개 트리, 물고기, 작성자 표시 이름 조회 | |
| POST | `/api/trees/{slug}/letters` | 편지 등록. 공개 시각 이후에는 `409` 반환 | |
| GET | `/api/trees/{slug}/owner` | 관리용 조회. 공개 시각 이후 편지 본문 포함 | 필요 |
| DELETE | `/api/trees/{slug}/letters/{letterId}` | 해당 트리에 속한 편지 삭제 | 필요 |
| GET | `/actuator/health` | 배포 환경의 상태 확인 | |

관리 API에는 `X-Tree-Admin-Key`를 보냅니다. 기존 작성자 추리 API도 소스에 남아 있으며, 현재 서비스 화면의 주요 흐름에는 포함되지 않습니다.

## 🔐 설계에서 해결한 문제

### 계정 없이 트리 주인 권한 부여

공개 주소에 쓰는 `slug`와 관리 권한을 증명하는 키를 분리했습니다. 관리 키는 `SecureRandom`으로 생성하고 생성 응답으로 전달합니다. DB에는 키 원본 대신 SHA-256 해시를 저장하며, 관리 요청을 받을 때 입력한 키의 해시를 비교합니다.

### 크리스마스 자정의 공개 규칙 적용

트리 생성 시 서울 시간 기준 다음 12월 25일 00시를 계산해 `Instant`로 저장합니다. 관리 화면 조회 시 서버의 현재 시각과 비교해 공개 전에는 본문을 `null`로 반환하고, 공개 이후에는 본문을 포함합니다. 공개 트리 응답은 시각에 관계없이 본문을 포함하지 않습니다. 서버는 조회 시점에 상태를 판단하므로 별도의 자정 배치 작업이 필요하지 않습니다. [서비스 로직](src/main/java/com/bori/christmas_letter/tree/ChristmasTreeService.java)

## 🔧 트러블슈팅

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| API 헬스 체크가 `UP`인데 브라우저에서 사전 연결 요청을 실패로 처리 | 화면과 API의 출처가 다르고, `/actuator/health`는 `/api/**` CORS 적용 범위 밖이었음 | 실제 API는 `CORS_ALLOWED_ORIGINS`와 필요한 헤더를 허용했습니다. 당시 사전 요청은 본문을 읽을 필요가 없어 `no-cors`로 전송하도록 분리했습니다. [CORS 코드](src/main/java/com/bori/christmas_letter/config/CorsConfig.java) |
| 한동안 접속하지 않은 뒤 첫 트리 조회가 오래 걸림 | 당시 Render 무료 인스턴스가 유휴 상태에서 내려가 첫 요청에 다시 시작해야 했음 | 백엔드를 상시 실행 방식의 Northflank로 이전하고 Vercel의 API 주소를 갱신했습니다. [Northflank 플랜 안내](https://northflank.com/pricing) |

## ▶️ 로컬 실행과 테스트

### 빠른 실행

Java 21과 Gradle Wrapper를 사용합니다. `demo` 프로필은 H2 메모리 DB를 사용하며, 종료하면 데모 데이터가 사라집니다.

```powershell
.\gradlew.bat bootRun --args="--spring.profiles.active=demo"
.\gradlew.bat test
```

macOS 또는 Linux에서는 `./gradlew`를 사용합니다. 기본 포트는 `8080`이며, 로컬 프론트는 `http://localhost:5173`에서 실행합니다.

### PostgreSQL 실행

준비한 PostgreSQL 인스턴스에 연결하도록 [.env.example](.env.example)의 항목을 셸이나 IntelliJ 실행 구성의 환경변수로 설정한 뒤, `demo` 없이 실행합니다.

| 환경변수 | 용도 |
| --- | --- |
| `DB_URL` | PostgreSQL JDBC 접속 주소 |
| `DB_USERNAME`, `DB_PASSWORD` | DB 인증 정보 |
| `CORS_ALLOWED_ORIGINS` | 브라우저 요청을 허용할 프론트 출처. 여러 개는 쉼표로 구분 |
| `PORT` | HTTP 포트. 기본값 `8080` |

### 테스트 범위

테스트 코드에는 스프링 컨텍스트 로딩, 트리 생성과 잠긴 편지 조회, 잘못된 관리 키 거부, 고정 시각을 사용한 작성자 추리 API 검증이 포함되어 있습니다.

## 📌 운영 범위와 개선 과제

- 현재 편지 조회는 트리의 편지 목록을 한 번에 가져옵니다. 목록이 커질 때를 대비해 서버 페이지네이션을 적용할 수 있습니다.
- 트래픽 급증을 대비한 부하 테스트, 요청 제한, 자동 확장은 향후 과제입니다.
