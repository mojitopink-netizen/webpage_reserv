# 예약 사이트 시작하기

기획과 공통 규칙은 [PRD.md](PRD.md), [AGENTS.md](AGENTS.md)를 참고하세요. 초기 화면 파일과 Firebase 배포 준비 설정이 포함되어 있습니다.

## 진행 순서
1. Firebase와 분리된 상태로 회원/관리자 화면과 반응형 예약 흐름을 목업 데이터로 완성합니다.
2. 핵심 화면을 휴대폰(최소 320px), 태블릿, 데스크톱에서 확인하고 소스 구현을 마무리합니다.
3. Firebase 개발 프로젝트와 Authentication, Realtime Database를 설정하고 `js/firebase-config.example.js`를 참고해 로컬 `js/firebase-config.js`를 작성합니다. 이 파일은 `.gitignore`에 포함됩니다.
4. `database.rules.json`을 검토하고 Emulator에서 보안 규칙과 예약 중복 방지 흐름을 검증한 뒤 연동합니다.
5. 회원/관리자/권한 거부/예약 동시 신청 시나리오를 확인합니다. Firebase 연동과 검증을 마친 다음 GitHub에 업로드하고, 이후 Vercel 배포를 진행합니다.
6. `index.html`은 프로젝트 루트에 두고, 그 외 화면 HTML은 `html/`, CSS는 `css/`, 브라우저 JS는 `js/`에서 관리합니다.

## Firebase 설정
- RTDB 규칙 파일: `database.rules.json`
- 프로젝트 연결 별칭: `.firebaserc.example`을 복사해 `.firebaserc`를 만들고 프로젝트 ID를 입력합니다. 실제 `.firebaserc`는 커밋하지 않습니다.
- 웹 앱 설정은 브라우저 공개 구성값입니다. 서비스 계정 키/관리자 비밀키는 절대 이 저장소에 추가하지 않습니다.
- 관리자 권한은 화면에서 설정하지 말고 신뢰 가능한 서버/관리 절차에서 Firebase Custom Claims로 부여합니다.

## GitHub 및 Vercel 출시 순서
Firebase 개발/운영 분리와 규칙 검증을 먼저 끝냅니다. 이후 비밀 파일이 Git에 포함되지 않았는지 확인하고 GitHub에 올린 뒤 Vercel에서 저장소를 연결합니다. 이 프로젝트는 정적 HTML이 루트에 있으므로 기본 빌드 명령은 비워두고 출력 디렉터리는 `.`로 설정합니다. Preview 배포 확인 후 운영 Firebase 설정을 넣어 Production 배포합니다.

실제 Firebase 연결, GitHub 업로드, Vercel 배포는 프로젝트 ID, 저장소, 도메인 등 외부 계정 입력이 준비된 뒤 진행합니다.
