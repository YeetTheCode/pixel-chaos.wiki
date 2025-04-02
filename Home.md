Welcome to the pixel-chaos wiki!
```mermaid
sequenceDiagram
    participant User
    participant Next as Next.js Frontend
    participant Auth0
    participant FastAPI as FastAPI Backend
    
    %% Initial page load
    User->>Next: Access application
    Next->>User: Render initial page
    
    %% Public endpoint access
    User->>Next: Request public data
    Next->>FastAPI: GET /api/public
    FastAPI-->>Next: Return public data (200 OK)
    Next-->>User: Display public data
    
    %% Authentication flow
    User->>Next: Request protected data
    
    alt No valid token in storage
        Next->>Auth0: Redirect to login
        Auth0->>User: Present login form
        User->>Auth0: Submit credentials
        Auth0->>Auth0: Validate credentials
        Auth0-->>Next: Callback with authorization code
        Next->>Auth0: Exchange code for tokens
        Auth0-->>Next: Return access_token, id_token
        Next->>Next: Store tokens
    end
    
    %% Private endpoint access with token
    Next->>FastAPI: GET /api/private with Bearer token
    
    FastAPI->>FastAPI: Extract token from Authorization header
    
    %% Token validation flow
    FastAPI->>Auth0: Get JWKS from /.well-known/jwks.json
    Auth0-->>FastAPI: Return JWKS
    
    FastAPI->>FastAPI: Verify token signature using JWKS
    FastAPI->>FastAPI: Validate claims (audience, issuer, expiration)
    
    alt Valid token
        FastAPI-->>Next: Return protected data (200 OK)
        Next-->>User: Display protected data
    else Invalid token
        FastAPI-->>Next: Return error (401/403)
        Next-->>User: Display error message
        opt Expired token
            Next->>Auth0: Request token refresh
            Auth0-->>Next: Return new access_token
            Next->>FastAPI: Retry with new token
            FastAPI-->>Next: Return protected data (200 OK)
            Next-->>User: Display protected data
        end
    end
    
    %% Token refresh flow (when needed)
    Note over Next,Auth0: Token refresh happens automatically when tokens expire
```