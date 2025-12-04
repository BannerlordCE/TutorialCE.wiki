# Skills & Traits

CEEvents can require or modify skills and traits.

---

## 1. Skill Requirements

```xml
<SkillsRequired>
    <SkillRequired Id="Roguery" Min="60" Ref="Hero"/>
</SkillsRequired>
```

---

## 2. Trait Requirements

```xml
<TraitsRequired>
    <TraitRequired Id="Mercy" Min="1" Ref="Hero"/>
</TraitsRequired>
```

---

## 3. Skill Leveling

```xml
<SkillsToLevel>
    <Skill Id="Riding" ByLevel="2" Color="Green"/>
</SkillsToLevel>
```

---

## 4. Trait Leveling

```xml
<TraitsToLevel>
    <Trait Id="Valor" ByLevel="1" Color="Magenta"/>
</TraitsToLevel>
```

---

## Next Page

➡️ [Progress & Delay Events](Progress-and-Delay-Events.md)
