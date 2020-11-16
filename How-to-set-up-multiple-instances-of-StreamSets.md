If you want to run pipelines on multiple instances of StreamSets you must have a separate machine or a container for each instance. Each machine must have:
- docker;
- docker-compose;
- access to `https://app.anodot.com` or a specific subdomain where your account is created;
- access to the agent container by the URL that is set in the AGENT_URL env variable, see docker-compose.yaml below;
- a URL that is accessible to the agent on port 18630.

When the requirements above are satisfied, follow these steps:
1. Login the machine that will run a StreamSets instance.
2. Create a docker-compose.yaml file wherever is convenient for you with such contents:
```
version: '3.1'

services:
  dc:
    image: anodot/streamsets:latest
    restart: on-failure
    container_name: anodot-sdc
    ports:
      - 18630:18630
    environment:
      SDC_JAVA_OPTS: "${SDC_JAVA_OPTS} -Xmx10240m -Xms10240m -server"
      SDC_CONF_RUNNER_THREAD_POOL_SIZE: "2000"
      # AGENT_URL: "http://anodot-agent"
    volumes:
      - sdc-data:/data

volumes:
  sdc-data:
```
3. Run docker-compose up -d from the directory where that file is located.
4. In the agent docker container run `agent streamsets add`, enter the URL of the StreamSets you created and specify the port 18630, e.g. `http://streamsets-2:18630` (_you can forward any port to the StreamSets container port 18630_); keep user and pass default values if you didn't change it in StreamSets.

You have to do these steps for every new StreamSets instance.

If you have more than one StreamSets added to the agent, it will automatically create new pipelines in different instances so that the load is balanced between them.