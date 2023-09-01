> This additional code will be needed in your configuration.yaml file to ensure this dashboard work.

Add the following for including HomeOS theme

    frontend:
      themes: 
        light: !include_dir_merge_named themes/HomeOS/light/
        dark: !include_dir_merge_named themes/HomeOS/dark/

Add the following to reference the main file HomeOS.yaml

    lovelace:
      dashboards:
        home-os:
          mode: yaml
          filename: HomeOS.yaml
          title: HomeOS
          icon: mdi:home
          show_in_sidebar: true


