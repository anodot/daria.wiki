* [Source file config](#source-file-config)
* [Pipeline file config](#pipeline-file-config)


### Source file config

Property | Type | Description
---------|------|------------
`type` | String | Specify source type. Value - `prtg`
`name` | String | Unique source name - also the config filename
`config` | Object | Source configuration

#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
`url` | String | Yes | URL to fetch data from
`verify_ssl` | Boolean | No | whether to verify SSL certificate when connecting via HTTPS, default: `true`
`authentication` | Object | No | Authentication details config

#### `authentication` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
`type` | String | No | Authentication type. Available options: `['basic']`
`username` | String | No | Authentication username
`password` | String | No | Authentication password

#### Example
```json
[
  {
    "name": "test_prtg_xml",
    "type": "prtg",
    "config": {
      "url": "http://some_host:80/file.xml",
      "authentication": {
        "type": "basic",
        "username": "admin",
        "password": "admin"
      }
    }
  }
]
```

### Pipeline file config
