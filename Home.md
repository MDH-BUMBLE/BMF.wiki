# Welcome to the Blended Metamodeling Framework (BMF) wiki!
## We introduces Blended Meta-modeling Framework (BMF) for the development of Domain Specific Modeling Languages (DSMLs) through graphical (ECORE) and textual (natural language) notations interchangeably. The high level architecture is shown in Figure below: 
![High Level BMF Arch](https://github.com/MDH-BUMBLE/BMF/blob/main/high-level-bmf.jpg) Figure 1. High level architecture of BMF
Natural Language to DSML component automatically generates ECORE meta-model and MPS DSL structure from restricted natural language descriptions of DSMLs. Here, NLP sub-component extracts information about DSML semantics from natural language descriptions. Subsequently, DSML generator sub-component generates ECORE meta-model and MPS DSL structure automatically. On the other hand, DSML to Natural Language component transforms given DSML back to restricted natural language. Here, synchronizer provides the synchronization between ECORE modeling elements and natural language textual elements. Consequently, DSML can be developed through N number of iterations using both graphical and textual notations interchangeably.
All components of BMF is publicly available here for further exploration.     

Here, you can download all BMF components. Further details are available at BMF Wiki page 
