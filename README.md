# Decision SaaS Frontend

내부용 의사결정 SaaS 프론트엔드 애플리케이션

## 설치 및 실행

```bash
# 의존성 설치
npm install

# 개발 서버 실행 (Mock 모드)
npm run dev

## 디렉토리 구조

```
front/
├── public/
│   └── mock/                      # Mock JSON 데이터
│       ├── evaluation.create.json
│       ├── report-p-abc.json
│       ├── report-p-def.json
│       ├── report-p-ghi.json
│       ├── chat.send-p-abc.json
│       ├── chat.send-p-def.json
│       └── chat.send-p-ghi.json
├── src/
│   ├── components/                # 재사용 컴포넌트
│   │   ├── Accordion.jsx
│   │   ├── Banner.jsx
│   │   ├── Button.jsx
│   │   ├── Card.jsx
│   │   ├── ChatDrawer.jsx
│   │   ├── Chip.jsx
│   │   ├── Drawer.jsx
│   │   ├── MultiFileUpload.jsx
│   │   ├── ProgressBar.jsx
│   │   ├── SingleFileUpload.jsx
│   │   └── Skeleton.jsx
│   ├── lib/
│   │   └── api.js                 # API/Mock 데이터 레이어
│   ├── pages/
│   │   ├── UploadPage.jsx
│   │   └── ReportPage.jsx
│   ├── App.jsx                    # 메인 앱
│   ├── main.jsx                   # 진입점
│   ├── router.js                  # 해시 라우터
│   ├── state.js                   # 전역 상태
│   └── index.css                  # 디자인 토큰 & 글로벌 스타일
├── index.html
├── package.json
└── vite.config.js
```
