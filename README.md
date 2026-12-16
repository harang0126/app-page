# DOHAN Anniversary Cafe App

## GitHub Pages 배포
1. 압축을 풀고 `index.html`, `page1.jpg` ~ `page5.jpg` 파일을 같은 저장소 폴더에 업로드합니다.
2. GitHub 저장소의 **Settings → Pages**로 이동합니다.
3. **Deploy from a branch**를 선택하고 `main` / `/(root)`를 지정한 뒤 Save를 누릅니다.
4. 잠시 후 표시되는 GitHub Pages 주소로 접속합니다.

## 구현 내용
- 1080×1920 (9:16) 디자인 비율을 유지하며, 화면 높이가 부족하면 콘텐츠 영역만 세로 스크롤됩니다.
- 하단 ABOUT / MENU / MAP 메뉴는 앱 화면 하단에 고정됩니다.
- 메인 DOHAN 로고를 누르면 PROFILE, 각 하단 메뉴는 해당 페이지로 이동합니다.
- 서브 페이지 우측 상단 홈 버튼은 메인 화면으로 이동합니다.
- MAP은 Google Maps 임베드를 사용하고, 좌표는 36.328479, 127.4294053 (대전광역시 중구 은행동 65-5)로 설정했습니다. 중앙에 와인색 마커를 오버레이했으며 초록색 임시 지도 영역은 사용하지 않습니다.
- 지도 임베드는 인터넷 연결이 필요합니다.

## 파일
- `index.html`: 앱 화면 및 페이지 전환
- `page1.jpg` ~ `page5.jpg`: 제공된 시안 이미지
