> This additional code will be needed to ensure this dashboard work.

Add the following to your configuration.yaml file to reference the main file HomeOS.yaml

    lovelace:
      dashboards:
        home-os:
          mode: yaml
          filename: HomeOS.yaml
          title: HomeOS
          icon: mdi:home
          show_in_sidebar: true

Add the following for including the theme

    frontend:
      themes: 
        light: !include_dir_merge_named themes/HomeOS/light/
        dark: !include_dir_merge_named themes/HomeOS/dark/
