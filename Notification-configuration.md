Defines cases when agent will send notification to anodot.
Use `notifications` property to configurate notifications.
 
### Notifications properties
Property | Type | Description
---------|----------|------------------
`no_data` |  `string` | Max delay between sending data, if a delay is biggest than "no data notification period" + `interval`, agent will send notification about this
`no_data_dvp` | `string` | Required `no_data` property. Set special max delay if DVP is enabled. By default is 24 hours

### Example
```
{
    "source": "source",
    "pipeline_id": "pipeline_id",
    "values": {
      "number": "gauge"
    },
    "dimensions": [
      "txt"
    ],
    "timestamp": {
      "name": "time",
      "type": "string",
      "format": "yyyy-MM-dd HH:mm:ss.SSSSSSS"
    },
    "notifications": {
    	"no_data" : "2h 30m",
    	"no_data_dvp": "12h"
    }
}
```