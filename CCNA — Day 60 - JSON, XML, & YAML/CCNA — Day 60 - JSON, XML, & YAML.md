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

Whitespace is **not significant** in JSON.

JSON has four primitive data types and two structured data types.

| Type | Description | Example |
| --- | --- | --- |
| **String** | Text surrounded by double quotes | `"up"` |
| **Number** | Numeric value without quotes | `1000` |
| **Boolean** | `true` or `false` | `true` |
| **Null** | Intentional absence of a value | `null` |
| **Object** | Collection of key-value pairs | `{...}` |
| **Array** | Ordered series of values | `[...]` |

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

## JSON Arrays

A JSON **array** is a series of values enclosed in square brackets `[]` and separated by commas.

```text
{
  "interfaces": [
    "GigabitEthernet1/1",
    "GigabitEthernet1/2",
    "GigabitEthernet1/3"
  ]
}
```

<br>
Array elements do not all have to use the same data type.

---

## XML

**XML** stands for **Extensible Markup Language**.

XML represents data using opening and closing tags:

```text
<interface>GigabitEthernet1/1</interface>
<status>up</status>
<ip_address>192.168.1.1</ip_address>
```

<br>
An element uses the structure:

```text
<key>value</key>
```

XML elements can be nested to represent hierarchical data.

Whitespace is generally **not significant** for the structure of the XML data shown here.

---

## YAML

**YAML** stands for **YAML Ain't Markup Language**.

YAML is designed to be highly human-readable. Unlike JSON and XML, **whitespace and indentation are significant** because indentation represents structure.

YAML documents commonly begin with:

```text
---
```

Key-value pairs use a colon:

```text
interface: GigabitEthernet1/1
status: up
ip_address: 192.168.1.1
```

A hyphen `-` identifies an item in a list:

```text
interfaces:
  - GigabitEthernet1/1
  - GigabitEthernet1/2
  - GigabitEthernet1/3
```

---

## JSON vs XML vs YAML

| Feature | JSON | XML | YAML |
| --- | --- | --- | --- |
| Key syntax | `"key": value` | `<key>value</key>` | `key: value` |
| Lists | Arrays `[]` | Nested elements | `-` list items |
| Whitespace significant | No | No | **Yes** |
| Common REST API format | Yes | Yes | Less common |
| Human readability | High | More verbose | Very high |
