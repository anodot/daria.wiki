File config

Property | Type | Description
---------|------|------------
`type` | String | Specify destination type. Supported values - `http`
`host_id` | String | Unique identifier for the agent installation
`access_key` | String | Anodot access key. Please follow the [instructions](https://support.anodot.com/hc/en-us/articles/360002631114-Token-Management-#AccessKeys) to get it
`config` | Object | Destination configuration


#### `config` object properties:
Property | Type | Required | Description
---------|------|----------| -----------
`url` | String | Yes | URL of an Anodot application where all data will be transferred
`token` | String | Yes | Anodot data collection token. Open your Anodot account, go to Settings > API tokens > Data Collection > Copy
`conf.client.useProxy` | bool | No | If use proxy for connection to Anodot
