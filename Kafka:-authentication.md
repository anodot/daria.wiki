### Kafka SSL/SASL authentication
You can specify all consumer configurations in `Kafka Configuration` option

Example of **SSL** authentication. You will need keystore and truststore files to be accessible inside the container via volumes.
```
root@agent:/usr/src/app# agent source create -a
Choose source (influx, kafka, mongo, mysql, postgres): kafka
Enter unique name for this source config: kafka
Kafka broker connection string: kafka:9094
Consumer group [anodotAgent]: 
Topic: test-json
Initial offset (EARLIEST, LATEST, TIMESTAMP) [EARLIEST]: 
Max Batch Size (records) [1000]: 
Batch Wait Time (ms) [1000]: 
Kafka Configuration []: security.protocol:SSL,ssl.keystore.location:/home/certs/docker.kafka.server.keystore.jks,ssl.keystore.password:kafkadocker,ssl.truststore.location:/home/certs/docker.kafka.server.truststore.jks,ssl.truststore.password:kafkadocker,ssl.key.password:kafkadocker
``` 

Example of **SASL** authentication.
```
root@agent:/usr/src/app# agent source create -a
Choose source (influx, kafka, mongo, mysql, postgres): kafka
Enter unique name for this source config: kafka
Kafka broker connection string: kafka:9094
Consumer group [anodotAgent]: 
Topic: test-json
Initial offset (EARLIEST, LATEST, TIMESTAMP) [EARLIEST]: 
Max Batch Size (records) [1000]: 
Batch Wait Time (ms) [1000]: 
Kafka Configuration []: security.protocol:SASL_PLAINTEXT,sasl.mechanism:PLAIN,sasl.jaas.config:org.apache.kafka.common.security.plain.PlainLoginModule required username='user' password='pass123'
``` 

### Kafka Kerberos authentication
Pre-requisites:
 * keytab file
 * krb5.conf
 * principal created for Anodot kafka consumer

Mount `krb5.conf` and `keytab file` and `kafka-consumer_jaas.conf` to docker container. Example configuration:
1. Create `./krb` folder with `krb5.conf` and `keytab` inside.
2. Create `kafka-consumer_jaas.conf` file inside `./krb` folder. See [docs](https://streamsets.com/documentation/datacollector/latest/help/datacollector/UserGuide/Origins/KConsumer.html)
```shell script
cat ./krb/kafka-consumer_jaas.conf 
KafkaClient {
    com.sun.security.auth.module.Krb5LoginModule required
    useKeyTab=true
    keyTab="/kerberos/<keyTab-name>"
    principal="<principal name>/<host name>@<realm>";
};
```

3. Edit `volumes` section in `docker-compose.yaml`
4. Edit `SDC_JAVA_OPTS` env variable.
```yaml
    volumes:
      - ./krb:/kerberos
      - ./krb/krb5.conf:/etc/krb5.conf
    environment:
      SDC_JAVA_OPTS: "-Djava.security.auth.login.config=/kerberos/kafka-consumer_jaas.conf -Dsun.security.krb5.debug=true -Djava.security.krb5.conf=/etc/krb5.conf"
```

NOTE:

`-Dsun.security.krb5.debug=true` is useful for debugging purposes. Not required for regular usage.

When creating pipeline, set 
`Kafka Configuration []: security.protocol:SASL_PLAINTEXT,sasl.kerberos.service.name:kafka`

**Users must configure FQDN of Kafka brokers when authenticating using SASL.**
Kafka broker listener host address name must match the hostname in `principal/hostname@realm` in Kafka broker jaas configuration.

**For example:**

The consumer is using the next broker URI: `kakfa-instance.anodot.com`

Kafka broker should be configured with next SASL configuration:
```shell script
KafkaServer {
       com.sun.security.auth.module.Krb5LoginModule required
       useKeyTab=true
       keyTab="keytab-location"
       storeKey=true
       useTicketCache=false
       principal="kafka/kakfa-instance.anodot.com@REALM";
};
```

Let's break down the principal name.

`kafka/kakfa-instance.anodot.com@REALM`, where:
 - `kafka` - sasl.kerberos.service.name property
 - `kakfa-instance.anodot.com` - FQDN of broker listener address
 - `@REALM` - realm name
 
When the consumer will be connecting to the Kafka broker instance, it will lookup for the next `sname` (Service Name)
`${sasl.kerberos.service.name}/${broker-hostname}@${REALM}`

To set hostname in `sname` manually when using SASL, use next option `sasl.kerberos.domain.name`. Example: (`sasl.kerberos.domain.name: abc.com`)