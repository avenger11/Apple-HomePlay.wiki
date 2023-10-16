# Docker Compose

        version: '3'
        services:
        homeassistant:
          container_name: homeassistant
          image: ghcr.io/home-assistant/home-assistant:stable
          volumes:
            - /volume1/docker/homeassistant:/config:rw
            - /etc/localtime:/etc/localtime:ro
          environment:
            TZ: America/Montreal
          ports:
            - 8123:8123
          healthcheck:
            test: "curl --fail http://localhost:8123/ || exit 1"
            interval: 5s
            timeout: 25s
            retries: 5
            restart: on-failure:5
          privileged: true
          network_mode: host




# HACS Installation

[Video HACS Installation](https://www.youtube.com/watch?v=HhfwaZgIJDU&ab_channel=SimplySmartHouse)


# HealthCheck for container Health

https://github.com/bkupidura/hass-simple-healthcheck