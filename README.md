# RAG Studio - UI/UX Design

B2B 엔터프라이즈 RAG 플랫폼의 UI/UX 설계 저장소입니다.

## 📋 개요

**RAG Studio**는 문서 기반 AI 검색(Knowledge Base) + API 관리 + Workflow 자동화를 통합한 B2B SaaS 플랫폼입니다.

### 핵심 기능
- 📚 **Knowledge Spaces**: 문서, URL, DB, API, MCP를 연결한 지식 기반 구축
- 💬 **AI Chat with Citations**: 질문에 대한 답변 + 출처 표시
- 🔌 **Data Sources**: 다양한 커넥터 (PDF, PostgreSQL, S3, MCP Server 등)
- 🎯 **RAG Playground**: 검색 파라미터 테스트 환경
- 🌐 **API Gateway**: API Endpoint 관리 및 모니터링
- ⚙️ **Settings**: 조직 설정 및 통합

### 타겟 사용자
- 백엔드 개발자
- AI/RAG 운영자
- 지식관리 담당자
- CS/운영팀
- 데이터 분석가

## 📁 파일 구조

```
rag-studio-design/
├── README.md                 # 이 파일
├── index.html               # 1440px Desktop UI Mockup
├── DESIGN_SPEC.md          # 상세 설계 사양서
├── assets/                 # 아이콘, 이미지 (향후)
└── docs/                   # 추가 문서 (향후)
```

## 🎨 설계 시스템

### 색상 팔레트
- **배경**: Dark Navy (#0f1419)
- **액센트**: Soft Blue (#3b82f6)
- **상태**: Success (Green #10b981), Warning (Amber #f59e0b), Error (Red #ef4444)

### 타이포그래피
- **Display**: SF Pro Display, 32px, -0.01em tracking
- **Body**: System Font, 14px
- **Mono**: SF Mono, 12px (코드/ID)

### 레이아웃 (1440px Desktop)
- Sidebar: 170px
- Left Panel: 240px
- Right Panel: 280px
- Flexible Content Area

## 🚀 시작하기

### 1. UI Mockup 확인
`index.html` 파일을 브라우저에서 열어 인터랙티브 UI를 확인할 수 있습니다.

```bash
# 로컬 서버에서 실행 (선택사항)
python3 -m http.server 8000
# 브라우저: http://localhost:8000
```

### 2. 설계 문서 읽기
`DESIGN_SPEC.md` 파일에서:
- 제품 컨셉 및 아키텍처
- 정보 아키텍처 (IA)
- 화면별 상세 설계
- Design System 완전 스펙
- React + Tailwind 구현 샘플
- 구현 로드맵

## 🎯 주요 화면

### 1. Knowledge Space Detail (우선순위)
- **Chat 탭**: 3열 레이아웃 (Sources | Chat | Citations)
  - 좌측: Knowledge Sources 목록 + 최근 대화
  - 중앙: AI Chat 메시지 스레드
  - 우측: Source Citations Panel (출처 추적)
- **Sources 탭**: 문서/소스 관리
- **Evaluation 탭**: 답변 품질 평가
- **Settings 탭**: Space 설정

### 2. Data Sources (MCP 연결)
- 6가지 커넥터 카드 (PDF, Web, Database, Cloud, **MCP Server**, Custom)
- MCP 연결 폼:
  - Server URL
  - API Key
  - Capabilities 선택
  - Test Connection
- Active Connections 관리 테이블

### 3. RAG Playground
- 검색 파라미터 테스트
- Query 실행 및 결과 확인
- Retrieved Chunks + Score 표시

### 4. API Gateway
- Endpoint 목록 테이블
- Route, Auth, Rate Limit 설정
- 테스트 콘솔

## 📊 설계 철학

✅ **신뢰성** - AWS Console처럼 안정적이고 믿을 수 있음  
✅ **명확성** - 복잡한 기능도 구조화되고 이해하기 쉬움  
✅ **효율성** - 반복 작업이 빠르고 간단함  
✅ **확장성** - 엔터프라이즈 규모 데이터 처리 가능  
✅ **사용자 중심** - 지식관리 담당자/RAG 운영자 기준 설계  

## 🔄 구현 로드맵

| 단계 | 기간 | 목표 |
|------|------|------|
| Phase 1 | 1-2주 | Core Layout + Navigation |
| Phase 2 | 2-3주 | Knowledge Space Detail 완성 |
| Phase 3 | 2주 | Data Sources + MCP 연결 |
| Phase 4 | 2주 | RAG Playground + API Gateway |
| Phase 5 | 1주 | Polish & 성능 최적화 |

**총 예상 일정**: 8-11주

## 🛠 기술 스택 (권장)

### Frontend
```
React 18 + Vite
├── Tailwind CSS (스타일)
├── Headless UI + shadcn/ui (컴포넌트)
├── Zustand (전역 상태)
├── TanStack Query (서버 상태)
└── axios (API 클라이언트)
```

### Backend (References)
```
API Endpoints
├── /api/chat (POST) - Chat 메시지
├── /api/knowledge-spaces (CRUD) - Space 관리
├── /api/sources (CRUD) - 소스 관리
├── /api/mcp-connections (CRUD) - MCP 연결
└── /api/api-gateway/endpoints (CRUD) - API 엔드포인트
```

## 📝 주요 컴포넌트

### Layout
- `AppShell` - 전체 레이아웃 (Sidebar + Main)
- `Sidebar` - 좌측 네비게이션 (170px)
- `TopBar` - 상단 헤더
- `TwoColumnLayout` - 2열 (Main + Side)
- `ThreeColumnLayout` - 3열 (Sources | Chat | Citations)

### UI Components
- `Tab` / `TabGroup` - 탭 네비게이션
- `Card` - 정보 카드
- `Button` (Primary, Secondary, Tertiary, Danger)
- `Input`, `Select`, `Textarea` - 폼 입력
- `Table` (sortable, filterable)
- `Badge`, `Chip` - 상태 표시
- `Modal`, `Drawer` - 모달/드로어
- `Toast` - 알림

### Domain Components
- `MessageThread` - Chat 메시지
- `CitationPanel` - 출처 표시
- `SourceCard` - 데이터 소스 카드
- `ConnectorForm` - MCP/Connector 연결 폼
- `ApiEndpointTable` - API Endpoint 관리

## 💡 개발 팁

### 1. Design System 활용
- CSS 변수 기반 색상/스페이싱 정의
- 재사용 가능한 컴포넌트 라이브러리
- 명확한 계층 구조 (Display / Heading / Body / Small)

### 2. 3열 Chat 레이아웃 구현
```html
<div class="flex gap-4 h-screen">
  <aside class="w-60 bg-secondary overflow-y-auto">
    {/* Sources Panel */}
  </aside>
  <main class="flex-1 flex flex-col">
    {/* Chat Thread */}
  </main>
  <aside class="w-72 bg-secondary overflow-y-auto">
    {/* Citations Panel */}
  </aside>
</div>
```

### 3. MCP Connection 형태
```javascript
{
  id: "mcp-conn-1",
  type: "mcp",
  name: "Company Knowledge Base",
  serverUrl: "http://mcp.example.com",
  capabilities: ["resource_reading", "tool_execution"],
  status: "active",
  lastSync: "2024-06-17T10:30:00Z"
}
```

## 📖 추가 자료

- **Design Tokens**: DESIGN_SPEC.md 섹션 5
- **React 컴포넌트 샘플**: DESIGN_SPEC.md 섹션 7
- **API 스펙**: DESIGN_SPEC.md 섹션 8

## 🤝 기여

이 설계는 다음 단계로 진화합니다:
1. 피드백 수집
2. 프로토타입 개선
3. 개발팀 인수
4. 실제 구현

피드백이나 제안사항은 이슈로 등록해주세요.

## 📄 라이선스

이 설계 및 UI 컴포넌트는 팀 내부 사용 목적입니다.

## 👨‍💼 작성자

**RAG Studio Design Team**
- 설계 담당: Product Designer (Enterprise SaaS)
- 작성일: 2024-06-17

---

**마지막 업데이트**: 2024-06-17
**버전**: 1.0 (Initial Design)
