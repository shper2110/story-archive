# STORY ARCHIVE — PWA 배포 파일

## 포함 기능
- 작품별 표지 및 소개
- 회차 작성 및 자동 저장
- TXT 가져오기 / 내보내기
- 회차 순서 변경
- 글자 수(공백 포함 / 제외)
- 홈 화면 설치용 PWA manifest 및 아이콘
- 서비스 워커를 통한 기본 오프라인 캐시

## 설치 전제
이 폴더를 HTTPS를 지원하는 웹 호스팅에 업로드해야 합니다. 로컬 파일을 열기만 해서는 PWA 설치가 되지 않습니다.

## GitHub Pages 배포 예시
1. GitHub에서 새 공개 저장소를 만듭니다.
2. 이 폴더 안의 `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`를 저장소 최상위에 업로드합니다.
3. 저장소 Settings → Pages → Build and deployment에서 Deploy from a branch를 선택합니다.
4. Branch를 main, 폴더를 /(root)로 지정하고 Save를 누릅니다.
5. 배포가 완료되면 표시되는 HTTPS 주소를 Galaxy S25 FE의 Chrome에서 엽니다.
6. Chrome 메뉴(⋮) → 앱 설치 또는 홈 화면에 추가를 선택합니다.

## 데이터 보관 주의
작품 데이터는 브라우저의 localStorage에 저장됩니다. 브라우저 데이터 삭제, 사이트 저장공간 초기화, 다른 기기 사용 시 데이터가 사라질 수 있으므로 TXT 백업을 권장합니다. 이 PWA는 현재 기기간 동기화를 제공하지 않습니다.
