# STUDIO MAJU 사이트

- `index.html` : 스튜디오 사이트 (홈 · 작업 · 생각 · 의뢰하기, KR/EN)
- `brief/index.html` : 플랜별 사전 질문지
- `img/` : 작업 화면 사진

## 배포 전에 채울 것
1. `index.html`에서 `hello@[도메인]`, `[관리 비용]`, `[domain]`, `[monthly fee]`를 실제 값으로 바꾸기
2. `brief/index.html`의 `FORM_ENDPOINT`에 폼 전송 서비스 주소 넣기 (비워 두면 '내용 복사하기'로 안내돼요)
3. 작업 사진을 고해상도 캡처로 바꾸기 (선택)

## 배포
정적 사이트라 빌드가 필요 없어요. 이 폴더를 그대로 GitHub 저장소에 올리고 호스팅 서비스에 연결하면 돼요.
