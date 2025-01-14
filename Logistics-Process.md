```mermaid
sequenceDiagram
    actor B as Operation Dispatch
box Logistics
    actor A as Logistics Dispatch 
    participant  E as eSo
    participant  F as BPAVS
    actor C as Bulk Plant Operator
    actor D as Bulker Crew

end

B->>A: Notify Material Demand
A->>E: Create Product Haul
E->>E: create Blend Request
E->>E: Create Shipping Load Sheet
E-->>F: Get Blend Request
C->>F: Mix Blend
F-->>E: Blend Completed
C->>F: Load Blend
F-->>E: Blend Loaded
A->>D: Call Bulker Crew
D->>D: Ship Blend
D->>E: Blend On Location
```
