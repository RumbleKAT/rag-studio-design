# RAG Studio - Product Design & Architecture

## 1. 제품 컨셉 요약

**RAG Studio**는 B2B 엔터프라이즈를 위한 통합 RAG (Retrieval-Augmented Generation) 플랫폼입니다.

### 핵심 가치
- **Knowledge Management**: NotebookLM 스타일의 문서 기반 AI 대화
- **API Orchestration**: AWS API Gateway 유사의 엔드포인트 관리
- **Workflow Automation**: n8n/Step Functions 유사의 No-code workflow 빌더

### 주요 사용자
- 지식관리 담당자 (Knowledge Space 중심 작업)
- 백엔드 개발자 (API 관리, integration)
- CS/운영팀 (일상적 쿼리, 리포트)
- 데이터 분석가 (인사이트 추출)

### 설계 철학
1. **신뢰성** - AWS Console처럼 안정적이고 믿을 수 있어야 함
2. **명확성** - 복잡한 기능도 구조화되고 이해하기 쉬워야 함
3. **효율성** - 반복적인 작업이 빠르고 간단해야 함
4. **확장성** - 엔터프라이즈 규모의 데이터 처리 가능

---

## 2. Information Architecture (IA)

### 메인 네비게이션 (좌측 사이드바)

```
RAG Studio
├─ 📊 Overview           - 전체 대시보드 (핵심 메트릭)
├─ 📚 Knowledge Spaces   - 모든 Knowledge Space 관리 (우선순위 영역)
├─ 📁 Data Sources       - 데이터 소스 연결 및 관리 (MCP 포함)
├─ 🔬 RAG Playground    - 테스트 및 프로토타이핑
├─ 🔌 API Gateway       - API 엔드포인트 관리
└─ ⚙️  Settings          - 조직 설정
```

---

## 3. Knowledge Space Detail 화면 상세 설계

### 3.1 화면 구조

```
┌──────────────────────────────────────────────────────────────────┐
│ [Sidebar] │ [TopBar: "Knowledge Spaces" | ← Back | + New Space]  │
├──────────────────────────────────────────────────────────────────┤
│           │ [KS Header: Title, Meta, Status]                     │
│           ├──────────────────────────────────────────────────────┤
│           │ [Tab Nav: Chat | Sources | Evaluation | Settings]    │
│           ├──────────────────────────────────────────────────────┤
│           │                                                      │
│           │ [Chat Tab - 3 Column Layout]                        │
│           │                                                      │
│           │ ┌─────────┬──────────────────┬─────────┐             │
│           │ │ Sources │   Chat Area      │Citations│             │
│           │ │ (240px) │   (Flexible)     │ (280px) │             │
│           │ │         │                  │         │             │
│           │ │ • Docs  │ Message Thread   │Sources  │             │
│           │ │ • URLs  │ + Input Field    │+ Scores │             │
│           │ │ • DBs   │                  │         │             │
│           │ └─────────┴──────────────────┴─────────┘             │
│           │                                                      │
│           │ [Sources Tab - Document Management]                 │
│           │ [Evaluation Tab - Quality Metrics]                  │
│           │ [Settings Tab - Configuration]                      │
│           │                                                      │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 Chat 탭 상세 설명

#### Left Panel: Sources (240px)
**목적**: 현재 Knowledge Space의 소스 빠른 참조
- **Knowledge Sources 섹션**
  - 업로드된 문서 목록 (Document Card)
  - 각 카드: 이름, 타입 아이콘, Chunk 수, 용량
  - 호버 시 highlight (상호작용성)
  - 클릭 시 해당 문서 상세 정보 표시
  
- **Quick Actions 섹션**
  - "+ Add Source" 버튼
  - "+ New Query" 버튼 (대화 초기화)

**스타일**: Dark background (--bg-secondary), subtle borders, hover effects

#### Center Panel: Chat Area (Flexible)
**목적**: AI와의 주요 상호작용 공간
- **Message Thread**
  - User Message: 오른쪽 정렬, accent blue background
  - Assistant Message: 왼쪽 정렬, secondary background
  - 각 메시지: Avatar, Timestamp(옵션), Content
  - Assistant 메시지는 citation chips 표시
  
- **Citation Chips**
  - 답변 하단에 source indicator
  - 형식: 📄 filename.pdf
  - 클릭 시 오른쪽 패널의 해당 citation으로 스크롤
  - 호버 시 document preview 토폴팁
  
- **Chat Input Area** (Bottom fixed)
  - Textarea (multiline 지원, max-height: 100px)
  - Send button (Primary CTA)
  - 옵션: File upload, Voice input (향후)
  - 명확한 placeholder text

#### Right Panel: Citations (280px)
**목적**: Answer에 대한 source tracking 및 검증
- **Sources for This Answer** 헤더
- **Citation Items** (Scrollable)
  - 각 항목: Source name, Relevance score, Snippet preview
  - Score는 색상 코드 (Green for 80%+, Yellow for 60-80%, 등)
  - Snippet은 2줄까지만 표시 (overflow ellipsis)
  - 클릭 시 full content modal 또는 expanded view
  - Source를 클릭하면 해당 문서로 이동 (Sources 탭)

**상호작용**:
- Citation chip을 클릭하면 오른쪽 패널 해당 항목으로 scroll
- Right panel의 source를 클릭하면 Sources 탭으로 이동

### 3.3 Sources 탭

**목적**: Knowledge Space에 포함된 모든 데이터 소스 관리

**구성**:
1. **Data Source Table**
   - 컬럼: Name | Type | Status | Chunks | Last Synced | Actions
   - 상태: ✓ Indexed, ⊙ Syncing, ⚠ Error, ✗ Failed
   - 각 행 호버 시 highlight
   - 액션: Edit, Delete, Refresh, Details
   
2. **Add Source Button**
   - 클릭 시 modal: PDF, Markdown, URL, S3, DB, API, MCP, 등
   - 각 소스 타입별 설정 폼

---

### NEW: 3.6 Data Sources 페이지 (MCP 연결 포함)

**목적**: 조직 전체의 모든 데이터 소스 타입 관리 및 커넥션 설정

**구성**:
1. **커넥터 카드 그리드**
   - Document: PDF, Markdown, Web URL
   - Database: PostgreSQL, MySQL, MongoDB
   - Cloud: S3, Google Drive, Notion
   - API: REST API, GraphQL
   - **MCP (Model Context Protocol)**: MCP Server 연결
   - Custom: Custom Connector

2. **각 커넥터 카드 상세**
   - 아이콘, 이름, 설명
   - Connection status (Connected/Disconnected)
   - 최근 사용 시간
   - "Configure" 또는 "Add" 버튼

3. **MCP Server 연결 폼**
   - Server URL
   - API Key / Authentication 방식
   - Capabilities 확인
   - Test Connection 버튼
   - Save & Enable 버튼

4. **활성 커넥션 목록**
   - 테이블: Name | Type | Status | Last Used | Actions
   - 각 연결의 메타정보 표시 (Chunks indexed, Last sync)
   - 연결 편집, 비활성화, 삭제 가능

### 3.4 Evaluation 탭 (향후 확장)

**목적**: Knowledge Space의 답변 품질 평가 (Phase 2)

### 3.5 Settings 탭

**목적**: Knowledge Space 설정 및 고급 옵션

**구성**:
1. **Basic Info**
   - Name, Description, Tags
   
2. **Indexing Settings**
   - Embedding model (OpenAI, Cohere, Local)
   - Chunking strategy (size, overlap)
   - Reranker model
   
3. **Sync Settings**
   - Sync schedule
   - Auto-refresh enabled
   
4. **Danger Zone**
   - Delete Knowledge Space

---

## 4. 핵심 컴포넌트 목록

### 레이아웃 컴포넌트
```
layouts/
├── AppShell              - 최상위 레이아웃 (Sidebar + Main)
├── Sidebar              - 좌측 네비게이션
├── TopBar               - 상단 헤더
├── ContentArea          - 메인 콘텐츠 영역
├── TwoColumnLayout      - Main + Right panel
├── ThreeColumnLayout    - Left + Main + Right (Chat)
└── TabLayout            - Tab navigation + Content
```

### 기본 UI 컴포넌트
```
components/ui/
├── Button               - CTA button (Primary, Secondary, Danger)
├── Input                - Text input, Textarea
├── Tab                  - Tab item + TabGroup
├── Card                 - Container card
├── Badge                - Status badge (Success, Warning, Error)
├── Chip                 - Tag/dismissible chip
├── Table                - Data table (sortable, filterable)
├── Modal                - Dialog
├── Drawer               - Side drawer panel
├── Tooltip              - Hover tooltip
├── Toast                - Notification
├── Avatar               - User/assistant avatar
├── Icon                 - SVG icons
└── Spinner              - Loading indicator
```

### 도메인 컴포넌트
```
components/domain/
├── KnowledgeSpaceCard         - KS 카드 (목록 화면)
├── KnowledgeSpaceHeader       - KS 메타 정보 (상단)
├── SourceItem                 - 소스 목록 항목
├── SourceCard                 - 소스 타입 카드 (추가 화면)
├── MessageThread              - Chat 메시지 목록
├── Message                    - 개별 메시지 (User/Assistant)
├── CitationChip               - Citation 표시
├── CitationPanel              - 우측 Citation 패널
├── ChatInput                  - Chat 입력 필드
├── DataSourceTable            - 소스 관리 테이블
├── MCPConnectionForm          - MCP 서버 연결 폼
└── MetricCard                 - 메트릭 표시
```

---

## 5. Design System

### 색상 팔레트

```css
:root {
  /* Primary Background */
  --bg-primary: #0f1419;        /* Main page background */
  --bg-secondary: #1a1f2e;      /* Cards, panels */
  --bg-tertiary: #252d3d;       /* Hover states, accents */
  --bg-hover: #2d3548;          /* Interactive hover */
  
  /* Text Colors */
  --text-primary: #e4e6eb;      /* Main text */
  --text-secondary: #a0a8b8;    /* Secondary text */
  --text-muted: #6b7280;        /* Disabled, muted */
  
  /* Accent Colors */
  --accent-primary: #3b82f6;    /* Primary action (Soft Blue) */
  --accent-secondary: #60a5fa;  /* Secondary accent */
  --accent-hover: #2563eb;      /* Hover state */
  
  /* Status Colors */
  --status-success: #10b981;    /* Green */
  --status-warning: #f59e0b;    /* Amber */
  --status-error: #ef4444;      /* Red */
  --status-info: #3b82f6;       /* Blue (same as accent) */
  
  /* Borders */
  --border-subtle: #374151;     /* Subtle borders */
  --border-base: #4b5563;       /* Standard borders */
  
  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.25);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.35);
  --shadow-lg: 0 10px 25px rgba(0,0,0,0.4);
}
```

**색상 사용 원칙**:
- Accent는 최대 2곳 (primary CTA + citation/highlight)
- Status colors는 semantic하게 (success=초록, error=빨강, 등)
- 배경은 3 단계 (primary, secondary, tertiary) 사용
- 텍스트는 contrast 4.5:1 이상 유지

### 타이포그래피

```css
/* Display (페이지 제목, 큰 헤딩) */
font-size: 32px;
font-weight: 600;
line-height: 1.2;
letter-spacing: -0.01em;
font-family: 'SF Pro Display', -apple-system, system-ui, sans-serif;

/* Heading (섹션 제목, Tab) */
font-size: 20px;
font-weight: 600;
line-height: 1.4;
letter-spacing: -0.005em;

/* Body (본문, 메시지) */
font-size: 14px;
font-weight: 400;
line-height: 1.5;
letter-spacing: 0;

/* Small (라벨, 헬퍼 텍스트) */
font-size: 13px;
font-weight: 400;
line-height: 1.5;

/* Caption (메타 정보, 날짜) */
font-size: 12px;
font-weight: 400;
line-height: 1.4;

/* Mono (코드, ID) */
font-size: 12px;
font-weight: 400;
line-height: 1.6;
font-family: 'SF Mono', Menlo, Monaco, monospace;
```

**타이포그래피 규칙**:
- Display (≥32px): letter-spacing -0.01em
- ALL CAPS: letter-spacing 0.06em 이상
- 최대 3 font weights 사용 (400, 500, 600)
- 본문 max-width 65ch

### 스페이싱 (8px 기준 그리드)

```
xs:  4px   (tight spacing)
sm:  8px   (default)
md:  12px  (medium)
lg:  16px  (comfortable)
xl:  24px  (spacious)
2xl: 32px  (very spacious)
```

### 컴포넌트 스펙

#### Button
- **Sizes**: sm (32px), md (40px), lg (48px)
- **Variants**: Primary (blue), Secondary (gray), Danger (red), Ghost (transparent)
- **States**: default, hover, active, disabled, loading
- **Padding**: 8-16px horizontal, 10-14px vertical

#### Input
- **Sizes**: sm (32px), md (40px), lg (48px)
- **Border**: 1px solid --border-base
- **Focus**: blue glow (0 0 0 3px rgba(59, 130, 246, 0.1))
- **States**: default, focus, error, disabled

#### Card
- **Background**: --bg-secondary
- **Border**: 1px solid --border-subtle
- **Radius**: 8px
- **Padding**: 16px
- **Hover**: border-color --border-base

#### Badge
- **Sizes**: sm (12px), md (14px)
- **Variants**: success (green), warning (amber), error (red), info (blue), neutral (gray)
- **Padding**: 4-8px horizontal, 2-4px vertical

#### Table
- **Header**: --bg-secondary, uppercase labels, 0.05em letter-spacing
- **Rows**: striped (hover --bg-secondary)
- **Border**: 1px solid --border-subtle
- **Padding**: 12px per cell

---

## 6. React + Tailwind 컴포넌트 구조

### 프로젝트 구조

```
src/
├── components/
│   ├── ui/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Tab.jsx
│   │   ├── Table.jsx
│   │   ├── Card.jsx
│   │   ├── Badge.jsx
│   │   ├── Modal.jsx
│   │   └── ... (other primitives)
│   │
│   ├── layout/
│   │   ├── AppShell.jsx
│   │   ├── Sidebar.jsx
│   │   ├── TopBar.jsx
│   │   ├── ContentArea.jsx
│   │   └── ThreeColumnLayout.jsx
│   │
│   └── domain/
│       ├── KnowledgeSpaceHeader.jsx
│       ├── MessageThread.jsx
│       ├── ChatInput.jsx
│       ├── CitationPanel.jsx
│       ├── SourcePanel.jsx
│       ├── DataSourceTable.jsx
│       └── ... (other domain components)
│
├── hooks/
│   ├── useKnowledgeSpace.js
│   ├── useChat.js
│   └── useCitations.js
│
├── pages/
│   ├── KnowledgeSpaces/
│   │   ├── index.jsx
│   │   └── Detail.jsx
│   ├── Dashboard.jsx
│   └── ... (other pages)
│
├── types/
│   ├── index.ts
│   └── KnowledgeSpace.ts
│
├── api/
│   ├── client.js
│   ├── knowledgeSpaces.js
│   └── chat.js
│
├── stores/
│   ├── useStore.js (Zustand/Jotai)
│   └── chat.js
│
└── App.jsx
```

### 샘플 컴포넌트 구현

#### ChatMessage.jsx
```jsx
// components/domain/ChatMessage.jsx
export function ChatMessage({ message, onCitationClick }) {
  const isUser = message.role === 'user';
  
  return (
    <div className={`flex gap-3 ${isUser ? 'justify-end' : ''}`}>
      <div className={`flex-shrink-0 w-7 h-7 rounded flex items-center justify-center text-xs font-medium ${
        isUser 
          ? 'bg-blue-500 text-white' 
          : 'bg-slate-700 text-blue-400'
      }`}>
        {isUser ? 'You' : 'AI'}
      </div>
      
      <div className={isUser ? 'max-w-lg' : 'max-w-2xl'}>
        <div className={`px-4 py-3 rounded-lg ${
          isUser
            ? 'bg-blue-500 text-white'
            : 'bg-slate-800 border border-slate-700 text-slate-100'
        }`}>
          {message.content}
        </div>
        
        {message.citations && (
          <div className="flex gap-2 mt-2 flex-wrap">
            {message.citations.map((cite, i) => (
              <button
                key={i}
                onClick={() => onCitationClick(cite)}
                className="inline-flex items-center gap-1 px-2 py-1 text-xs rounded bg-blue-500/10 border border-blue-500/30 text-blue-400 hover:border-blue-500 transition"
              >
                📄 {cite.name}
              </button>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
```

#### MessageThread.jsx
```jsx
// components/domain/MessageThread.jsx
import { ChatMessage } from './ChatMessage';

export function MessageThread({ messages, selectedCitation, onCitationClick }) {
  return (
    <div className="flex-1 overflow-y-auto px-6 py-4 flex flex-col gap-4">
      {messages.map((msg, i) => (
        <ChatMessage 
          key={i} 
          message={msg} 
          onCitationClick={onCitationClick}
          highlighted={selectedCitation?.id === msg.id}
        />
      ))}
    </div>
  );
}
```

#### CitationPanel.jsx
```jsx
// components/domain/CitationPanel.jsx
export function CitationPanel({ citations, selectedId }) {
  return (
    <div className="w-80 bg-slate-800 border-l border-slate-700 flex flex-col overflow-hidden">
      <div className="px-4 py-3 border-b border-slate-700">
        <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider">
          Sources for this answer
        </h3>
      </div>
      
      <div className="flex-1 overflow-y-auto px-4 py-3 space-y-2">
        {citations.map((cite) => (
          <div
            key={cite.id}
            className={`p-3 rounded border cursor-pointer transition ${
              selectedId === cite.id
                ? 'bg-slate-700/50 border-blue-500 text-slate-100'
                : 'bg-slate-700/20 border-slate-700 text-slate-300 hover:border-slate-600'
            }`}
          >
            <div className="font-medium text-sm mb-1">{cite.name}</div>
            <span className="inline-block px-2 py-0.5 text-xs rounded bg-green-500/15 text-green-400 mb-2">
              Relevance: {cite.score}%
            </span>
            <p className="text-xs text-slate-400 line-clamp-2">
              {cite.snippet}
            </p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

#### KnowledgeSpaceDetail.jsx (Main Page)
```jsx
// pages/KnowledgeSpaces/Detail.jsx
import { useState } from 'react';
import { AppShell } from '@/components/layout/AppShell';
import { KnowledgeSpaceHeader } from '@/components/domain/KnowledgeSpaceHeader';
import { MessageThread } from '@/components/domain/MessageThread';
import { ChatInput } from '@/components/domain/ChatInput';
import { CitationPanel } from '@/components/domain/CitationPanel';
import { SourcePanel } from '@/components/domain/SourcePanel';
import { Tab } from '@/components/ui/Tab';

export function KnowledgeSpaceDetail() {
  const [activeTab, setActiveTab] = useState('chat');
  const [messages, setMessages] = useState([]);
  const [selectedCitation, setSelectedCitation] = useState(null);
  
  const handleSendMessage = async (text) => {
    // Add user message
    setMessages(prev => [...prev, { role: 'user', content: text }]);
    
    // Fetch assistant response
    const response = await fetch('/api/chat', {
      method: 'POST',
      body: JSON.stringify({ text })
    });
    const data = await response.json();
    
    // Add assistant message with citations
    setMessages(prev => [...prev, {
      role: 'assistant',
      content: data.content,
      citations: data.citations
    }]);
  };
  
  return (
    <AppShell>
      <div className="flex-1 flex flex-col bg-slate-900">
        <KnowledgeSpaceHeader />
        
        {/* Tabs */}
        <div className="flex border-b border-slate-700 bg-slate-800">
          {['chat', 'sources', 'evaluation', 'settings'].map(tab => (
            <Tab
              key={tab}
              active={activeTab === tab}
              onClick={() => setActiveTab(tab)}
            >
              {tab.charAt(0).toUpperCase() + tab.slice(1)}
            </Tab>
          ))}
        </div>
        
        {/* Content */}
        <div className="flex-1 overflow-hidden">
          {activeTab === 'chat' && (
            <div className="flex h-full gap-0">
              <SourcePanel />
              
              <div className="flex-1 flex flex-col">
                <MessageThread 
                  messages={messages}
                  onCitationClick={setSelectedCitation}
                />
                <ChatInput onSend={handleSendMessage} />
              </div>
              
              <CitationPanel citations={selectedCitation?.citations || []} />
            </div>
          )}
          
          {activeTab === 'sources' && <SourcesTab />}
          {activeTab === 'evaluation' && <EvaluationTab />}
          {activeTab === 'settings' && <SettingsTab />}
        </div>
      </div>
    </AppShell>
  );
}
```

---

## 7. 구현 로드맵

### Phase 1: Core Layout & Navigation (1-2주)
- [ ] AppShell + Sidebar + TopBar
- [ ] Tab navigation component
- [ ] Responsive layout (1440px desktop)

### Phase 2: Knowledge Space Detail (2-3주)
- [ ] MessageThread component with citations
- [ ] ChatInput component
- [ ] Message API integration
- [ ] Source Panel + Citation display

### Phase 3: Data Sources & MCP (2주)
- [ ] Data source connector cards
- [ ] MCP Server connection UI
- [ ] Connection management (add/edit/delete)
- [ ] Status monitoring

### Phase 4: Supporting Features (2주)
- [ ] RAG Playground (간단한 테스트 UI)
- [ ] API Gateway (엔드포인트 관리)
- [ ] Overview Dashboard (핵심 메트릭)

### Phase 5: Polish & Performance (1주)
- [ ] Performance optimization
- [ ] Error handling & loading states
- [ ] Accessibility (a11y)

---

## 8. Design Tokens (Tailwind Config)

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        bg: {
          primary: '#0f1419',
          secondary: '#1a1f2e',
          tertiary: '#252d3d',
          hover: '#2d3548',
        },
        text: {
          primary: '#e4e6eb',
          secondary: '#a0a8b8',
          muted: '#6b7280',
        },
        accent: {
          primary: '#3b82f6',
          secondary: '#60a5fa',
          hover: '#2563eb',
        },
        status: {
          success: '#10b981',
          warning: '#f59e0b',
          error: '#ef4444',
        },
      },
      spacing: {
        xs: '4px',
        sm: '8px',
        md: '12px',
        lg: '16px',
        xl: '24px',
        '2xl': '32px',
      },
      boxShadow: {
        sm: '0 1px 2px rgba(0,0,0,0.25)',
        md: '0 4px 6px rgba(0,0,0,0.35)',
        lg: '0 10px 25px rgba(0,0,0,0.4)',
      },
      borderRadius: {
        DEFAULT: '6px',
        lg: '8px',
        full: '12px',
      },
    },
  },
};
```

---

## 9. API 스펙

### Chat API
```
POST /api/chat
Request: { knowledgeSpaceId, message, topK, reranker }
Response: {
  content: string,
  citations: [
    { id, name, score, snippet, source }
  ],
  metadata: { latency, tokensUsed }
}
```

### Knowledge Spaces API
```
GET /api/knowledge-spaces
GET /api/knowledge-spaces/:id
POST /api/knowledge-spaces
PATCH /api/knowledge-spaces/:id
DELETE /api/knowledge-spaces/:id
```

### Sources API
```
GET /api/knowledge-spaces/:id/sources
POST /api/knowledge-spaces/:id/sources
DELETE /api/knowledge-spaces/:id/sources/:sourceId
```

---

## 10. 성능 최적화

- **Lazy loading**: 탭 콘텐츠, 메시지 스레드
- **Virtualization**: 긴 테이블, 메시지 목록
- **Debouncing**: 채팅 입력, 검색
- **Caching**: 지식 공간 메타, 소스 목록
- **Code splitting**: 각 주요 페이지별

---

## 11. 접근성 (Accessibility)

- WCAG 2.1 AA 준수
- Semantic HTML (nav, main, section, etc)
- ARIA labels for interactive elements
- Keyboard navigation (Tab, Enter, Escape)
- Color contrast 4.5:1 (body), 3:1 (large text)
- Focus indicators visible

---

## 12. 향후 확장 기능

### 단기 (1-2개월)
- Knowledge Space Detail (완성)
- Data Source Connectors + MCP (완성)
- RAG Playground (기본 UI)
- API Gateway 관리

### 중기 (2-3개월)
- Overview Dashboard (핵심 메트릭)
- 고급 Source 관리 (sync scheduling, health check)

### 장기 (4개월 이후)
- Workflow Builder (추가 요청 시)
- 고급 분석 (cost breakdown, latency analysis)
- 멀티유저 collaboration
- 3rd party integrations

---

## 13. 설계 철학 (재확인)

✅ **신뢰성** - AWS Console처럼 안정적이고 믿을 수 있음
✅ **명확성** - 복잡한 기능도 구조화되고 이해하기 쉬움
✅ **효율성** - 반복 작업이 빠르고 간단함
✅ **간결성** - 불필요한 장식 제거, 핵심만 집중
✅ **확장성** - 엔터프라이즈 규모 데이터 처리 가능

---

# 최종 요약

## 🎯 RAG Studio - 간결한 설계

**Workflows와 Monitoring 제거**로 핵심에만 집중한 설계입니다.

### 📁 네비게이션 (6개 주요 페이지)
1. **Overview** - 대시보드 (핵심 메트릭)
2. **Knowledge Spaces** - 문서 기반 AI 대화 (우선순위)
3. **Data Sources** - 커넥터 관리 + MCP 연결
4. **RAG Playground** - 테스트 환경
5. **API Gateway** - API 엔드포인트 관리
6. **Settings** - 조직 설정

### 💡 핵심 기능
- **Knowledge Space Detail**: 3열 레이아웃 (Sources | Chat | Citations)
- **Data Source Connectors**: 6가지 커넥터 + MCP 지원
- **MCP Server Connection**: 폼 기반 설정, 테스트 기능

### 🎨 Design System
- **Color**: Dark Navy (#0f1419) + Soft Blue accent (#3b82f6)
- **Typography**: System fonts, 명확한 계층
- **Layout**: 1440px 기준 (170px sidebar + responsive)

### 📊 생성 파일
- `index.html` - 1440px 완성도 높은 UI mockup
- `DESIGN_SPEC.md` - 상세 설계 문서 (13개 섹션)

---
