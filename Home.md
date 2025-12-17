::: mermaid
flowchart LR

    subgraph CLIENT["Client (React / React Native)"]
        UI["UI & Menus"]
        Canvas["WebGL Canvas (Three.js/Babylon)"]
    end

    UI -->|HTTPS| Gateway
    Canvas -->|WebSocket| Gateway

    Gateway["API & Realtime Gateway"]

    subgraph BACKEND["Backend Services (Java + Spring Boot)"]
        GameSvc["Game Service"]
        MatchSvc["Matchmaking"]
        LeaderSvc["Leaderboard"]
        AuthSvc["Auth Service"]
    end

    Gateway --> GameSvc
    Gateway --> MatchSvc
    Gateway --> LeaderSvc
    Gateway --> AuthSvc

    GameSvc -->|gRPC| AI["AI Logic (Python FastAPI)"]

    subgraph DATA["Data Layer"]
        DB[(Postgres)]
        Cache[(Redis)]
    end

    GameSvc --> DB
    MatchSvc --> DB
    LeaderSvc --> DB

    GameSvc --> Cache
    MatchSvc --> Cache

    subgraph OBS["Monitoring & Analytics"]
        Metrics["Prometheus / Grafana"]
        Analytics["Firebase / Amplitude"]
    end

    GameSvc --> Metrics
    MatchSvc --> Metrics
    LeaderSvc --> Metrics
    AI --> Metrics

    UI --> Analytics
    GameSvc --> Analytics

:::
