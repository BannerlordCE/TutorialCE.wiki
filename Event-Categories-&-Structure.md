# Event Categories & Structure

This page explains the required structure of a CEEvent and the event categories defined by the XSD.

---

## 1. Mandatory Structure

Every CEEvent must contain at least:

```xml
<CEEvent>
    <Name>event_name</Name>
    <Text>Event text...</Text>

    <MultipleRestrictedListOfFlags>
        <RestrictedListOfFlags>Random</RestrictedListOfFlags>
    </MultipleRestrictedListOfFlags>
</CEEvent>
