```mermaid
---
title: CMEW (with CDDS)
---
flowchart TB
    subgraph CMEW
      direction TB
      subgraph install_env_files
      id1([process-env])
      id2([standardise-env])
      end
      subgraph id40 [&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbspAutoAssess]
      id1([process-env]) --> id20([extract&ltmetric&gt]) --> id30([process&ltmetric&gt])
      end
      subgraph id8 [&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbspCDDS]
      id2([standardise-env]) --> id3([checkout_standardise]) --> id4([configure_standardise])
      id4([configure_standardise]) --> id5([standardise&ltmetric&gt])
      end
      subgraph id9 [&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbspESMValTool]
      id1([process-env]) --> id6([configure_process]) 
      id6([configure_process]) & id5([standardise&ltmetric&gt]) --> id7([process&ltmetric&gt]) 
      end
    end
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