[전문가계부 모바일 웹앱(PWA) 배포 및 설치 안내]

1. 이 폴더(mobile_pwa)에 들어 있는 파일 4개:
   - index.html
   - manifest.webmanifest
   - icon.svg
   - sw.js

2. 무료 정적 호스팅(GitHub Pages / Cloudflare Pages 등)에 올리는 방법:
   - GitHub에 새 Public 저장소를 만들고 위 4개 파일을 그대로 업로드합니다.
   - 저장소 Settings -> Pages -> Branch: main / root 선택 후 Save하면
     https://<아이디>.github.io/<저장소이름>/ 주소가 생성됩니다.
   - (참고) 서버에는 빈 프로그램 화면만 올라가며, 가계부 내역은 각 사용자의 스마트폰 브라우저 내부(IndexedDB)에만 저장됩니다.

3. 스마트폰에서 앱처럼 설치(홈 화면에 추가)하는 방법:
   - 아이폰(Safari): 생성된 https:// 주소로 접속 -> 하단 [공유(□↑)] 버튼 -> [홈 화면에 추가]
   - 안드로이드(Chrome): 생성된 https:// 주소로 접속 -> 우측 상단 [⋮] 메뉴 -> [홈 화면에 추가] 또는 [앱 설치]
   - 한 번 접속하면 오프라인 상태에서도 앱이 실행됩니다.

4. PC <-> 모바일 데이터 이동:
   - 우측/하단 메뉴의 [백업 · 복원] -> [JSON 백업 다운로드] / [JSON 백업 복원]을 이용하세요.
