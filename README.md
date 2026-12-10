# VOIDFALL

현실적인 지구 배경의 1인칭 스카이다이빙 게임 소개 페이지입니다. 정적 HTML/CSS/JavaScript 프로젝트로, 별도 빌드·서버·API 키가 필요하지 않습니다.

## 실행
`index.html`을 Chrome 등 브라우저에서 열거나 VS Code Live Server로 실행합니다.

## GitHub Pages 공개
1. ZIP을 압축 해제합니다.
2. GitHub에서 공개 저장소를 생성합니다.
3. 압축 해제한 폴더 **안의 파일과 assets 폴더**를 저장소 최상위에 업로드합니다. `index.html`이 저장소 루트에 있어야 합니다.
4. 저장소 Settings → Pages → Build and deployment에서 Deploy from a branch를 선택합니다.
5. 브랜치는 실제 기본 브랜치(일반적으로 main), 폴더는 /(root)를 선택하고 Save합니다.
6. Pages 설정에 표시되는 공개 주소를 엽니다.

## 구성
- index.html: 페이지 구조 및 한국어 문구
- style.css: 반응형 UI, 스크롤 및 등장 효과
- script.js: 스크롤 장면 전환, 메뉴, 갤러리, 이미지 감상
- assets/images/: 직접 생성한 콘셉트 이미지 4종 및 6K 확대 버전
- .nojekyll: 정적 파일 그대로 게시

모든 경로는 상대 경로입니다. 외부 라이브러리나 외부 글꼴 다운로드는 사용하지 않습니다. 한글은 시스템의 Pretendard, Noto Sans KR, 맑은 고딕 등의 설치 상태에 따라 표시됩니다.

## 에셋 안내
사진처럼 표현한 AI 생성 콘셉트 이미지이며 실제 촬영 사진이나 실제 게임 스크린샷은 아닙니다. 원본 1672×941과 Lanczos 확대 6688×3764(약 6K) WebP 파일을 함께 제공합니다. 확대본은 원본의 세부 정보를 새로 복원한 네이티브 6K가 아닙니다. 미리보기는 이미지 전환과 확대 효과로 구성되며 실제 동영상이 아닙니다. 실제 게임 플레이·다운로드 기능은 포함하지 않습니다.
