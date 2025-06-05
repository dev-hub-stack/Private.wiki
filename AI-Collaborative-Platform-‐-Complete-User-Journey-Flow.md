# AI Collaborative Platform - Complete User Journey Flow

## 🎯 End-to-End User Journey Visualization

### Complete User Journey - From Login to AI Collaboration

```mermaid
flowchart TD
    A[User Opens App] --> B{User Authenticated?}
    
    B -->|No| C[Login Page]
    C --> D[Enter Credentials]
    D --> E[Frontend validates input]
    E --> F[Send POST /api/auth/login]
    F --> G[Backend validates credentials]
    G --> H{Valid Credentials?}
    
    H -->|No| I[Return error message]
    I --> C
    
    H -->|Yes| J[Generate JWT Token]
    J --> K[Store token in localStorage]
    K --> L[Redirect to Dashboard]
    
    B -->|Yes| L[Dashboard Page]
    
    L --> M[Display Dashboard]
    M --> N{User Action}
    
    N -->|Start Chat| O[Navigate to Chat]
    N -->|Upload Document| P[Navigate to Documents]
    N -->|View Settings| Q[Navigate to Settings]
    
    %% Chat Flow
    O --> R[Chat Interface]
    R --> S[Real-time WebSocket Connection]
    S --> T{Chat Action}
    
    T -->|Send Message| U[Type message in input]
    U --> V[WebSocket emit message]
    V --> W[Backend processes message]
    W --> X[Save to MongoDB]
    X --> Y[Broadcast to all participants]
    Y --> Z[Real-time message display]
    
    T -->|Ask AI Question| AA[Type AI question]
    AA --> BB[Frontend detects AI trigger]
    BB --> CC[Send to AI Service Router]
    CC --> DD{Query Type Analysis}
    
    DD -->|Document Search| EE[Route to Kendra Service]
    DD -->|General Chat| FF[Route to Bedrock Service]
    
    EE --> GG[Search document index]
    GG --> HH[Return relevant documents]
    HH --> II[Format AI response]
    
    FF --> JJ[Send to LLM]
    JJ --> KK[Get AI response]
    KK --> II
    
    II --> LL[Display AI response in chat]
    LL --> Z
    
    %% Document Flow
    P --> MM[Documents Page]
    MM --> NN{Document Action}
    
    NN -->|Upload File| OO[Select file from device]
    OO --> PP[Frontend file validation]
    PP --> QQ[Create FormData]
    QQ --> RR[POST /api/documents/upload]
    RR --> SS[Backend receives file]
    SS --> TT[Upload to AWS S3]
    TT --> UU[Get S3 file URL]
    UU --> VV[Index in Amazon Kendra]
    VV --> WW[Save metadata to MongoDB]
    WW --> XX[Return success response]
    XX --> YY[Display upload confirmation]
    
    NN -->|Search Documents| ZZ[Enter search query]
    ZZ --> AAA[Send GET /api/documents/search]
    AAA --> BBB[Query Kendra index]
    BBB --> CCC[Get search results]
    CCC --> DDD[Rank by relevance]
    DDD --> EEE[Return formatted results]
    EEE --> FFF[Display search results]
    
    NN -->|Download File| GGG[Click download button]
    GGG --> HHH[Generate pre-signed S3 URL]
    HHH --> III[Initiate file download]
    
    %% Settings Flow
    Q --> JJJ[Settings Page]
    JJJ --> KKK{Settings Action}
    
    KKK -->|Update Profile| LLL[Edit profile form]
    LLL --> MMM[Submit changes]
    MMM --> NNN[PUT /api/users/profile]
    NNN --> OOO[Update MongoDB]
    OOO --> PPP[Return updated profile]
    PPP --> QQQ[Update UI state]
    
    KKK -->|Change Password| RRR[Password change form]
    RRR --> SSS[Validate new password]
    SSS --> TTT[PUT /api/auth/change-password]
    TTT --> UUU[Hash new password]
    UUU --> VVV[Update in MongoDB]
    VVV --> WWW[Invalidate existing tokens]
    WWW --> XXX[Return success]
    
    KKK -->|Logout| YYY[Click logout button]
    YYY --> ZZZ[Clear localStorage]
    ZZZ --> AAAA[Redirect to login page]
    AAAA --> C
    
    %% Error Handling
    I --> BBBB[Display error toast]
    BBBB --> C
    
    %% Success States
    YY --> CCCC[File available for AI search]
    FFF --> DDDD[Documents ready for use]
    QQQ --> EEEE[Profile updated successfully]
    XXX --> FFFF[Security updated]
    
    %% Real-time Updates
    Y --> GGGG[Update chat UI in real-time]
    GGGG --> HHHH[Show typing indicators]
    HHHH --> IIII[Display user presence]
    
    style A fill:#e1f5fe
    style L fill:#e8f5e8
    style Z fill:#fff3e0
    style YY fill:#f3e5f5
    style FFF fill:#e3f2fd
    style CCCC fill:#e8f5e8
    style DDDD fill:#e8f5e8
    style EEEE fill:#e8f5e8
    style FFFF fill:#e8f5e8
```

## 🔄 Backend-Frontend Collaboration Flow

### Detailed Component Interaction

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant React as ⚛️ React Frontend
    participant Router as 🔀 React Router
    participant State as 🗃️ Redux Store
    participant API as 📡 API Client
    participant Socket as 🔌 WebSocket
    participant Express as 🚀 Express Server
    participant Auth as 🔐 Auth Middleware
    participant Controller as 🎮 Controller
    participant Service as ⚙️ Service Layer
    participant MongoDB as 🍃 MongoDB
    participant Redis as 🔴 Redis
    participant AWS as ☁️ AWS Services

    %% Initial App Load
    User->>React: Open application
    React->>Router: Initialize routing
    Router->>State: Check auth state
    State->>API: Validate stored token
    
    alt Token valid
        API->>Express: GET /api/auth/verify
        Express->>Auth: Validate JWT
        Auth-->>Express: Token valid
        Express-->>API: User data
        API-->>State: Update auth state
        State-->>React: User authenticated
        React-->>User: Show Dashboard
    else Token invalid
        State-->>React: User not authenticated
        React-->>User: Show Login Page
    end
    
    %% Login Process
    User->>React: Enter login credentials
    React->>API: POST /api/auth/login
    API->>Express: Send credentials
    Express->>Controller: Auth controller
    Controller->>Service: Validate user
    Service->>MongoDB: Query user collection
    MongoDB-->>Service: User data
    Service->>Service: Verify password hash
    Service->>Service: Generate JWT token
    Service-->>Controller: Login success + token
    Controller-->>Express: Response with token
    Express-->>API: Login response
    API->>State: Store auth data
    State->>React: Update UI state
    React->>Router: Navigate to dashboard
    Router-->>User: Dashboard page loaded
    
    %% Real-time Chat Flow
    User->>React: Navigate to chat
    React->>Socket: Initialize WebSocket connection
    Socket->>Express: WebSocket handshake
    Express->>Auth: Verify socket token
    Auth-->>Express: Token valid
    Express-->>Socket: Connection established
    Socket-->>React: Connected to chat server
    
    User->>React: Type and send message
    React->>Socket: Emit message event
    Socket->>Express: Receive message
    Express->>Controller: Chat controller
    Controller->>Service: Process message
    Service->>MongoDB: Save message
    Service->>Redis: Cache recent messages
    MongoDB-->>Service: Message saved
    Service-->>Controller: Message processed
    Controller->>Express: Broadcast message
    Express->>Socket: Emit to all clients
    Socket-->>React: Receive new message
    React->>State: Update chat state
    State-->>React: Re-render chat UI
    React-->>User: Display new message
    
    %% Document Upload Flow
    User->>React: Select file to upload
    React->>React: Validate file type/size
    React->>API: POST /api/documents/upload (FormData)
    API->>Express: Multipart form data
    Express->>Controller: Document controller
    Controller->>Service: Document service
    Service->>AWS: Upload to S3
    AWS-->>Service: File URL + metadata
    Service->>AWS: Index in Kendra
    Service->>MongoDB: Save document record
    MongoDB-->>Service: Document saved
    Service-->>Controller: Upload complete
    Controller-->>Express: Success response
    Express-->>API: Upload confirmation
    API->>State: Update documents state
    State-->>React: Refresh document list
    React-->>User: Show upload success
    
    %% AI-Powered Search Flow
    User->>React: Enter search query
    React->>API: GET /api/documents/search?q=query
    API->>Express: Search request
    Express->>Controller: Document controller
    Controller->>Service: AI search service
    Service->>AWS: Query Kendra index
    AWS-->>Service: Search results
    Service->>Service: Format and rank results
    Service->>Redis: Cache search results
    Service-->>Controller: Formatted results
    Controller-->>Express: Search response
    Express-->>API: Results data
    API->>State: Update search results
    State-->>React: Re-render results
    React-->>User: Display search results
    
    %% AI Chat Assistant Flow
    User->>React: Ask AI question in chat
    React->>Socket: Send AI query
    Socket->>Express: Receive AI request
    Express->>Controller: AI controller
    Controller->>Service: AI router service
    
    alt Document-related query
        Service->>AWS: Query Kendra
        AWS-->>Service: Relevant documents
        Service->>Service: Generate context-aware response
    else General query
        Service->>AWS: Send to Bedrock LLM
        AWS-->>Service: AI-generated response
    end
    
    Service->>MongoDB: Log AI interaction
    Service-->>Controller: AI response ready
    Controller->>Express: Format AI message
    Express->>Socket: Broadcast AI response
    Socket-->>React: Receive AI message
    React->>State: Add AI response to chat
    State-->>React: Update chat UI
    React-->>User: Display AI answer
    
    %% Error Handling
    note over API,Express: All API calls include error handling
    note over React,State: Frontend shows loading states and error messages
    note over Service,MongoDB: Database operations wrapped in try-catch
    note over Express,AWS: AWS operations include retry logic
```

## 🏗️ System Component Relationships

### Frontend-Backend Integration Architecture

```mermaid
graph TB
    subgraph "Frontend Application"
        A[React App] --> B[Component Tree]
        B --> C[Pages]
        B --> D[Shared Components]
        
        A --> E[State Management]
        E --> F[Redux Store]
        E --> G[React Query Cache]
        
        A --> H[Services]
        H --> I[HTTP Client]
        H --> J[WebSocket Client]
        H --> K[File Upload Service]
        
        C --> L[Dashboard]
        C --> M[Chat Interface]
        C --> N[Document Manager]
        C --> O[Settings]
    end
    
    subgraph "API Gateway Layer"
        P[Express Server] --> Q[Route Handlers]
        P --> R[Middleware Stack]
        P --> S[WebSocket Server]
        
        R --> T[CORS]
        R --> U[Rate Limiting]
        R --> V[Authentication]
        R --> W[File Upload]
        
        Q --> X[Auth Routes]
        Q --> Y[Chat Routes]
        Q --> Z[Document Routes]
        Q --> AA[User Routes]
    end
    
    subgraph "Business Logic Layer"
        BB[Controllers] --> CC[Services]
        CC --> DD[AI Service Router]
        CC --> EE[Document Service]
        CC --> FF[Chat Service]
        CC --> GG[Analytics Service]
        
        DD --> HH{Query Type Router}
        HH --> II[Bedrock Service]
        HH --> JJ[Kendra Service]
    end
    
    subgraph "Data Persistence Layer"
        KK[MongoDB] --> LL[Users Collection]
        KK --> MM[Chats Collection]
        KK --> NN[Documents Collection]
        KK --> OO[Projects Collection]
        
        PP[Redis Cache] --> QQ[Session Data]
        PP --> RR[Chat Messages]
        PP --> SS[Search Results]
    end
    
    subgraph "External Services"
        TT[AWS S3] --> UU[File Storage]
        VV[Amazon Kendra] --> WW[Document Index]
        XX[AWS Bedrock] --> YY[LLM Models]
    end
    
    %% Frontend to Backend Connections
    I --> P
    J --> S
    K --> W
    
    %% Backend Internal Connections
    Q --> BB
    BB --> CC
    CC --> KK
    CC --> PP
    
    %% External Service Connections
    EE --> TT
    EE --> VV
    II --> XX
    JJ --> VV
    
    %% Styling
    style A fill:#61dafb,color:#000
    style P fill:#68a063,color:#fff
    style KK fill:#4db33d,color:#fff
    style PP fill:#dc382d,color:#fff
    style TT fill:#ff9900,color:#fff
    style VV fill:#ff9900,color:#fff
    style XX fill:#ff9900,color:#fff
```

## 🔐 Security & Authentication Flow

### Complete Security Architecture

```mermaid
flowchart TD
    A[User Request] --> B{HTTPS Check}
    B -->|No| C[Reject Request]
    B -->|Yes| D[CORS Validation]
    
    D --> E{Valid Origin?}
    E -->|No| F[CORS Error]
    E -->|Yes| G[Rate Limiting Check]
    
    G --> H{Within Limits?}
    H -->|No| I[Rate Limit Error]
    H -->|Yes| J[JWT Token Validation]
    
    J --> K{Token Present?}
    K -->|No| L{Public Route?}
    L -->|No| M[Authentication Required]
    L -->|Yes| N[Allow Request]
    
    K -->|Yes| O[Verify JWT Signature]
    O --> P{Token Valid?}
    P -->|No| Q[Invalid Token Error]
    P -->|Yes| R[Extract User Claims]
    
    R --> S[Load User Permissions]
    S --> T{Authorized for Resource?}
    T -->|No| U[Authorization Error]
    T -->|Yes| V[Input Validation]
    
    V --> W{Input Valid?}
    W -->|No| X[Validation Error]
    W -->|Yes| Y[Execute Business Logic]
    
    Y --> Z[Return Response]
    Z --> AA[Log Request]
    
    style A fill:#e1f5fe
    style N fill:#e8f5e8
    style Y fill:#e8f5e8
    style Z fill:#e8f5e8
    style C fill:#ffebee
    style F fill:#ffebee
    style I fill:#ffebee
    style M fill:#ffebee
    style Q fill:#ffebee
    style U fill:#ffebee
    style X fill:#ffebee
```

## 🎯 Key Integration Points

### 1. **Frontend ↔ Backend Communication**
- **HTTP API**: RESTful endpoints for CRUD operations
- **WebSocket**: Real-time bidirectional communication
- **File Upload**: Multipart form data handling
- **Authentication**: JWT token-based security

### 2. **Backend ↔ Database Integration**
- **MongoDB**: Primary data persistence
- **Redis**: Caching and session management
- **Connection Pooling**: Optimized database connections
- **Error Handling**: Graceful failure management

### 3. **Backend ↔ AI Services Integration**
- **AWS SDK**: Native integration with Bedrock and Kendra
- **Service Router**: Intelligent AI service selection
- **Error Recovery**: Fallback mechanisms for AI failures
- **Cost Optimization**: Efficient API usage patterns

### 4. **Frontend State Management**
- **Redux Store**: Global application state
- **React Query**: Server state and caching
- **Local Storage**: Persistent user preferences
- **Real-time Updates**: WebSocket state synchronization

This comprehensive architecture ensures seamless collaboration between frontend and backend components while maintaining security, performance, and scalability! 🚀
