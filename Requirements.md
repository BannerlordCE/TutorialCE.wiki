# Requirements (Req*)

Requirements determine whether an event can trigger.

---

## 1. Common Requirement Tags

| Tag | Purpose |
|------|---------|
| `ReqHeroMinAge` | Minimum age |
| `ReqHeroHealthBelowPercentage` | HP threshold |
| `ReqTroopsAbove` | Minimum troops |
| `ReqFemaleCaptivesAbove` | Female captive requirement |
| `ReqGoldBelow` | Gold limit |
| `ReqMoraleBelow` | Morale requirement |

---

## 2. Examples

### Captive Event

```xml
<ReqHeroHealthBelowPercentage>40</ReqHeroHealthBelowPercentage>
<ReqHeroCaptorRelationBelow>-10</ReqHeroCaptorRelationBelow>
```

### Captor Event

```xml
<ReqFemaleCaptivesAbove>2</ReqFemaleCaptivesAbove>
```

### Random Event

```xml
<ReqMoraleBelow>40</ReqMoraleBelow>
```

---

## Next Page

➡️ [Options & Consequences](Options-and-Consequences.md)
