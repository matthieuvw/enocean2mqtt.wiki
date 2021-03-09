# Global configuration

```yaml
enocean:

  port: /dev/ttyAMA0
  base_id: [0xFF, 0xFF, 0xFF, 0xFF]  # Your EnOcean base ID here (optional)

mqtt:

  host: localhost
  port: 1883
  client_id: enocean2mqtt
  topic_prefix: enocean2mqtt

devices:

  - name: friendly_name # Friendly name for topic
    address: [0xFF, 0xFF, 0xFF, 0xFF] # EnOcean device ID
    eep: [0xd2, 0x01, 0x01] # EnOcean device EEP
    data: ["OV"] # EnOcean EEP data to publish
    group_by: ["IO"] # Group data to publish on topic
    json: true # Publish in JSON format
    last_seen: true # Publish packet received date
    command: true # Accept command to this device
```