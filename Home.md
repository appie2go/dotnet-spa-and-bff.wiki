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
    participant Browser
    participant Spa
    participant IdentityProvider
    participant Api1
    participant Api2
    Browser->>Spa: Visit
    Spa->>IdentityProvider: Authentication request (redirect)
    IdentityProvider->>Spa: Bearer token (redirect back)
    Spa->>Api1: Http request + Bearer token
    Api1->>Spa: { 'json': 'response' }
    Spa->>Api2: Http request + Bearer token
    Api2->>Spa: { 'more': 'json' }
    Spa->>Browser: Displays data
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