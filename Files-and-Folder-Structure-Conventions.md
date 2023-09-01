
### A Typical files and folder directory layout for each card

> this will be an example for the weather card integration

    .
    ├── ...
    ├── HomeOS.yaml                    # This is where the card is called !include HomeOS_Module/weather/weather_card.yaml 
    ├── HomeOS_Module
    │   ├── weather
    │       ├── weather_card.yaml          # Full definition of the card
    ├── packages
    │   ├── weather_package.yaml           # Entity to change to integrate the card
    ├── themes
    │   ├── HomeOS
    │       ├── light
    │           ├── weather_theme_light.yaml
    │       ├── dark
    │           ├── weather_theme_dark.yaml
    ├── www 
    │   ├── weather_media                  # Add the complete folder, it contains image, svg used by the card
    │       ├── clearsky_night.png
    │       ├── Icons=cloud.bolt.fill.png
    │       ├── ...
    