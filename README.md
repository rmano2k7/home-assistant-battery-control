# Home Assistant Battery Charge Control

Home Assistant automation that reads a device's battery level from a metrics
endpoint and controls its charger through a smart plug.

## Workflow

```text
 Device metrics endpoint
 (battery and power state)
            |
    Home Assistant sensors
            |
       Battery level
       /           \
  30% or below   70% or above
       |                |
  Turn plug on     Turn plug off
```

The two thresholds provide hysteresis to reduce frequent switching. A battery
value must be numeric and within 0–100; unavailable or invalid readings do not
trigger a plug action. State checks avoid sending unnecessary switch commands.
The package also exposes the reported power state for monitoring.

## Configuration

1. Enable Home Assistant packages and add `battery-charge-control.yaml` to
   your package directory.
2. Set `battery_metrics_url` in your existing Home Assistant `secrets.yaml` to
   your own metrics endpoint. The endpoint must return JSON fields such as
   `{"batteryPercent": 55, "powerState": "CHARGING"}`.
3. Replace `switch.device_charger` in the package with your charger switch
   entity. Confirm the generated battery sensor is
   `sensor.device_battery_percent`, or update its references.
4. Validate the Home Assistant configuration and reload or restart it. Review
   the thresholds and enable both automations in Home Assistant.

Both automations are initially disabled and reset to disabled after a Home
Assistant restart. They check on a sustained threshold crossing (two minutes),
and also periodically every ten minutes; periodic checks can therefore act
before a crossing has been sustained for two minutes. Adjust thresholds and
timings to suit the device and charger.

Use an appropriate charger and hardware battery protections; automation should
not be the sole safety mechanism. Keep metrics URLs, device identifiers, Home
Assistant data, and credentials out of the repository.
