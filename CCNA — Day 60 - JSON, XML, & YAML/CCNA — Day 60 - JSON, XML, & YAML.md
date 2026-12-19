# JSON, XML and YAML

Structured data formats allow programs and network devices to exchange configuration, state and API responses.

## 1. JSON

**JavaScript Object Notation (JSON)** is a text-based data format widely used by REST APIs.

| Data type | Example |
| --- | --- |
| String | `"SW1"` |
| Number | `10` |
| Boolean | `true` or `false` |
| Null | `null` |
| Object | `{"hostname": "SW1"}` |
| Array | `[10, 20]` |

An object contains key-value pairs; an array is an ordered list of values. Objects and arrays can be nested.

```json
{
  "hostname": "SW1",
  "management_ip": "192.168.1.10",
  "enabled": true,
  "vlans": [10, 20]
}
```

- Objects use braces; arrays use square brackets.
- Keys and strings require double quotes.
- A colon separates key from value; commas separate elements.
- Standard JSON does not allow comments or trailing commas.
- Whitespace outside strings does not change the data.

## 2. XML

**Extensible Markup Language (XML)** uses nested elements defined by tags. NETCONF commonly uses XML.

```xml
<device>
  <hostname>SW1</hostname>
  <management_ip>192.168.1.10</management_ip>
  <enabled>true</enabled>
  <vlans>
    <vlan>10</vlan>
    <vlan>20</vlan>
  </vlans>
</device>
```

Each opening tag normally has a matching closing tag. A document has one root element. Elements can also contain attributes, e.g. `<vlan id="10"/>`.

Unlike JSON, XML does not intrinsically distinguish a number from text without an agreed schema.

## 3. YAML

**YAML Ain't Markup Language (YAML)** is designed for human-readable structured data. It is common in Ansible and Docker Compose.

```yaml
---
hostname: SW1
management_ip: 192.168.1.10
enabled: true
vlans:
  - 10
  - 20
```

- A mapping contains key-value pairs.
- Indentation using spaces defines nesting; do not use tabs.
- A dash introduces a list item.
- `#` starts a comment; `---` optionally begins a document.
- Quotes are optional for many strings, but useful to prevent unwanted type interpretation.

JSON is a subset of YAML 1.2.

## 4. Compare the formats

| Format | Recognize by | Common use |
| --- | --- | --- |
| JSON | Braces, quoted keys, arrays | REST API payloads |
| XML | Opening/closing tags | NETCONF, XML API payloads |
| YAML | Indentation, key-value pairs, dashes | Infrastructure configuration/playbooks |

All three examples represent the same device information. The syntax differs; the data's intended meaning does not.
