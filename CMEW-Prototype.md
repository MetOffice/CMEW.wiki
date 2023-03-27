```mermaid
---
title: AutoAssess
---
flowchart TB
    id1([install_env_file]) --> id2([extract]) --> id3([process])
```

```mermaid
---
title: ESMValTool with CDDS
---
flowchart TB
    subgraph CMEW
      direction TB
      subgraph install_env_files
      id1([process-env])
      id2([standardise-env])
      end
      subgraph id8 [&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbspCDDS]
      style id8 vertical-align:bottom
      id2([standardise-env]) --> id3([checkout_standardise]) --> id4([configure_standardise])
      id4([configure_standardise]) --> id5([standardise<metric>])
      end
      subgraph id9 [&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbspESMValTool]
      id1([process-env]) --> id6([configure_process]) 
      id6([configure_process]) & id5([standardise<metric>]) --> id7([process<metric>]) 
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