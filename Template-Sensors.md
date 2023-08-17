## Estimated efficiency
Just change the `capacity` variable and replace `xxx` with your car VIN and you are ready.
Thanks to @aerrow5!

```
  - sensor:
      - name: "Estimated efficiency"
        unit_of_measurement: "Wh/km"
        state_class: measurement
        icon: map-marker-distance
        state: >
          {% set capacity = 67 | float %}
          {% set range = states('sensor.volvo_xxx_electric_range') | float %}
          {% set charge = states('sensor.volvo_xxx_battery_charge_level') | float %}
          {{ (( capacity * charge * 10) / range) | round(0, default=0) }}
```