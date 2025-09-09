# AI Chat Project

## 개요
AI API를 활용한 채팅 프로젝트입니다.  
두 가지 형태의 채팅 인터페이스를 제공합니다:
- **Quick Widget**: 플로팅 버튼 형태의 챗 위젯
- **Full Chat**: 전체 화면 채팅 인터페이스

## 🚀 주요 기능

### 맞춤 답변 시스템
- 특정 질문에 대한 맞춤 답변
- 일반 질문에 대한 AI 답변

### 두 가지 인터페이스
1. **Quick Widget**
   - 플로팅 버튼으로 챗 위젯 열기/닫기
   - 라이브 서버에서 실행 가능
   - 반응형 디자인 지원

2. **Full Chat**
   - 전체 화면 채팅 인터페이스
   - 라이브 서버에서 실행 가능
   - 직관적이고 깔끔한 UI/UX

## 📁 프로젝트 구조
서버 (Node.js, Express) + 클라이언트 (HTML, CSS, JS)로 구성되어 있습니다.

### 1. 의존성 설치
```bash
npm install
```

### 2. 환경변수 설정
환경변수 파일을 생성하고 필요한 설정을 추가하세요.

### 3. 서버 실행
```bash
node server.js
```

### 4. 클라이언트 실행
- **Quick Widget**: `public/quick-widget/index.html`을 라이브서버로 열기
- **Full Chat**: `public/full-chat/index.html`을 라이브서버로 열기

## 🔧 기술 스택

### Backend
- **Node.js** - 서버 런타임
- **Express.js** - 웹 프레임워크
- **AI API 클라이언트** - AI 서비스 연동
- **CORS** - 크로스 오리진 요청 처리
- **dotenv** - 환경변수 관리

### Frontend
- **HTML5** - 마크업
- **CSS3** - 스타일링
- **JavaScript (ES6+)** - 클라이언트 로직
- **Bootstrap Icons** - 아이콘
- **Pretendard** - 웹폰트

## 🎯 API 엔드포인트

### POST `/api/chat`
챗봇과 대화하는 메인 엔드포인트입니다.

**요청:**
```json
{
  "message": "안녕하세요"
}
```

**응답:**
```json
{
  "reply": "안녕하세요! 무엇을 도와드릴까요?"
}
```

## 📝 개발 과정

- AI API 연동 및 테스트
- Express 기반 API 서버 구축
- 두 가지 형태의 채팅 UI 구현 (위젯/풀스크린)
- 맞춤 응답 시스템 적용
- 개발 환경 호환성 확보 (CORS 설정)

## 🤝 프로젝트 설명

이 프로젝트는 실험적 프로젝트 목적으로 제작되었습니다.
- 특별한 질문들에 대한 답변은 하드코딩되어 있습니다.
- 일반적인 질문들은 AI가 처리합니다.

## 📄 라이선스

이 프로젝트는 개인 프로젝트로 개발된 프로토타입입니다.
