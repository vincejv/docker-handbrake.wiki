```yaml
services:
  handbrake:
    container_name: handbrake
    image: ghcr.io/vincejv/handbrake:znver4-ubuntu
    ports:
      - "5800:5800"
    volumes:
      - "./config:/config:rw"
      - "/:/storage:ro"
      - "./encodes:/output:rw"
    environment:
      USER_ID: 1000
      GROUP_ID: 1000
      TZ: America/New_York
      DARK_MODE: 1
    labels:
      - "com.centurylinklabs.watchtower.enable=false"
    restart: unless-stopped
    logging:
      options:
        max-size: "20m"
        max-file: "5"
        compress: "true"
```