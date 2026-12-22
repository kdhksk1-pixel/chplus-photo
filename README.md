# CH PLUS+ Worship Gallery

교회 예배 사진을 성도님들이 편리하게 열람·다운로드하고, 담당자가 쉽게 업로드·관리할 수 있도록 제작한 정적 웹 기반 사진 갤러리입니다.

---

## 주요 기능

### 1. 성도용 갤러리 (`index.html`)
- 예배 날짜·폴더별 사진 모아보기, 검색 및 연도 필터
- 사진 크게 보기(라이트박스) 및 부드러운 화면 전환
- 고화질 원본 개별 저장 및 폴더 전체 `.zip` 다운로드
- 목록용 경량 썸네일 분리 및 지연 로딩(Lazy Loading) 적용

### 2. 관리자 페이지 (`admin.html`)
- 관리자 로그인 인증 (Supabase Auth)
- 다중 사진 및 `.zip` 파일 일괄 업로드
- 업로드 시 브라우저 단 자동 리사이징·압축(최대 1920px)
- 폴더 및 개별 사진 삭제 관리

---

## 기술 스택

| 구분 | 사용 기술 | 역할 |
| :--- | :--- | :--- |
| **Frontend** | HTML, CSS, JavaScript | 정적 웹 UI, 클라이언트 이미지 압축 |
| **Hosting** | GitHub Pages | 무비용 정적 웹 배포 |
| **Database & Auth** | Supabase (PostgreSQL, Auth) | 앨범/사진 메타데이터 저장, 관리자 인증 |
| **Image CDN** | Cloudinary | 원본 이미지 저장 및 썸네일 동적 변환 |
| **Automation** | GitHub Actions | 3일 주기 Supabase DB 경량 조회(Keep Alive) |

---

## 성능 및 보안 설계

- **트래픽·비용 최적화 (`v1.1`)**
  - 목록 화면에서는 원본 대신 리사이징된 썸네일만 지연 로딩하고, 상세 보기 및 다운로드 시에만 원본을 불러오도록 분리해 무료 플랜 한도 내에서 안정적으로 운영합니다.
- **데이터베이스 접근 제어 (RLS)**
  - `albums`, `photos` 테이블 모두 Row Level Security(RLS)를 활성화했습니다.
  - 조회(`SELECT`)만 공개(`anon`, `authenticated`)로 허용하고, 생성·수정·삭제(`INSERT`, `UPDATE`, `DELETE`)는 인증된 관리자(`authenticated`)만 가능하도록 제한했습니다.
- **계정 및 노출 관리**
  - Supabase 신규 회원가입(`Allow new users to sign up`)을 비활성화해 외부인의 무단 계정 생성을 차단했습니다.
  - 관리자 페이지에 검색엔진 차단(`noindex, nofollow`) 메타 태그를 적용했습니다.
- **무중단 운영 자동화**
  - GitHub Actions 스케줄러(`cron`)로 3일마다 Supabase DB에 경량 요청을 보내 무료 플랜 7일 미사용 시 발생하는 자동 일시 정지(Pause)를 방지합니다.

---

## 파일 구조

```text
.
├── .github/workflows/  # Supabase Keep Alive 자동 실행 워크플로우
├── index.html          # 성도용 예배 사진 갤러리 (v1.1)
├── admin.html          # 사진 업로드 및 관리 페이지 (v1.0)
└── README.md           # 프로젝트 설명서
```

---

## 업데이트 기록

- **v1.1:** 목록 썸네일 분리 및 Lazy Loading 적용, 라이트박스 전환 개선
- **v1.0:** 초기 배포 (갤러리 조회, `.zip` 다운로드, 관리자 인증 및 자동 압축 업로드)
