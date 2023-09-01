
![image](https://github.com/avenger11/Apple-HomePlay/assets/37946892/532ac08e-987d-445c-b44d-ff764b47d4fa)

### 1. HACS interface installation required
* card-mod: https://github.com/thomasloven/lovelace-card-mod

### 2. Configuration.yaml file code addition if not already done

    homeassistant:
      packages: !include_dir_named packages

    frontend:
      themes: 
        light: !include_dir_merge_named themes/HomeOS/light/
        dark: !include_dir_merge_named themes/HomeOS/dark/

### 3. Folder and files needed
- weather folder in HomeOS_Module folder
- weather_package.yaml file in packages folder
- weather_media folder in www folder
- weather_theme_dark.yaml file in themes/HomeOS/dark folder
- weather_theme_light.yaml file in themes/HomeOS/light folder

### 3. How to integrate
* Add !include HomeOS_Module/weather/weather_card.yaml in the section of a layout in HomeOS.yaml file
* Open weather_package.yaml file and follow Integration instruction header comment in the file.

In theme:
Day / night weather icon 

in www folder:
add weather_media folder