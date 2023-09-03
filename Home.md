# Network perspective

## Without BFF auth gateway

Implicit grant or Auth Code + PKCE Public Client:

```mermaid
C4Context
      title System Context diagram for a BFF that's used as an authentication gateway
      Enterprise_Boundary(b0, "Internet") {
        Person(endUser, "End-user", "Via the browser")
 
        System(Idp, "Identity provider")

        Enterprise_Boundary(b1, "Dmz") {
            System(Cdn, "CDN")
            System(Api1, "Some API")
            System(Api2, "Some API")
        }
      }

      BiRel(endUser, Idp, "Requests authentication")
      BiRel(endUser, Cdn, "DIST/*")
      BiRel(endUser, Api1, "Requests + ACCESS_TOKEN")
      BiRel(endUser, Api2, "Requests + ACCESS_TOKEN")
```

Consequently, to authenticate and use the application, this is the sequence of events that must always occur:

```mermaid
sequenceDiagram
    participant Spa
    participant IdentityProvider
    participant Api1
    Spa->>IdentityProvider: Authentication request (redirect)
    IdentityProvider->>Spa: Bearer token (redirect back)
    Spa->>Api1: Http request + Bearer token
    Api1->>Spa: { 'json': 'response' }
    Spa->>Spa: Renders a view or whatever
    Spa->>Spa: Token expires after 3600 seconds
    Spa->>IdentityProvider: Authentication request (silent refresh = redirect)
    IdentityProvider->>Spa: Bearer token (redirect back)
```


## With BFF auth gateway

And Auth Code + PKCE, Confedential Client:

```mermaid
C4Context
      title System Context diagram for a BFF that's used as an authentication gateway
      Enterprise_Boundary(b0, "Internet") {
        Person(endUser, "End-user", "Via the browser")
 
        System(Idp, "Identity provider")

        Enterprise_Boundary(b1, "Dmz") {

          System(Bff, "Bff Authentication Gateway", "Authenticates and users and forwards their requests downstream")

          System_Boundary(b2, "'Downstream'") {
            System(Cdn, "CDN")
            System(Api1, "Some API")
            System(Api2, "Some API")
          }
        }
      }


      BiRel(endUser, Bff, "Interacts with (via browser)")
      BiRel(Bff, Idp, "Requests authentication")
      BiRel(Bff, Cdn, "DIST/*")
      BiRel(Bff, Api1, "Requests + ACCESS_TOKEN")
      BiRel(Bff, Api2, "Requests + ACCESS_TOKEN")
```

Consequently, to authenticate and use the application, this is the sequence of events that must always occur:


```mermaid
sequenceDiagram
    participant Browser
    participant Bff
    participant IdentityProvider
    participant Cdn
    participant Api1
    Browser->>Bff: Get /
    Bff->>IdentityProvider: Authentication request (redirect)
    IdentityProvider->>Browser: Login page
    Browser->>IdentityProvider: Credentials
    IdentityProvider->>Bff: Code
    Bff->>IdentityProvider: Token request (code+client_secret+code_challenge)
    IdentityProvider->>Bff: access_token + refresh_token
    Bff->>Browser: Session cookie
    Cdn->>Bff: /dist + index.html
    Bff->>Browser: /dist + index.html
    Browser->>Browser: Spa renders
    Browser->>Bff: Api request
    Bff->>Api1: Api request + Bearer token
    Api1->>Bff: { 'json': 'response' }
    Bff->>Browser: { 'json': 'response' }
    Browser->>Browser: Renders a view or whatever
    Bff->>Bff: Token expires after 3600 seconds
    Bff->>IdentityProvider: Post refresh_token to /token endpoint
    IdentityProvider->>Bff: Bearer token
```
