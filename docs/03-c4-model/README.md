# C4 model: architecture diagrams

The C4 model (https://c4model.com) shows the architecture as maps at different zoom levels. Each level answers one question for one audience. The diagrams here are the single source: [arc42](../02-arc42/README.md) and the [RTM](../05-rtm/README.md) link to them instead of copying them.

| Level | Diagram | Page | Shows | Audience |
|-------|---------|------|-------|----------|
| 1 | System context | [01-system-context.md](01-system-context.md) | The sketch collection as one box, the student and the external tools and boards | Everyone |
| 2 | Container | [02-container.md](02-container.md) | The sketch groups, the simulation projects and the external tools | Technical people |
| 3 | Component | [03-component.md](03-component.md) | The main parts of the assessment sketches | Developers |
| 4 | Code | [04-code.md](04-code.md) | Not applicable: no classes or entities | Developers |
| + | Deployment | [05-deployment.md](05-deployment.md) | How a sketch gets from the IDE to the board | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same name is used in every level, in arc42, in the ADRs and in the RTM.
6. Only what the code or config shows. Platform behaviour that the code relies on is marked `(inferred)`.

The sketches are standalone programs, so the usual web-app levels do not map one to one. The container is one sketch group, and a component is one sketch or a pair with the same pattern.

**Evidence:** `ARCHITECTURE.md`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 2/Code/code2/code2.ino`
