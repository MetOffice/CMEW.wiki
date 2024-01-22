This flowchart was created using [Mermaid](https://mermaid.js.org/syntax/flowchart.html).

```mermaid
---
title: CMEW (with CDDS)
---
flowchart TB
    classDef CoreGreen fill:#C4E90C,stroke:#2a2a2a
    classDef SpringGreen fill:#55c6b4,stroke:#288172
    classDef SummerBlue fill:#359bc0,stroke:#0f79be
    classDef AutumnOrange fill:#e47452,stroke:#CF4922
    classDef WinterGrey fill:#bbbdbf,stroke:#777584
    subgraph CMEW [CMEW]
      direction TB
      subgraph install_env_files [install_env_files]
        direction LR
        id1([process-env])
        id3([standardise-env])
      end
      subgraph AutoAssess [AutoAssess]
        direction TB
        id20([extract&ltmetric&gt]) --> id30([process&ltmetric&gt])
      end
      subgraph CDDS [CDDS]
        direction TB
        id4([configure_standardise]) --> id5([standardise_model_data])
      end
      subgraph ESMValTool [ESMValTool]
        direction TB
        id6([configure_process]) --> id4([configure_standardise])
        id6([configure_process]) & id5([standardise_model_data]) --> id7([process&ltmetric&gt])  
      end
      id1([process-env]) --> AutoAssess & ESMValTool 
      id3([standardise-env]) --> CDDS
      end
    class CMEW SummerBlue;
    class CDDS,AutoAssess,ESMValTool WinterGrey;
    class install_env_files,id2,id4,id5,id6,id7,id20,id30 CoreGreen
    class id1,id3 AutumnOrange

```