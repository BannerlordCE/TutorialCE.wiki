# Options & Consequences

Options define interactive player decisions and their results.

---

## 1. Option Structure

```xml
<Option>
    <Order>0</Order>
    <MultipleRestrictedListOfConsequences>
        <RestrictedListOfConsequences>ChangeGold</RestrictedListOfConsequences>
    </MultipleRestrictedListOfConsequences>
    <OptionText>Search the barrel</OptionText>
    <GoldTotal>R 10 50</GoldTotal>
</Option>
```

---

## 2. Consequence Types

| Consequence | Description |
|-------------|-------------|
| `ChangeGold` | Adjusts gold |
| `ChangeMorale` | Adjusts morale |
| `ChangeRelation` | Relationship change |
| `AttemptEscape` | Escape roll |
| `Escape` | Guaranteed escape |
| `StartBattle` | Initiates combat |
| `Continue` | Closes event |
| `Trade` | Opens trade menu |
| `Strip` | Clothing modification |

---

## Next Page

➡️ [Skills & Traits](Skills-and-Traits.md)
