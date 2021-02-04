# Transformations

All transformations are specified in a CSV file. In each row, you specify a result dimension, value, and condition. Rules are applied in the order they appear in the file.

### Example:

Source:
```json
[
  {"country": "Australia", "value": 1},
  {"country": "Russia", "value": 1},
]
```

Transformations file:
```csv
country_code,AU,'country' == 'Australia'
country_code,RU,'country' == 'Russia'
```

Result:
```json
[
  {
    "properties": {"country": "Australia", "country_code": "AU", "target_type": "counter", "what": "count"},
    "value": 1
  },
  {
    "properties": {"country": "Russia", "country_code": "RU", "target_type": "counter", "what": "count"},
    "value": 1
  }
]
```