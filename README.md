# DOHAN 1주년 기념 카페 앱

- 디자인 기준: 1080 × 1920 (9:16)
- 화면 폭에 맞춰 비율대로 축소하며, 이미지 자체는 자르거나 찌그러뜨리지 않습니다.
- PROFILE / ABOUT처럼 1920px보다 긴 이미지는 1080px 기준 원본 비율을 유지한 채 앱 내부에서 세로 스크롤됩니다.
- MAP의 초록색 영역 위에 실제 지도를 겹쳐 크로마키가 보이지 않게 했습니다.
- 장소: 세모네모, 대전광역시 중구 대종로480번길 53, 3층 (은행동 65-5)
- 지도 좌표: 36.328479, 127.4294053
- 마커 색상: 와인색 #71343d
- 지도 이동, 휠/더블클릭 확대, +/− 버튼 및 세로 슬라이더 확대/축소 지원

## 페이지 이동
- 메인 화면의 DOHAN 로고 → PROFILE
- ABOUT → INVITATION
- MENU → MENU
- MAP → 지도
- 하위 페이지 우측 상단 HOME → 메인 화면

## GitHub Pages 배포
1. 저장소 최상위에 `index.html`과 `assets` 폴더를 업로드합니다.
2. GitHub 저장소 Settings → Pages로 이동합니다.
3. Build and deployment에서 Deploy from a branch를 선택합니다.
4. Branch `main`, Folder `/ (root)`를 선택하고 Save합니다.

지도 타일은 인터넷 연결이 필요합니다. OpenStreetMap 저작자 표시는 제거하지 마세요.
\n- 하단 ABOUT / MENU / MAP 선택 바는 화면 하단에 고정되어 페이지 스크롤 중에도 계속 표시됩니다.\n
## Google 지도 통일
- 웹/앱의 MAP 영역은 모두 Google Maps를 사용합니다.
- 지도 프레임은 MAP 디자인의 초록색 크로마키 사각형에 맞춰 `left:96px; top:248px; width:744px; height:810px`로 배치되어 있습니다.
- 기본 Google 지도는 API 키 없이 주소 검색 iframe으로 표시되며, Google 지도 자체의 이동/확대/축소 UI를 사용할 수 있습니다.
- 와인색 커스텀 마커를 표시하려면 Google Maps JavaScript API 키가 필요합니다.

### 와인색 마커 활성화
1. Google Cloud Console에서 프로젝트를 만들고 Maps JavaScript API를 활성화합니다.
2. API 키를 발급하고 웹사이트 HTTP referrer 제한을 GitHub Pages 도메인으로 설정합니다.
3. `index.html`에서 `YOUR_GOOGLE_MAPS_API_KEY`를 발급받은 키로 교체합니다.
4. 저장소에 커밋/푸시하면 커스텀 와인색 마커가 표시됩니다.

주의: 브라우저에 전달되는 API 키는 완전히 비밀로 둘 수 없습니다. 반드시 HTTP referrer 제한과 API 제한을 설정하세요.


## MAP 초록색 영역 정밀 정렬
`assets/map-base.webp`(1080×1920)에서 초록색 크로마키 영역의 실제 픽셀 경계를 이미지 분석으로 확인해 지도 프레임을 동일하게 맞췄습니다.
- left: 114px
- top: 291px
- width: 862px
- height: 940px
- border-radius: 54px
기본 지도 iframe이 먼저 표시되며, API 키를 설정하면 Google Maps JavaScript 지도로 전환되어 와인색 커스텀 마커가 표시됩니다.
