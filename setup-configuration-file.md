Add the following to your configuration.yaml file to reference the main file HomeOS.yaml

    lovelace:
      dashboards:
        home-os:
          mode: yaml
          filename: HomeOS.yaml
          title: HomeOS
          icon: mdi:home
          show_in_sidebar: true
