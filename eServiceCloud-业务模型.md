## 系统级交互

```mermaid
sequenceDiagram
    actor Operator

    box 
        participant eServiceCloud
    end

    Operator->> eServiceCloud : RigView(Rig)
    Operator->> eServiceCloud : BulkPlantView(Rig.BulkPlant)
    Operator->> eServiceCloud : PlantHaulView(Rig.PlantHaul)

```
