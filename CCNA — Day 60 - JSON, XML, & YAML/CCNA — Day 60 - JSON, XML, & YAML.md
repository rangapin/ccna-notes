# Day 60 — JSON, XML, & YAML

## Data Serialisation

**Serialisation** converts structured data to a representation that can be stored or sent. **Deserialisation** reconstructs the data. JSON and XML are common in APIs. YAML is common in configuration and automation.

## JSON

**JavaScript Object Notation (JSON)** uses objects and arrays. Objects are unordered collections of name–value pairs. Arrays are ordered. Strings and object names use double quotes.

| JSON value | Example |
| --- | --- |
| String | `"up"` |
| Number | `1000` |
| Boolean | `true` or `false` |
| Null | `null` |
| Object | `{"name": "GigabitEthernet0/1"}` |
| Array | `[10, 20]` |

Instances of a name in the same object should be unique. Separate entries with commas. Standard JSON allows neither trailing commas nor comments.

## The Same Data in Three Formats

**JSON** uses braces for objects and brackets for arrays.

```json
{
  "interface": {
    "name": "GigabitEthernet0/1",
    "enabled": true,
    "vlans": [10, 20]
  }
}
```

**Extensible Markup Language (XML)** uses nested elements. Tags are case-sensitive and must match. A well-formed document has one root element. Text such as `true` gets its intended type from a schema or application.

```xml
<interface>
  <name>GigabitEthernet0/1</name>
  <enabled>true</enabled>
  <vlans>
    <vlan>10</vlan>
    <vlan>20</vlan>
  </vlans>
</interface>
```

**YAML** uses indentation for nesting, `key: value` for mappings and dashes for sequence items. Indent with spaces.

```yaml
interface:
  name: GigabitEthernet0/1
  enabled: true
  vlans:
    - 10
    - 20
```
