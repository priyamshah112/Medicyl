# Architecture

Medicyl separates healthcare workflow surfaces from contract concepts. The app handles user interaction while contracts represent access-rights ideas that would require serious production hardening.

## Component View

```mermaid
flowchart LR
  Actor["Patient or doctor"] --> Entry["Application UI"]
  Entry --> Service["Record access workflow"]
  Service --> Data["Application records and access-right state"]
  Service --> External["Solidity contracts"]
```

## Key Components

- Doctor and patient application flows
- EHR rights contract
- User accounts contract
- Visual assets and app shell

## Main Workflow

```mermaid
sequenceDiagram
  participant User
  participant Client
  participant App
  participant Store
  User->>Client: Requests or grants record access
  Client->>App: Submits access workflow
  App->>Store: Validate and persist state
  Store-->>App: Access state recorded
  App-->>Client: Returns access decision or record view
  Client-->>User: Present updated result
```

## Design Considerations

- Patient consent must remain visible and revocable
- Provider access should be auditable
- Avoid storing sensitive medical data directly on-chain


