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
        id1([process-env])
        id2([standardise-env])
      end
      subgraph AutoAssess [AutoAssess]
        direction TB
        id20([extract&ltmetric&gt]) --> id30([process&ltmetric&gt])
      end
      subgraph CDDS [CDDS]
        direction TB
        id2([standardise-env]) --> id3([checkout_standardise]) --> id4([configure_standardise])
        id4([configure_standardise]) --> id5([standardise&ltmetric&gt])
      end
      subgraph ESMValTool [ESMValTool]
        direction TB
        id6([configure_process]) & id5([standardise&ltmetric&gt]) --> id7([process&ltmetric&gt]) 
      end
      id1([process-env]) --> AutoAssess & ESMValTool & id4([configure_standardise])
    end
    class CMEW SummerBlue;
    class install_env_files,CDDS,AutoAssess,ESMValTool WinterGrey;
    class id1,id2,id3,id4,id5,id6,id7,id20,id30 CoreGreen
```

```mermaid
---
title: ESMValTool with MIP Convert
---
flowchart TB
    id1([install_env_files]) --> id3([configure_standardise]) & id4([configure_process])
    id3([configure_standardise]) --> id2([extract]) --> id5([standardise<metric>])
    id4([configure_process]) & id5([standardise<metric>]) --> id6([process<metric>]) 
```