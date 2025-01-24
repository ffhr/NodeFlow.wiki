# 401 - Naming Prefix Strategy

<!--
  Maintainer Notice:
  This naming convention ensures API stability - changes require core team approval.
  Last updated: 2023-11-15
-->

## Core Diagram Entity: Why `NFDiagram`?

### 🏆 Final Choice: `NFDiagram` (95/100)
```dart
NFDiagram(
  nodes: [NFNode(...)],
  edges: [NFEdge(...)]
)
```

**Winning Attributes**:
✅ **Universal Recognition**  
✅ **Namespace Safety** (No Flutter/Firestore collisions)  
✅ **Domain Neutrality** (Works for all node-based systems)  
✅ **Future-Proof Structure** (Supports nested diagrams)

[//]: # (Hidden: Add versioning policy link when available)

---

## 📊 Evaluation Matrix

### Comparison of Top Candidates
| Name           | Clarity | Specificity | Safety | Extensibility | **Total** |
|----------------|---------|-------------|--------|---------------|-----------|
| `NFDiagram`    | 35/35   | 28/30       | 20/20  | 12/15         | **95**    |
| `NFSchematic`  | 25/35   | 27/30       | 20/20  | 13/15         | **85**    |
| `NFBlueprint`  | 28/35   | 24/30       | 18/20  | 10/15         | **80**    |

<!--
  Scoring Methodology:
  - Clarity: How instantly recognizable the term is
  - Specificity: Precision for node-edge relationships
  - Safety: Collision risk with Flutter/Firestore
  - Extensibility: Ability to handle future features
-->

---

## 🚫 Rejected Alternatives

### 1. `NFCanvas` (70/100)
```dart
// Conflict example with Flutter core
import 'dart:ui' show Canvas;

class NFCanvas { ... } // ❌ Ambiguous usage
```

**Why Rejected**:  
⚠️ Collides with `dart:ui.Canvas`  
⚠️ Implies only rendering surface, not data model

### 2. `NFGraph` (65/100)
**Confusion Risks**:  
- Data charts (bar/pie graphs) ≠ node graphs  
- Mathematical graph theory terminology

---

## 🔮 Future-Proofing Strategy

### Reserved Namespace Hierarchy
```text
NFDiagram
├── NFNode
│    ├── NFInputPort
│    └── NFOutputPort
├── NFEdge
├── NFViewport
└── NFDiagramMetadata
```

**Rules**:  
1. `NF` prefix mandatory for all public entities
2. Suffix indicates role:
   - `*Controller` (Interaction handlers)
   - `*Metadata` (Serialization helpers)
   - `*Provider` (State management)

<!--
  Roadmap:
  - 2024 Q2: Introduce NFCanvasController
  - 2024 Q3: Add NFDiagramBundle for versioning
-->

---

## 💻 Real-World Implementation

### Basic Usage
```dart
final diagram = NFDiagram(
  nodes: [
    NFNode(
      id: 'start',
      type: NFNodeType.trigger,
      position: NFVector(100, 100)
    )
  ],
  edges: [
    NFEdge(
      source: 'start',
      target: 'process',
      connector: NFBezierConnector()
    )
  ]
);

// Serialization example
final json = diagram.toJson(); 
// Contains only NF-prefixed keys
```

### Firestore Compatibility
```dart
@JsonSerializable()
class NFDiagram {
  @JsonKey(name: 'nf_nodes')
  List<NFNode> nodes;
  
  // Explicitly namespaced JSON keys
  Map<String,dynamic> toJson() => _$NFDiagramToJson(this);
}
```

---

## ⚠️ Breaking Change Policy

1. **Major versions only** (semver v1.0.0 → v2.0.0)  
2. 6-month deprecation cycle for removed features  
3. Migration guides required for all namespace changes

```mermaid
graph LR
  A[Proposed Change] --> B{Breaking?}
  B -->|Yes| C[Version Bump + RFC]
  B -->|No| D[Patch Release]
```

---

<!--
  Revision History (Hidden in preview):
  - 2023-11-01: Initial draft
  - 2023-11-15: Added Firestore serialization example
-->