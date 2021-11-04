Grok is a great way to parse unstructured log data into something more structured that we can convert to anodot metrics.

Grok works by combining text patterns into something that matches your logs.

The syntax for a grok pattern is `%{SYNTAX:SEMANTIC}`

The `SYNTAX` is the name of the pattern that will match your text. For example, `3.44` will be matched by the `NUMBER` pattern and `55.3.244.1` will be matched by the `IP` pattern. 

The `SEMANTIC` is the identifier you give to the piece of text being matched. For example, `3.44` could be the duration of an event, so you could call it simply duration. Further, a string `55.3.244.1` might identify the client making a request.

For the above example, grok pattern will look like this:
```
%{NUMBER:duration} %{IP:client}
```

### Examples:

Assuming you want to stream such a kind of messages to Anodot:
```
55.3.244.1 GET /index.html 15824 0.043 1584531391
```

The grok pattern will be:
```
%{IP:client} %{WORD:method} %{URIPATHPARAM:request} %{NUMBER:bytes} %{NUMBER:duration} %{NONNEGINT:timestamp}
```

So in the source configuration, you will have:
```
Data format (JSON, DELIMITED, AVRO, LOG) [JSON]: LOG
Custom grok patterns file path []: 
Grok pattern: %{IP:client} %{WORD:method} %{URIPATHPARAM:request} %{NUMBER:bytes} %{NUMBER:duration} %{NONNEGINT:timestamp}
```

In the source config file:
```json
{
  "type": "splunk",
  "name": "log",
  "config": {
    "conf.dataFormat": "LOG",
    "conf.dataFormatConfig.grokPattern": "%{IP:client} %{WORD:method} %{URIPATHPARAM:request} %{NUMBER:bytes} %{NUMBER:duration} %{NONNEGINT:timestamp}"
  }
}
```

After the message is transformed with this grok pattern it will look like this:
```json
{
  "client": "55.3.244.1",
  "method": "GET",
  "request": "/index.html",
  "bytes": "15824",
  "duration": "0.043",
  "timestamp": "1584531391"
}
```

Now we can transform it to Anodot format with pipeline configuration:
```
> agent pipeline create
Choose source config (log) [log]: 
Pipeline ID (must be unique): test_log
Count records? [y/N]: y
Measurement name: request_count
Value columns with target types. Example - property:counter property2:gauge []: bytes:gauge duration:gauge
Measurement names. Example -  property:what property2:what2 []: bytes:request_bytes duration:request_duration
Timestamp property name: timestamp
Timestamp property type (string, unix, unix_ms) [unix]: 
Required dimensions [[]]: request method
Optional dimensions [[]]:
Created pipeline test_log
```

We will have three measurements in the result, messages count `request_count`, average request size `request_bytes` and average request duration `request_duration`:
```json
[
  {
    "value": 1,
    "properties": {
      "what": "request_count",
      "target_type": "counter",
      "request": "/index.html",
      "method": "GET"
    },
    "tags": {
      "source": ["anodot-agent"],
      "source_host_id": ["ABCDEF"],
      "source_host_name": ["agent"],
      "pipeline_id": ["test_log"],
      "pipeline_type": ["splunk"]
    },
    "timestamp": 1584531391
  },
  {
    "value": 15824,
    "properties": {
      "what": "request_bytes",
      "target_type": "gauge",
      "request": "/index.html",
      "method": "GET"
    },
    "tags": {
      "source": ["anodot-agent"],
      "source_host_id": ["ABCDEF"],
      "source_host_name": ["agent"],
      "pipeline_id": ["test_log"],
      "pipeline_type": ["splunk"]
    },
    "timestamp": 1584531391
  },
  {
    "value": 0.043,
    "properties": {
      "what": "request_duration",
      "target_type": "gauge",
      "request": "/index.html",
      "method": "GET"
    },
    "tags": {
      "source": ["anodot-agent"],
      "source_host_id": ["ABCDEF"],
      "source_host_name": ["agent"],
      "pipeline_id": ["test_log"],
      "pipeline_type": ["splunk"]
    },
    "timestamp": 1584531391
  }
]
```


Here you can find the list of supported patterns [grok patterns list](https://streamsets.com/documentation/datacollector/latest/help/datacollector/UserGuide/Apx-GrokPatterns/GrokPatterns_title.html)

### Creating custom patterns

Also, you can create your own custom patterns and combine them together to parse messages.
You do that in a separate file and later specify that file path in the source configuration.
The content of this file will look like this:

```
<PATTERN NAME> <grok pattern>
<PATTERN NAME2> <grok pattern>
```

### Example:

Let's parse this log message:

```
Jan 23 2020 06:25:43 mailserver14 message-id=<20130101142543.5828399CCAF@mailserver14.example.com>
```

We don't have a predefined pattern for this kind of DateTime and here we have an id `BEF25A72965` for which we want to use regex.
We create a file `custom_patterns.txt` inside the agent container. Content of this file will be:
```
FULL_YEAR \d{4}
TIMESTAMP %{MONTH} %{MONTHDAY} %{FULL_YEAR} %{TIME}
SERVER_ID [a-zA-Z0-9]+
```

Now in the source config:
```
Data format (JSON, DELIMITED, AVRO, LOG) [JSON]: LOG
Custom grok patterns file path []: /path/to/custom_patterns.txt
Grok pattern: %{TIMESTAMP:timestamp} %{SERVER_ID:server_id} %{GREEDYDATA:message}
```

Source config file example:
```json
{
  "type": "splunk",
  "name": "log",
  "config": {
    "conf.dataFormat": "LOG",
    "grok_definition_file": "/path/to/custom_patterns.txt",
    "conf.dataFormatConfig.grokPattern": "%{TIMESTAMP:timestamp} %{SERVER_ID:server_id} %{GREEDYDATA:message}"
  }
}
```

After grok pattern transformation the message will look like this:
```json
{
  "timestamp": "Jan 23 2020 06:25:43",
  "server_id": "mailserver14",
  "message": "message-id=<20130101142543.5828399CCAF@mailserver14.example.com>"
}
```

You can test your patterns with this tool: [grok debbuger](https://grokdebug.herokuapp.com/)