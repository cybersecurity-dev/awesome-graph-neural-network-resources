<div align="center">

```mermaid
flowchart TB
    A["Start: define graph-learning problem"] --> B{"Prediction target?"}
    B -->|Node| N["Node embedding + node classifier"]
    B -->|Edge| E["Pair encoder / decoder<br/>GAE, VGAE, SEAL, R-GCN"]
    B -->|Whole graph| G["Message passing + pooling + classifier"]

    N --> T{"Graph characteristics?"}
    E --> T
    G --> T

    T -->|Homogeneous, mostly homophilous| H["GCN / GraphSAGE / GAT / GIN"]
    T -->|Multiple relation or node types| R["R-GCN / HAN / HGT / MAGNN"]
    T -->|Temporal| D["TGN / TGAT / EvolveGCN / DCRNN"]
    T -->|Heterophilous| X["H2GCN / FAGCN / GPR-GNN / LINKX"]
    T -->|Hypergraph| Y["HGNN / HyperGCN / Hyper-SAGNN"]

    H --> S{"Does the full graph fit in memory?"}
    R --> S
    D --> S
    X --> S
    Y --> S

    S -->|Yes| FULL["Full-batch or sparse mini-batch training"]
    S -->|No| SAMPLE{"Scaling strategy"}
    SAMPLE -->|Neighbor| NS["GraphSAGE / PinSAGE"]
    SAMPLE -->|Layer| LS["FastGCN / LADIES"]
    SAMPLE -->|Subgraph| SS["Cluster-GCN / GraphSAINT"]
    SAMPLE -->|Precompute| PC["SGC / SIGN / PPRGo"]

    FULL --> A1{"Neighbor relevance unequal?"}
    NS --> A1
    LS --> A1
    SS --> A1
    PC --> A1
    A1 -->|No, strong baseline| GCN["GCN or GIN"]
    A1 -->|Yes| GAT["GAT / GATv2 / HGT"]
    A1 -->|Need global context| GT["Graphormer / GPS / Exphormer"]

    GCN --> P{"Graph-level task?"}
    GAT --> P
    GT --> P
    P -->|No| OUT["Train and evaluate"]
    P -->|Yes| POOL{"Pooling choice"}
    POOL -->|Simple baseline| SIMPLE["Mean / Sum / Max"]
    POOL -->|Select nodes| TOPK["TopKPool / SAGPool"]
    POOL -->|Learn hierarchy| DIFF["DiffPool / MinCutPool"]
    POOL -->|Order nodes| SORT["DGCNN / SortPooling"]
    SIMPLE --> OUT
    TOPK --> OUT
    DIFF --> OUT
    SORT --> OUT

    OUT --> CHECK["Report macro-F1, per-class recall,<br/>runtime, memory, repeated seeds, ablations"]

    classDef decision fill:#fff8db,stroke:#d9a800,color:#17223b
    classDef action fill:#eaf0ff,stroke:#246bfd,color:#17223b
    classDef model fill:#e9f8f2,stroke:#22a06b,color:#17223b
    classDef eval fill:#fcecf2,stroke:#c43c78,color:#17223b
    class B,T,S,SAMPLE,A1,P,POOL decision
    class A,N,E,G,FULL,OUT action
    class H,R,D,X,Y,NS,LS,SS,PC,GCN,GAT,GT,SIMPLE,TOPK,DIFF,SORT model
    class CHECK eval

```

# Awesome Graph Neural Network ([_GNN_](https://github.com/cybersecurity-dev/awesome-graph-neural-network)) Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)]()
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/linuxadmin/new/)

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
ishikawa-beta
  GNN - 12-Month Learning Roadmap
    Months 1-2: Foundations
      Graph structures
      Matrix representations
      Graph properties
      Neural networks

    Months 3-4: Message Passing
      Node embeddings
      Message aggregation
      Node updates
      GCN

    Months 5-6: Core GNN Models
      GraphSAGE
      GAT
      GIN
      Graph pooling

    Months 7-8: Specialized GNNs
      Heterogeneous GNNs
      Relational GNNs
      Hypergraph GNNs
      Temporal GNNs

    Months 9-10: Reliable GNNs
      Over-smoothing
      Over-squashing
      Explainability
      Scalable training

    Months 11-12: GNN Research
      Graph construction
      Evaluation design
      Ablation studies
      Research project
```

## 📖 Contents
- [Resources](#resources)
    - [Books](#books)
    - [Videos](#videos)
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

## Resources

### Books

### Videos

##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-graph-neural-network-resources/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-graph-neural-network-gnn-resourcesresources-)
