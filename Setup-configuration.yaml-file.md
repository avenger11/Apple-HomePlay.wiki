This additional code will be needed in your configuration.yaml file to ensure this dashboard work.

### HomeOS Theme

> Add the following for including HomeOS theme

    frontend:
      themes: 
        light: !include_dir_merge_named themes/HomeOS/light/
        dark: !include_dir_merge_named themes/HomeOS/dark/

### HomeOS Package

> Add the following for including all the package needed

    homeassistant:
      packages: !include_dir_named packages

### HomeOS Dashboard

> Add the following to reference the main file HomeOS.yaml

    lovelace:
      dashboards:
          lovelace-homeos:
            mode: yaml
            filename: homeos.yaml
            title: HomeOS
            icon: phu:homekit
            show_in_sidebar: true

### Custom integration required to install via HACS
* [custom-brand-icons](https://github.com/elax46/custom-brand-icons)
* [Kiosk Mode](https://github.com/NemesisRE/kiosk-mode)
* [Button Card](https://github.com/custom-cards/button-card)
* [Layout Card](https://github.com/thomasloven/lovelace-layout-card)
* [Card Mod](https://github.com/thomasloven/lovelace-card-mod)
