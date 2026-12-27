# study-hub

정적 호스팅용 개인 학습 대시보드입니다.

- `index.html` — 잠금 화면과 뷰어
- `payload/` — 비밀번호로 암호화된 콘텐츠(AES-256-GCM · PBKDF2-SHA256, 310,000회)
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png` — 홈 화면에 추가용 메타데이터

암호화된 파일은 비밀번호 없이 읽을 수 없으며, 복호화는 방문한 기기의 브라우저 안에서만 이루어집니다.
