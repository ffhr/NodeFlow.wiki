# 401 - Naming Prefix Strategy

<!-- 
  Maintainer Guideline: 
  This document defines universal naming rules for all core entities.
  Changes require RFC (Request for Comments) approval.
-->

## Core Naming Principles

### 🎯 Evaluation Criteria
| Factor               | Weight | Description                                  |
|----------------------|--------|----------------------------------------------|
| **Clarity**          | 35%    | Instantly recognizable across domains       |
| **Specificity**      | 30%    | Unambiguously describes entity's role       |
| **Namespace Safety** | 20%    | Avoids conflicts with Flutter/Firestore     |
| **Extensibility**    | 15%    | Supports future features without renaming   |

---

## 📜 Mandatory Conventions

### 1. Prefix Requirements
- All public entities **must** use the `[Prefix]` namespace (e.g., `NF`).
- Exception: Private/internal classes not exposed to end-users.

### 2. Suffix Standards
| Suffix       | Usage Example          | Purpose                          |
|--------------|------------------------|----------------------------------|
| `Controller` | `[Prefix]CanvasController` | Handles user interactions        |
| `Metadata`   | `[Prefix]DiagramMetadata`  | Serialization/deserialization    |
| `Provider`   | `[Prefix]StateProvider`    | Manages cross-component state    |

---

## 🔄 Versioning Policy
```mermaid
graph TD
  A[API Change Proposal] --> B{Breaking?}
  B -->|Yes| C[Major Version Bump + Migration Guide]
  B -->|No| D[Minor/Patch Release]
```

---

## 🚫 Conflict Avoidance Rules
1. **Flutter Core**:  
   Scan `dart:ui` and `package:flutter` before finalizing names.  
   Example: Avoid `Canvas`, `Painter`, `Stream`.  

2. **Firestore**:  
   Ensure JSON keys don’t collide with common Firestore fields like `id`, `path`.

---

## Real-World Implementation Framework
```dart
// Generic structure (replace [Entity] with actual name)
class [Prefix][Entity] {
  final List<[Prefix]Node> nodes;
  final List<[Prefix]Edge> edges;

  Map<String,dynamic> toJson() {
    return {
      '[prefix]_nodes': nodes.map((n) => n.toJson()).toList(),
      '[prefix]_edges': edges.map((e) => e.toJson()).toList(),
    };
  }
}
```

<!--
  Hidden: See entity-specific docs (e.g., 401-Naming-NFDiagram.md) 
  for concrete implementations.
-->