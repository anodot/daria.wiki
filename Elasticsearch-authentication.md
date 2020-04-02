## Basic auth


Right now this option is available only for file-based configuration.

Create a file with the following config:

**Source config**
```json
[
  {
    "type": "elastic",
    "name": "test_elastic",
    "config": {
      "conf.httpUris": ["es:9200"],
      "conf.index": "test*",
      "query_interval_sec": 5,
      "conf.offsetField": "timestamp",
      "conf.initialOffset": "now-3d/d",
      "conf.useSecurity": true,
      "conf.securityConfig.securityMode": "BASIC",
      "conf.securityConfig.securityUser": "user:password",
      "conf.securityConfig.sslTrustStorePath": "/path/to/truststore/file",
      "conf.securityConfig.sslTrustStorePassword": "password"
    }
  }
]
```
