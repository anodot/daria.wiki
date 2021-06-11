Daria agent provides API endpoints that allow you to get triggered alerts of your Anodot account.

* `/alert/status` - get alert status by alert group name.

Parameter | Type | Required | Description
----------|------|----------|------------
`alertName` | String | Yes  | Name of an alert group
`host`      | String | No   | Value of the host dimension of alert metrics
`startTime` | Integer| No   | Retrieve alerts which started after this time (epoch time), default one week

Request example:

`curl -X GET http://locahost:8080/alert/status?alertName=drop_in_bps&host=us_host18`

Response:

`{
  "status": "OPEN"
}`


* `/alerts` - get all alerts by status

Parameter | Type | Required | Description
----------|------|----------|------------
`status`    | String | Yes  | Get alerts wit status: `OPEN`, `CLOSE`
`sort`      | String | No   | Sort alerts by field, possible values: `startTime`, `updateTime`, `duration`, `score`, `metrics`. Default - `updateTime`
`order`     | String | No   | Alerts sort order: `asc`, `desc`. Default - `desc`
`startTime` | Integer| No   | Retrieve alerts which started after this time (epoch time), default one week