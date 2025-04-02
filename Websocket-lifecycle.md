```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart LR
    subgraph Client["`**Client System**`"]
        C["`**Client Browser**
        WebSocket Connection`"]
    end

    subgraph Server["`**Server Infrastructure**`"]
        WS["`**WebSocket Service**
        Handles realtime connections`"]
        CH["`**Cache Handler**
        Manages data retrieval`"]
        DB["`**Database**
        Persistent storage`"]
        CACHE[("`**Redis Cache**
        Fast temporary storage`")]
    end

    %% Client to Server connections - Connection establishment jump
    C --> WS
    C -- "`**1. Establishes WebSocket connection**`" --> WS
    WS -- "`**2. Updates/Notifications**`" --> C

    %% Server internal operations - Cache lookup jump
    WS -- "`**3. Checks for cached data**`" --> CH
    CH -- "`**4. Retrieves cached data**`" --> CACHE
    CH -- "`**5. Returns data if found**`" --> WS
    
    %% Database interactions - Cache miss jump
    CH -- "`**6. Cache miss**`" --> DB
    DB -- "`**7. Fetches data**`" --> CH
    CH -- "`**8. Stores in cache**`" --> CACHE
    
    %% Update flows - Data change notification jump
    DB -- "`**9. Data changes**`" --> WS
    WS -- "`**10. Invalidates cache**`" --> CACHE
    WS -- "`**11. Pushes updates**`" --> C

    %% Styling with the provided color palette
    classDef client fill:#DDE6ED,stroke:#27374D,stroke-width:2px,color:#27374D
    classDef server fill:#526D82,stroke:#27374D,stroke-width:1px,color:#DDE6ED
    classDef storage fill:#9DB2BF,stroke:#27374D,stroke-width:1px,color:#27374D
    
    class C client
    class WS,CH server
    class DB,CACHE storage

    %% Style the links for different jumps
    linkStyle 0,1 stroke:#27374D,stroke-width:2px
    linkStyle 2,3,4 stroke:#526D82,stroke-width:2px
    linkStyle 5,6,7 stroke:#27374D,stroke-width:2px
    linkStyle 8,9,10 stroke:#526D82,stroke-width:2px

    %% Click interactions
    click C href "https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API" "Learn about WebSockets" _blank
    click CACHE href "https://redis.io/docs/" "Redis Documentation" _blank