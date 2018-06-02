# Use Cases
```puml
left to right direction
actor Client as c
rectangle "Business Centre System" {
  c -- (Manage bookings)
  c -- (Pay bills)
  c -- (View/add tickets)
  c -- (Update settings)
  c -- (Read centre announcements)
}
```

# Page Layouts & Links
```mermaid
graph LR

private>LAYOUT]
public>LAYOUT]

subgraph Private
dashboard --- private
bookings --- private
invoices --- private
messages --- private
settings --- private
private -->|navigate| private
end

subgraph Public
login --- public
register --- public
login --> register
register --> login
end

private -->|logout| login
login -->|login| private
```

# Pre-Routing Logic
```mermaid
graph LR

subgraph Private
isLoggedIn -->|YES| displayPage
isLoggedIn -->|NO| routeToLogin
end

subgraph Public
isLoggedIn2 -->|YES| routeToDashboard
isLoggedIn2 -->|NO| displayPage2[displayPage]
end

routeTo --> isLoggedIn{isLoggedIn}
routeTo --> isLoggedIn2{isLoggedIn}
```
