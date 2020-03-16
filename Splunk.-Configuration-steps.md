Splunk forwarders can forward raw data to Anodot system over a plain TCP socket. Because they are forwarding to a non-Splunk system, they can send only raw data.

By editing `outputs.conf`, `props.conf`, and `transforms.conf`, you can configure a heavy forwarder to route data conditionally to Anodot system, in the same way that it routes data conditionally to other Splunk instances. You can filter the data by `host`, `source`, or `source type`. You can also use regular expressions to further qualify the data. More details on Splunk fields could be found [here](#https://docs.splunk.com/Documentation/Splunk/8.0.2/Data/Aboutdefaultfields)

# Splunk server configuration
Example on how to forward data based on `source`:

1. Navigate to `$SPLUNK_HOME/etc/system/local`


2. Edit (or create if missing) `props.conf` file
```
[source::<source_name>]
TRANSFORMS-anodot-log = anodot-log
```

3. Edit (or create if missing) `transforms.conf` file

```
[anodot-log]
REGEX = .
DEST_KEY=_TCP_ROUTING
FORMAT=Anodot
```

4. Edit (or create if missing) `outputs.conf` file
```
[tcpout]
defaultGroup=nothing

[tcpout:Anodot]
server=<AGENT_HOST:PORT>
sendCookedData=false
disabled=false
blockOnCloning=false
# timeout in seconds waiting for Agent to process data
dropEventsOnQueueFull=3

[tcpout]
indexAndForward = 1
```

5. Reload Splunk configuration by clicking "Refresh" on this page http://<splunk_host>:8000/en-US/debug/refresh

6. Make sure that the Anodot agent port if open and reachable from Splunk server host.
```yaml
version: '3.1'

services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    ports:
      - "AGENT_PORT:AGENT_PORT"   
```
Example:

```yaml
version: '3.1'

services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    ports:
      - "38080:38080"   
```

Port `38080` should be used when configuring agent source.

More configuration examples on how to configure forwarders could be found here:
https://docs.splunk.com/Documentation/Splunk/8.0.2/Forwarding/Forwarddatatothird-partysystemsd



After configuring Splunk you can configure pipelines [config spec](https://github.com/anodot/daria/wiki/Splunk). Supported data formats: json, csv, avro, grok patterns [Data formats config examples](https://github.com/anodot/daria/wiki/Data-formats-(JSON,-CSV,-AVRO,-LOG))

# Testing the connection

To test connection form Splunk server to Anodot agent, [Anodot TCP client command-line application](#https://github.com/anodot/daria/releases/tag/1.9.1) can be used.

1. Download and Start Anodot TCP client 
```
./anodot_tcp_client_darwin_amd64.uu --host 76.49.127.23 --port 8080
Connecting to 76.49.127.23:8080...
message sent
message sent
```

2. On agent side, use built-in TCP server and observer messages in the console (described in step 3)
```
2020.03.16 10:14:32 Anodot TCP test message
2020.03.16 10:14:34 Anodot TCP test message
2020.03.16 10:14:36 Anodot TCP test message
2020.03.16 10:14:38 Anodot TCP test message
``` 

3. Once the connection from Splunk sever to Anodot agent can be successfully established, proceed with pipeline creation

Example:
```
> agent source create
Choose source (influx, kafka, mongo, mysql, postgres, elastic, splunk): splunk
Enter unique name for this source config: splunk_test
Port: 9998
Do you want to run a TCP server for testing the connection? [y/N]: y
Accepting connections on port 9998
To stop the server and continue pipeline configuration press ctrl+C
Connected by ('127.0.0.1', 56248)
Received 76.49.127.23 - lang8083 [06/Mar/2020:13:12:27 +0000] "PATCH /integrated HTTP/1.0" 304 28932
Received 76.49.127.23 - lang8083 [06/Mar/2020:13:12:27 +0000] "PATCH /integrated HTTP/1.0" 304 28932
Connection closed
Accepting connections on port 9998
To stop the server and continue pipeline configuration press ctrl+C
Connected by ('127.0.0.1', 56250)
Received 76.49.127.23 - yeyr2983 [06/Mar/2020:13:12:27 +0000] "PATCH /integrated HTTP/1.0" 304 28932
Received 76.49.127.23 - yeyr2983 [06/Mar/2020:13:12:27 +0000] "PATCH /integrated HTTP/1.0" 304 28932
Connection closed
Accepting connections on port 9998
To stop the server and continue pipeline configuration press ctrl+C
^CStopped
Data format (JSON, DELIMITED, AVRO, LOG) [JSON]: LOG
Grok pattern definitions file path []: 
Grok pattern: %{COMMONAPACHELOG}
Source config created
```