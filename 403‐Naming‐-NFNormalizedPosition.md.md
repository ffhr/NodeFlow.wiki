# 403-Naming-NFNormalizedPosition.md

---

## NFNormalizedPosition: Normalized Coordinate DataType

### Key Decision Summary
| Aspect              | Choice                   | Rationale                                                                 |
|---------------------|--------------------------|---------------------------------------------------------------------------|
| **Final Name**      | `NFNormalizedPosition`   | Combines "normalized" clarity with coordinate system context             |
| **Range**           | -1.0 to 1.0              | Center-relative positioning with overflow prevention                     |
| **Primary Use**     | Cross-diagram positions  | Consistent scaling across viewports/resolutions                          |
| **Validation**      | Built-in asserts         | Guarantees data integrity at creation time                               |

---

### Alternative Names Evaluation
Candidate Name             | Clarity | Specificity | Score | Reason for Rejection
---------------------------|---------|-------------|-------|----------------------
`NFCenteredCoordinates`    | 85      | 90          | 87/100| Implies only center-relative use
`NFRelativePosition`       | 80      | 85          | 83/100| Too generic (relative to what?)
`NFUnitPosition`           | 75      | 80          | 78/100| Unclear unit context
`NFCentroidOffset`         | 65      | 75          | 70/100| Overly technical term

---

### Core Implementation
```dart
/// Represents position relative to diagram center with 
/// guaranteed [-1,1] range for Firestore-safe storage
class NFNormalizedPosition {
  final double x; // -1=left, 0=center, +1=right
  final double y; // -1=top, 0=center, +1=bottom

  const NFNormalizedPosition({
    required this.x,
    required this.y
  }) : assert(x >= -1.0 && x <= 1.0, 'X coordinate out of range (-1 to 1)'),
       assert(y >= -1.0 && y <= 1.0, 'Y coordinate out of range (-1 to 1)');

  // Auto-clamping constructor
  factory NFNormalizedPosition.safe(double x, double y) {
    return NFNormalizedPosition(
      x: x.clamp(-1.0, 1.0),
      y: y.clamp(-1.0, 1.0)
    );
  }
}