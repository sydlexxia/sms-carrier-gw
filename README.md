# SMS Carrier Gateway List

A comprehensive reference list of SMS-to-email gateway addresses for mobile carriers worldwide, available in Text, JSON, and XML formats.

## Formats and Structure

### 1. Plain Text (`smssorted.txt`)
The text file follows a space-delimited format (single or multiple spaces) between the carrier name and the gateway address.
```
Carrier Name cellnumber@gateway.domain
```

### 2. JSON (`smssorted.json`)
The JSON file consists of an array of objects.
**Structure Example:**
```json
[
  {
    "carrier_name": "AT&T Wireless",
    "sms_gateway": "txt.att.net"
  }
]
```
**JSON Schema:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "carrier_name": { "type": "string" },
      "sms_gateway": { "type": "string" }
    },
    "required": ["carrier_name", "sms_gateway"]
  }
}
```

### 3. XML (`smssorted.xml`)
The XML file uses a hierarchical structure under a root element.
**Structure Example:**
```xml
<sms_gateways>
  <carrier>
    <name>AT&amp;T Wireless</name>
    <sms_gateway>txt.att.net</sms_gateway>
  </carrier>
</sms_gateways>
```
**XSD Schema:**
```xml
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="sms_gateways">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="carrier" maxOccurs="unbounded" minOccurs="0">
          <xs:complexType>
            <xs:sequence>
              <xs:element type="xs:string" name="name"/>
              <xs:element type="xs:string" name="sms_gateway"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

## Data Validation
- **Carrier Name:** Must be a non-empty string. Special characters (like `&`) are escaped as `&amp;` in XML.
- **SMS Gateway:** Must follow standard domain naming conventions (e.g., `txt.att.net`).
- **Uniqueness:** The list is deduplicated and sorted alphabetically by carrier name.

## Usage & API Integration

### Direct Access (Raw GitHub Content)
You can consume these files directly as "API endpoints" for your applications:
- **Text:** `https://raw.githubusercontent.com/sydlexxia/sms-carrier-gw/main/smssorted.txt`
- **JSON:** `https://raw.githubusercontent.com/sydlexxia/sms-carrier-gw/main/smssorted.json`
- **XML:** `https://raw.githubusercontent.com/sydlexxia/sms-carrier-gw/main/smssorted.xml`

### Implementation Examples

**Python (JSON):**
```python
import requests
data = requests.get("https://raw.githubusercontent.com/sydlexxia/sms-carrier-gw/main/smssorted.json").json()
print(data[0]['carrier_name'])
```

**JavaScript (JSON/Fetch):**
```javascript
fetch('https://raw.githubusercontent.com/sydlexxia/sms-carrier-gw/main/smssorted.json')
  .then(response => response.json())
  .then(data => console.log(data));
```

---

> [!CAUTION]
> **Important Note:** Several major carriers (including AT&T and Verizon) have announced plans to phase out or significantly restrict public email-to-SMS/MMS gateways starting in 2025. Reliability for these services may decrease over time.

## Contents
Contains 231 SMS gateway entries for carriers worldwide, alphabetically sorted by carrier name.
