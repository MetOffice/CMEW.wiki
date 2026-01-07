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
      subgraph Test [Test]
        direction TB
        id25([unittest])
      end
      subgraph AutoAssess [AutoAssess]
        direction TB
        id20([extract&ltassessment_area&gt]) --> id30([process&ltassessment_area&gt])
      end
      subgraph CDDS [CDDS]
        direction TB
        id4([configure_standardise&ltrecipe&gt]) --> id5([standardise_model_data]) --> 
        id8([housekeeping])
      end
      subgraph ESMValTool [ESMValTool]
        direction TB
        id9([configure_for&ltrecipe&gt]) --> id4([configure_standardise&ltrecipe&gt])
        id6([configure_recipe]) & id5([standardise_model_data]) --> id7([run_recipe&ltrecipe&gt])
      end
      subgraph Visualisation [Visualisation]
        direction TB
        id10([display_plots])
      end
      id1([process-env]) --> Test & AutoAssess 
      id1([process-env]) --> ESMValTool 
      id3([standardise-env]) --> CDDS
      id7([run_recipe&ltrecipe&gt]) --> id10([display_plots])
      id30([process&ltassessment_area&gt]) --> id10([display_plots])
      end
    class CMEW SummerBlue;
    class CDDS,AutoAssess,Test,ESMValTool,Visualisation WinterGrey;
    class install_env_files,id2,id4,id5,id6,id7,id25,id8,id9,id10,id20,id30 CoreGreen
    class id1,id3 AutumnOrange
```