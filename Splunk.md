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



After configuring Splunk you can use [TCP server](https://github.com/anodot/daria/wiki/TCP-server) type of source to configure pipelines. Supported data formats: json, csv, avro, grok patterns [Data formats config examples](https://github.com/anodot/daria/wiki/Data-formats-(JSON,-CSV,-AVRO,-LOG))
