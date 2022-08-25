
#### Supported Integrations

Clickhouse, File\Directory, Impala, Microsoft SQL, MongoDB, MySQL, Oracle, PostgreSQL, PromQL, Sage, Victoriametrics    


#### Properties list

Property | Required |  Value type | Description
---------|----------|----------------------------|------------
`dvpConfig` | no | Object | Defines the way missing data points will be completed in this schema
`baseRollup` | yes | String | Defines which is the minimal Anodot rollup to complete the data for. The possible values are: SHORTROLLUP (1 minute), MEDIUMROLLUP (5 minutes), LONGROLLUP (1 hour), LONGLONGROLLUP (1 day), WEEKLY (1 week). Default: MEDIUMROLLUP
`maxDVPDurationHours ` | yes | Integer | The number of hours Anodot will complete missing data points for a metric. The maximal completion period depends on the stream's interval. Daily streams can be filled up to 31 days (744 hours), hourly streams up to 7 days (168 hours) and less than hourly streams can be filled up to 1 day (24 hours)
`preventNoData` | no | Boolean | Keep this as "true". If not provided, will be set automatically
`gaugeValue / counterValue` | no | Object | The definition for gauge (average) or counter (sum) aggregation type measures in the stream related to this schema
`keepLastValue` | no | Boolean | True - use the last received value as the completion value. False - set the completion value manually. Default: false
`value` | no | Float | The completion value to use, in case keepLastValue is false. Default: 0.0

#### Example 1.
```json
"dvpConfig": {
  "baseRollup": "LONGROLLUP",
  "maxDVPDurationHours": 24,
  "gaugeValue": {
    "keepLastValue": true
  },
  "counterValue": {
    "value": 0
  }
}
```

#### Example 2.
```json
"dvpConfig": {
  "baseRollup": "LONGLONGROLLUP",
  "maxDVPDurationHours": 168,
  "preventNoData": true,
  "gaugeValue": {
    "keepLastValue": true,
    "value": 0.0
  },
  "counterValue": {
    "keepLastValue": false,
    "value": 0.0
  }
}
```