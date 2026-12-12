# CCNA — Day 60: JSON, XML, & YAML

## Data Serialization

**Data serialization** is the process of converting data into a standardized format or structure that can be stored in a file or transmitted over a network and reconstructed later by another application.

Serialization allows different applications to exchange data in a format both can understand.

Common serialization formats used in network automation include:

- **JSON** — JavaScript Object Notation
- **XML** — Extensible Markup Language
- **YAML** — YAML Ain't Markup Language

REST APIs commonly use **JSON** or **XML**.

---

## JSON

**JSON (JavaScript Object Notation)** is a human-readable data-interchange format. It was derived from JavaScript but is language-independent.

Spaces and line breaks between JSON tokens are optional. Spaces inside a quoted string are part of the value.

JSON has four primitive data types and two structured data types.

| Type | Description | Example |
| --- | --- | --- |
| **String** | Text surrounded by double quotes | `"up"` |
| **Number** | Numeric value without quotes | `1000` |
| **Boolean** | `true` or `false` | `true` |
| **Null** | Intentional absence of a value | `null` |
| **Object** | Collection of key-value pairs | `{...}` |
| **Array** | Ordered series of values | `[...]` |

> **Memory aid:** Read the first character. **{ }** groups named fields, **[ ]** groups ordered items, and quotes turn `"123"` into text.

---

## JSON Objects

A JSON **object** is an unordered collection of key-value pairs enclosed in curly braces `{}`.

The key is a string. A colon separates each key from its value, and commas separate multiple pairs.

```text
{
  "interface": "GigabitEthernet1/1",
  "is_up": true,
  "ip_address": "192.168.1.1",
  "speed": 1000
}
```

<br>
A value can itself be another object, creating a **nested object**.

---

## Read the same two interfaces in three formats

### JSON arrays

An **array** is an ordered list in `[]`. Each item here is an object in `{}`.

```json
{
  "interfaces": [
    {"name": "Gi0/1", "enabled": true},
    {"name": "Gi0/2", "enabled": false}
  ]
}
```

Using zero-based indexing, `interfaces[1].enabled` selects the **second** interface and returns the Boolean `false`. Quoting `"false"` would make it a string. JSON arrays can contain different value types.

## XML

**XML (Extensible Markup Language)** represents the hierarchy with nested opening and closing tags.

```xml
<interfaces>
  <interface>
    <name>Gi0/1</name>
    <enabled>true</enabled>
  </interface>
  <interface>
    <name>Gi0/2</name>
    <enabled>false</enabled>
  </interface>
</interfaces>
```

Each `<interface>` groups one name with its setting. Without a schema, the element contents are text.

## YAML

**YAML (YAML Ain’t Markup Language)** uses indentation for structure. Each hyphen starts a list item. The optional `---` marks the start of a document.

```yaml
---
interfaces:
  - name: Gi0/1
    enabled: true
  - name: Gi0/2
    enabled: false
```

## JSON vs XML vs YAML

| Feature | JSON | XML | YAML |
| --- | --- | --- | --- |
| Key syntax | `"key": value` | `<key>value</key>` | `key: value` |
| Lists | Arrays `[]` | Nested elements | `-` list items |
| How nesting is shown | Braces and brackets | Nested tags | Indentation |
| Common REST API format | Yes | Yes | Less common |
| Human readability | High | More verbose | Very high |
