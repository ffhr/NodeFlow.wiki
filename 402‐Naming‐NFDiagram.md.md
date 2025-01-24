# 402 - Naming: NFDiagram

<!--
  Decision Record: 
  Finalized on 2023-11-15 via RFC #12
  Voting: 8 Approve, 1 Abstain
-->

## 🏆 Chosen Name: `NFDiagram`

### Final Evaluation Score: 95/100
| Criteria          | Score | Rationale                                  |
|-------------------|-------|--------------------------------------------|
| **Clarity**       | 35/35 | Universally understood as node-edge system |
| **Specificity**   | 28/30 | Explicitly excludes non-diagram contexts   |
| **Namespace Safety** | 20/20 | No collisions in Flutter/Firestore         |
| **Extensibility** | 12/15 | Supports nested diagrams                   |

---

## 🆚 Alternatives Analysis

### Rejected Candidates
| Name           | Flaw                                  | Conflict Example                  |
|----------------|---------------------------------------|-----------------------------------|
| `NFCanvas`     | Collides with `dart:ui.Canvas`        | `flutter build` fails             |
| `NFGraph`      | Misinterpreted as data charts         | Confusion in analytics contexts   |
| `NFBlueprint`  | Overly tied to CAD systems            | Limits non-engineering use cases  |

---

## ✅ Why `NFDiagram` Works

### 1. Serialization Safety
```json
{
  "nf_nodes": [...],
  "nf_edges": [...] 
  // Explicit prefix avoids Firestore field collisions
}
```

### 2. IDE Autocompletion
```dart
// Type 'NFD' to see:
// - NFDiagram
// - NFDiagramMetadata
// - NFDiagramController
```

### 3. Future-Proof Hierarchy
```text
NFDiagram
└── NFSubDiagram  // Added in v2.0 without breaking changes
```

---

## ⚠️ Historical Lesson: Why Not `Canvas`?
In early prototypes (v0.3):
```dart
// Caused rendering conflicts with Flutter
class NFCanvas {
  final Canvas flutterCanvas; // ❌ Name collision
}
```
**Outcome**: Required painful migration to `NFDiagram` in v0.4.

---

## 📜 Governance Rules for `NFDiagram`
1. **Deprecation Policy**:  
   Any rename requires 12-month advance notice.  
2. **Aliasing Ban**:  
   No `typedef Diagram = NFDiagram` allowed.  
3. **JSON Backward Compatibility**:  
   Old `"diagram"` field still supported until v3.0.  

```yaml
# pubspec.yaml enforcement
dependency_overrides:
  conflicting_packages:
    # Block packages using old names
    'flutter_canvas': '>=0.4 <0.5' 
```