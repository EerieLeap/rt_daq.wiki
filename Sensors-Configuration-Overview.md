# Overview

EerieLeap implements highly configurable data collection mechanisms, currently supporting digital, analog, and CAN Bus inputs as sensor data sources. Each sensor operates on an independent schedule with configurable sample rates. To review the basics of the data acquisition system, consider the following configuration example, which can be provided as a JSON file for device configuration:

```json
{
    "sensors": [
        {
            "id": "bap_sensor",
            "metadata": {
                "name": "Baro Pressure",
                "unit": "kPa",
                "description": "Barometric Pressure Sensor"
            },
            "configuration": {
                "type": "PHYSICAL_ANALOG",
                "channel": 0,
                "connection_string": "",
                "script_path": "scripts/sensor_1.lua",
                "sampling_rate_ms": 500,
                "interpolation_method": "LINEAR",
                "calibration_table": [
                    {
                        "voltage": 0.0,
                        "value": 15.0
                    },
                    {
                        "voltage": 5.0,
                        "value": 150.0
                    }
                ],
                "expression": ""
            }
        },
        {
            "id": "map_sensor",
            "metadata": {
                "name": "MAP Sensor",
                "unit": "kPa",
                "description": "MAP Sensor"
            },
            "configuration": {
                "type": "PHYSICAL_ANALOG",
                "channel": 1,
                "connection_string": "",
                "script_path": "",
                "sampling_rate_ms": 1000,
                "interpolation_method": "CUBIC_SPLINE",
                "calibration_table": [
                    {
                        "voltage": 0.0,
                        "value": -101.35
                    },
                    {
                        "voltage": 1.0,
                        "value": 100.0
                    },
                    {
                        "voltage": 2.0,
                        "value": 270.0
                    },
                    {
                        "voltage": 5.0,
                        "value": 415.75
                    }
                ],
                "expression": "x * (101.325 / {bap_sensor})"
            }
        },
        {
            "id": "tps_rate",
            "metadata": {
                "name": "TPS Rate",
                "unit": "",
                "description": "TPS Rate"
            },
            "configuration": {
                "type": "USER_ANALOG",
                "channel": 0,
                "connection_string": "",
                "script_path": "scripts/tps_rate.lua",
                "sampling_rate_ms": 100,
                "interpolation_method": "NONE",
                "calibration_table": [],
                "expression": "x * 2"
            }
        }
    ]
}
```

This configuration demonstrates a typical setup for monitoring engine parameters. The example includes three sensors that work together: the barometric pressure sensor (BAP) provides baseline atmospheric pressure, the manifold absolute pressure sensor (MAP) is calculated relative to BAP to provide altitude-compensated readings, and the throttle position sensor rate (TPS Rate) tracks the rate of throttle changes using custom script logic.

# Key Concepts

This configuration demonstrates several fundamental concepts of the data acquisition system:

1. **Sensor Identity and Metadata**: Each sensor has a unique `id` (e.g., "bap_sensor", "map_sensor", "tps_rate") that identifies it throughout the system. Sensors can include optional metadata such as display name, unit of measurement, and description for documentation purposes.

2. **Sensor Types**: The `type` field determines the data source. The example shows two types:
   - `PHYSICAL_ANALOG`: Reads voltage from hardware analog input channels (bap_sensor, map_sensor)
   - `USER_ANALOG`: Receives values from custom Lua script callbacks (tps_rate)

3. **Independent Sampling Rates**: Each sensor operates on its own schedule defined by `sampling_rate_ms`. In this example, "bap_sensor" is sampled every 500ms, "map_sensor" every 1000ms, and "tps_rate" every 100ms. This allows optimization of system resources by sampling critical sensors more frequently.

4. **Calibration and Interpolation**: Physical analog sensors use calibration tables to map voltage readings to actual values. The `calibration_table` contains voltage-to-value pairs, and the `interpolation_method` determines how intermediate values are calculated:
   - "bap_sensor" uses `LINEAR` interpolation for simple linear mapping
   - "map_sensor" uses `CUBIC_SPLINE` interpolation for smoother curves across four calibration points

5. **Expressions for Calculated Values**: Sensors can use the `expression` field to perform calculations on their raw values or reference other sensors. The "map_sensor" uses the expression `"x * (101.325 / {bap_sensor})"` to normalize its reading based on barometric pressure. The "tps_rate" applies `"x * 2"` to scale the value returned by its script callback.

6. **Custom Script Processing**: Sensors can reference Lua scripts via `script_path` for complex processing logic. Both "bap_sensor" and "tps_rate" use custom scripts (`scripts/sensor_1.lua` and `scripts/tps_rate.lua`) that provide callback functions executed at different points in the sensor lifecycle. See the [User Script](User-Script.md) documentation for details on script structure and available callbacks.

7. **Required Field Presence**: All configuration fields must be present in the JSON, even when not applicable to a particular sensor type. Fields that are not used should be set to empty values (empty strings `""`, `0` for integers, or `[]` for arrays). For example, "tps_rate" has an empty `calibration_table: []` and `channel: 0` since these fields don't apply to USER_ANALOG sensors, but they must still be present in the configuration.

# Additional Notes

Please refer to [Sensors Configuration](Sensors-Configuration.md) for complete field specifications and requirements.