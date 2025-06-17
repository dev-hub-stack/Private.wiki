# aJornada Component Interaction Diagrams

## Component Flow Analysis

This document provides detailed component interaction diagrams showing how the aJornada platform components communicate and process data.

## 1. User Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend API
    participant D as Database
    participant J as JWT Service

    U->>F: Login Request
    F->>B: POST /auth/login
    B->>D: Validate User Credentials
    D-->>B: User + Organization Data
    B->>J: Generate JWT Token
    J-->>B: Signed Token (userId, orgId, role)
    B-->>F: Login Response + Token
    F->>F: Store Token in Local Storage
    F-->>U: Redirect to Dashboard

    Note over F,B: All subsequent requests include JWT in header
    F->>B: API Request + Authorization Header
    B->>J: Validate JWT Token
    J-->>B: Decoded Claims (userId, orgId, role)
    B->>B: Apply Organization Scoping
    B->>D: Query with WHERE organizationId = ?
    D-->>B: Filtered Results
    B-->>F: Authorized Response
```

## 2. Document Upload & AI Processing Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend API
    participant S as AWS S3
    participant A as AI Service
    participant V as Vector DB
    participant O as OpenAI API

    U->>F: Select Files for Upload
    F->>F: Validate File Types & Size
    F->>B: POST /documents/upload (multipart)
    
    B->>S: Upload to S3 (org-prefix/file)
    S-->>B: S3 Object URL
    B->>B: Create Document Record
    B-->>F: Upload Success Response
    
    par Async AI Processing
        B->>A: POST /analyze/document
        A->>A: Extract File Content
        A->>A: Apply M&A Schema
        A->>O: GPT-4 Analysis Request
        O-->>A: AI Analysis Response
        A->>A: Calculate Confidence Score
        A->>V: Store Document Vectors
        V-->>A: Vector Storage Confirmation
        A-->>B: Analysis Complete Response
        B->>B: Update Document Status
    end
    
    B-->>F: Real-time Status Update
    F->>F: Refresh Document List
    F-->>U: Show Analysis Results
```

## 3. Multi-Tenant Data Access Pattern

```mermaid
flowchart TD
    A[User Request] --> B{JWT Validation}
    B -->|Invalid| C[401 Unauthorized]
    B -->|Valid| D[Extract Organization ID]
    
    D --> E[Controller Method]
    E --> F[Service Layer]
    F --> G[Repository Query]
    
    G --> H[Add WHERE organizationId = ?]
    H --> I[Database Query]
    I --> J[Filtered Results]
    
    J --> K[Response to Client]
    
    subgraph "Organization Scoping"
        L[Organization A Data]
        M[Organization B Data]
        N[Organization C Data]
    end
    
    H --> L
    H -.-> M
    H -.-> N
    
    style L fill:#90EE90
    style M fill:#FFB6C1
    style N fill:#87CEEB
```

## 4. AI Service Component Architecture

```mermaid
flowchart LR
    subgraph "AI Service (Python FastAPI)"
        A[API Server] --> B[Document Processor]
        A --> C[RAG Implementation]
        A --> D[Multi-Model Router]
        
        B --> E[PDF Extractor]
        B --> F[DOCX Extractor]
        B --> G[Excel Extractor]
        
        C --> H[Vector Store]
        C --> I[Semantic Search]
        
        D --> J[GPT-4 Client]
        D --> K[Claude Client]
        D --> L[Model Selector]
    end
    
    subgraph "External APIs"
        M[OpenAI GPT-4]
        N[Anthropic Claude]
        O[Pinecone Vector DB]
    end
    
    subgraph "M&A Schemas"
        P[Financial Schema]
        Q[Legal Schema]
        R[Due Diligence Schema]
        S[General Schema]
    end
    
    J --> M
    K --> N
    H --> O
    
    B --> P
    B --> Q
    B --> R
    B --> S
```

## 5. Frontend Component Hierarchy

```mermaid
flowchart TD
    A[App.tsx] --> B[Layout Component]
    B --> C[Navigation]
    B --> D[Main Content]
    
    D --> E[Organization Dashboard]
    D --> F[Company Management]
    D --> G[Deal Management]
    D --> H[Document Management]
    
    E --> I[Organization Profile]
    E --> J[User Management]
    E --> K[Settings]
    
    F --> L[Company List]
    F --> M[Company Form]
    F --> N[Company Details]
    
    G --> O[Deal List]
    G --> P[Deal Form]
    G --> Q[Deal Timeline]
    
    H --> R[Document Upload]
    H --> S[Document List]
    H --> T[AI Analysis View]
    
    subgraph "Shared Components"
        U[Modal]
        V[Forms]
        W[Tables]
        X[Loading States]
    end
    
    I --> U
    M --> V
    L --> W
    R --> X
```

## 6. Database Entity Relationships

```mermaid
erDiagram
    Organization ||--o{ User : contains
    Organization ||--o{ Deal : manages
    Organization ||--o{ Company : tracks
    Organization ||--o{ Document : stores
    
    User ||--o{ Deal : "assigned to"
    User ||--o{ Document : uploads
    
    Deal ||--o{ Document : "related to"
    Deal }o--|| Company : "targets"
    
    Company ||--o{ Document : "has documents"
    
    Organization {
        string id PK
        string name
        string domain
        enum status
        timestamp createdAt
        timestamp updatedAt
    }
    
    User {
        string id PK
        string organizationId FK
        string email
        string name
        enum role
        string passwordHash
        timestamp createdAt
    }
    
    Deal {
        string id PK
        string organizationId FK
        string targetCompanyId FK
        string title
        decimal value
        enum status
        enum stage
        timestamp createdAt
    }
    
    Company {
        string id PK
        string organizationId FK
        string name
        string industry
        text description
        timestamp createdAt
    }
    
    Document {
        string id PK
        string organizationId FK
        string dealId FK
        string uploadedById FK
        string s3Key
        enum status
        json aiAnalysis
        timestamp createdAt
    }
```

## 7. API Request/Response Flow

```mermaid
sequenceDiagram
    participant F as Frontend
    participant G as API Gateway
    participant A as Auth Middleware
    participant C as Controller
    participant S as Service
    participant R as Repository
    participant D as Database

    F->>G: HTTP Request + JWT
    G->>A: Validate Authorization
    A->>A: Decode JWT Claims
    A->>C: Request + User Context
    
    C->>C: Validate Request Data
    C->>S: Business Logic Call
    S->>R: Data Access Call
    R->>D: SQL Query with Org Filter
    
    D-->>R: Query Results
    R-->>S: Entity Objects
    S->>S: Business Logic Processing
    S-->>C: Processed Data
    
    C->>C: Format Response
    C-->>G: HTTP Response
    G-->>F: JSON Response
```

## 8. Real-time Update Flow

```mermaid
flowchart LR
    A[Document Upload] --> B[Backend Processing]
    B --> C[AI Service Call]
    C --> D[Analysis Complete]
    
    D --> E[Database Update]
    E --> F[WebSocket Notification]
    F --> G[Frontend Update]
    
    subgraph "Update Types"
        H[Status Change]
        I[Progress Update]
        J[Error Notification]
        K[Analysis Results]
    end
    
    F --> H
    F --> I
    F --> J
    F --> K
    
    G --> L[UI State Update]
    L --> M[User Notification]
```

## 9. Security Layer Implementation

```mermaid
flowchart TD
    A[HTTP Request] --> B[CORS Middleware]
    B --> C[Rate Limiting]
    C --> D[JWT Validation]
    D --> E[Role Authorization]
    E --> F[Organization Scoping]
    F --> G[Data Access]
    
    subgraph "Security Controls"
        H[HTTPS Enforcement]
        I[Input Validation]
        J[SQL Injection Prevention]
        K[XSS Protection]
    end
    
    B --> H
    D --> I
    F --> J
    G --> K
    
    style A fill:#FFB6C1
    style G fill:#90EE90
```

## 10. Error Handling & Recovery

```mermaid
flowchart LR
    A[Error Occurs] --> B{Error Type}
    
    B -->|Validation| C[400 Bad Request]
    B -->|Authentication| D[401 Unauthorized]
    B -->|Authorization| E[403 Forbidden]
    B -->|Not Found| F[404 Not Found]
    B -->|Server Error| G[500 Internal Error]
    
    C --> H[Log Error]
    D --> H
    E --> H
    F --> H
    G --> H
    
    H --> I[Error Response]
    I --> J[Frontend Error Handler]
    J --> K[User Notification]
    
    G --> L[Error Recovery]
    L --> M[Retry Logic]
    L --> N[Fallback Service]
```

## Implementation Evidence

### Authentication Implementation
```typescript
// JWT Strategy with Organization Context
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  async validate(payload: any) {
    return {
      userId: payload.sub,
      organizationId: payload.organizationId,
      role: payload.role,
    };
  }
}
```

### Organization Scoping
```typescript
// All queries automatically scoped to organization
async findAll(organizationId: string, dealId?: string): Promise<Document[]> {
  const where: any = { organizationId };
  if (dealId) {
    where.dealId = dealId;
  }
  return this.documentsRepository.find({ where });
}
```

### AI Service Integration
```python
# Document processing with confidence scoring
async def process_document(self, file_path: str, document_id: str):
    # Extract content, analyze with AI, calculate confidence
    confidence_score = await self._calculate_confidence_score(entities)
    return DocumentAnalysisResult(
        document_id=document_id,
        confidence_score=confidence_score,
        # ... other results
    )
```

### Frontend State Management
```typescript
// React Query for server state management
const uploadMutation = useMutation(
  async (file: File) => {
    const formData = new FormData();
    formData.append('file', file);
    return api.post('/documents/upload', formData);
  },
  {
    onSuccess: () => {
      queryClient.invalidateQueries('documents');
      toast.success('Document uploaded successfully!');
    }
  }
);
```

## Performance Characteristics

### Database Queries
- All queries include organizationId filter
- Indexes on organizationId for performance
- Pagination implemented for large datasets

### File Storage
- S3 organization-prefixed paths: `{orgId}/{docId}-filename`
- Signed URLs for secure access
- Automatic cleanup of temporary files

### AI Processing
- Async processing to avoid blocking uploads
- Confidence scoring for analysis quality
- Token usage optimization with chunking

### Caching Strategy
- Redis for session management
- React Query for client-side caching
- Database query optimization with proper indexes

This component interaction analysis demonstrates the sophisticated architecture of the aJornada platform, with proper separation of concerns, security implementation, and scalable design patterns throughout the entire stack.
