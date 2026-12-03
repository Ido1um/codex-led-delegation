# Codex 主控协作流程图

由统一工作流和用户流程图整理。虚线为有资料需要时或按 L1–L3 选择的支路。

~~~mermaid
flowchart TD
    A["你 · 提出需求"] --> B["Codex 主控<br/>理解需求 · 初步规划"]
    B --> C["Codex<br/>技术分析与初步方案"]
    B -. 按需查风险 .-> D["Opus 5.5 High<br/>深度理解需求<br/>分析缺点与风险"]
    B -. 按需找备选 .-> E["Gemini 4 Carbon High<br/>发散思考与备选方案"]
    B -. 需要查找或整理资料 .-> P["Gemini 4 Neon High · 反重力 CLI<br/>在项目可见会话查资料并逐篇总结"]
    B -. Astra 规划且需读取大量文件 .-> X["GPT-6.2 Sol 子代理<br/>分批只读 · 回传要点与出处"]
    X --> C
    C --> F["Codex 核对并整合方案"]
    P --> F
    D --> F
    E --> F
    F --> G{"你 · 审批拍板<br/>方案、验收标准及总时长"}
    G -->|不通过| B
    G -->|通过| H["Codex<br/>任务拆解 · 设置时间闸 · 调度"]
    H --> I["Codex<br/>核心与复杂任务"]
    H --> K["DSH<br/>任务量大且规则明确"]
    I --> W["Codex<br/>汇总原始结果供 AI 与研究使用"]
    K --> W
    W --> J["Gemini 4 Neon High<br/>制作给用户看的文字、图表和其他成果"]
    W --> L["GPT-6.2 Sol 高推理<br/>由未参与实施的会话独立验收"]
    J --> L
    L --> M{"验收通过？"}
    M -->|通过| N["主控交付 Gemini 制作的用户版结果<br/>有文献时逐篇列论文及 Gemini 总结"]
    M -->|不通过或证据不足| T{"是否在获批范围内<br/>且未超时、已返工少于两轮？"}
    T -->|允许| R["Codex 分析失败原因<br/>制定针对性返工方案"]
    R --> H
    T -->|超时、达到上限或需要调整范围| S["停止自动返工<br/>保留现场 · 汇报问题"]
    S --> U{"你 · 决定下一步"}
    U -->|追加预算| R
    U -->|调整方案| B
    U -->|终止| V["任务终止 · 保留成果"]
    N --> O["任务完成"]
    classDef codex fill:#e3f2eb,stroke:#399574,color:#172c24
    classDef gemini fill:#e8f0ff,stroke:#5284ee,color:#182d55
    classDef opus fill:#fff0df,stroke:#c68b4b,color:#57381a
    classDef dsh fill:#f0e9fa,stroke:#9472ce,color:#372654
    classDef human fill:#edf0f4,stroke:#78869c,color:#253244
    classDef gate fill:#fff0dc,stroke:#e58b24,color:#8a490b
    class B,C,F,H,I,L,N,R,W,X codex
    class E,J,P gemini
    class D opus
    class K dsh
    class A,G,O,U,V human
    class T,S gate
~~~

运行中达到总时间上限时直接进入 S。证据不足且在本轮无法补齐时，记录缺口并交用户决策。追加预算只恢复获批范围内的工作。
