# Introduction

Sensor configuration is a JSON object containing an array of sensor configurations. Each sensor can represent physical hardware inputs, CAN Bus signals, or virtual calculations.

## Format
```json
{
    "sensors": [
        {
            "id": string,
            "metadata": {
                "name": string,
                "unit": string,
                "description": string
            },
            "configuration": {
                "type": enum,
                "channel": integer,
                "connection_string": string,
                "script_path": string,
                "sampling_rate_ms": integer,
                "interpolation_method": enum,
                "calibration_table": [
                    {
                        "voltage": floating point number,
                        "value": floating point number
                    },...
                ],
                "expression": string
            }
        },...
    ]
}
```

# Field Requirements by Sensor Type

All configuration fields must be present in the JSON. Fields can be empty (empty strings `""` for string fields, `0` for integers) when not applicable to the sensor type. The `calibration_table` can be an empty array `[]`.

| Sensor Type | Must Have Values | Can Be Empty |
|-------------|------------------|--------------|
| PHYSICAL_ANALOG | type, channel, sampling_rate_ms, interpolation_method, calibration_table (min 2 entries) | metadata fields, connection_string, expression, script_path |
| PHYSICAL_INDICATOR | type, channel, sampling_rate_ms | metadata fields, connection_string, interpolation_method, calibration_table, expression, script_path |
| VIRTUAL_ANALOG | type, sampling_rate_ms, expression | metadata fields, channel, connection_string, interpolation_method, calibration_table, script_path |
| VIRTUAL_INDICATOR | type, sampling_rate_ms, expression | metadata fields, channel, connection_string, interpolation_method, calibration_table, script_path |
| CANBUS_RAW | type, connection_string, sampling_rate_ms | metadata fields, channel, interpolation_method, calibration_table, expression, script_path |
| CANBUS_ANALOG | type, connection_string, sampling_rate_ms | metadata fields, channel, interpolation_method, calibration_table, expression, script_path |
| CANBUS_INDICATOR | type, connection_string, sampling_rate_ms | metadata fields, channel, interpolation_method, calibration_table, expression, script_path |
| USER_ANALOG | type, sampling_rate_ms | metadata fields, channel, connection_string, interpolation_method, calibration_table, expression, script_path |
| USER_INDICATOR | type, sampling_rate_ms | metadata fields, channel, connection_string, interpolation_method, calibration_table, expression, script_path |

# Configuration Fields

## id
**Type:** string  
**Required:** Yes

Sensor identifier used throughout the system. Must be unique within the configuration file.

**Format rules:**
1. Must start with a letter or underscore
2. May only contain letters, digits, and underscores
3. Must be unique within the configuration file

**Examples:**
- `"coolant_temp"`
- `"humidity_sensor_1"`
- `"_system_voltage"`

---

## metadata/name
**Type:** string  
**Required:** No

Short display name for the sensor as free-form text.

**Examples:**
- `"Coolant Temperature"`
- `"Humidity"`

---

## metadata/unit
**Type:** string  
**Required:** No

Unit of measurement as free-form text.

**Examples:**
- `"kPa"`
- `"%"`
- `"C"`

---

## metadata/description
**Type:** string  
**Required:** No

Detailed description of the sensor as free-form text.

**Examples:**
- `"Engine coolant temperature sensor"`
- `"Ambient humidity sensor mounted in cabin"`

---

## configuration/type
**Type:** enum  
**Required:** Yes

Defines the sensor data source and value type.

### Available Types

**PHYSICAL_ANALOG**  
Analog voltage input from a hardware channel. Evaluates to a float value after applying calibration and interpolation.

**PHYSICAL_INDICATOR**  
Digital signal from a hardware input channel. Evaluates to a boolean value (true/false).

**VIRTUAL_ANALOG**  
Calculated value based on an expression referencing other sensors. Evaluates to a float value.

**VIRTUAL_INDICATOR**  
Calculated value based on an expression referencing other sensors. Evaluates to a boolean value.

**CANBUS_RAW**  
Raw CAN Bus frame data. Source defined in `connection_string`. Returns the complete frame.

**CANBUS_ANALOG**  
Signal extracted from a CAN Bus frame. Source and signal name defined in `connection_string`. Evaluates to a float value.

**CANBUS_INDICATOR**  
Signal extracted from a CAN Bus frame. Source and signal name defined in `connection_string`. Evaluates to a boolean value.

**USER_ANALOG**  
Value provided by a callback in a user-supplied Lua script. Script path defined in `script_path`. Evaluates to a float value.

**USER_INDICATOR**  
Value provided by a callback in a user-supplied Lua script. Script path defined in `script_path`. Evaluates to a boolean value.

---

## configuration/channel
**Type:** integer  
**Required:** For PHYSICAL_ANALOG and PHYSICAL_INDICATOR only  
**Ignored:** For all other sensor types

Hardware channel number for analog or digital inputs. Must be a non-negative integer corresponding to available hardware channels.

**Examples:**
- `0`
- `1`
- `7`

---

## configuration/connection_string
**Type:** string  
**Required:** For CANBUS_RAW, CANBUS_ANALOG, and CANBUS_INDICATOR  
**Ignored:** For all other sensor types

Identifies the CAN Bus frame and optionally the signal within that frame.

**Format:** `"bus_channel/frame_id/signal_name"`

- **bus_channel**: Non-negative integer identifying the CAN Bus interface (e.g., 0, 1)
- **frame_id**: Non-negative decimal integer matching a frame ID defined in the DBC file (DBC file path must be configured in Canbus Configuration)
- **signal_name**: Required for CANBUS_ANALOG and CANBUS_INDICATOR. Must match a signal name defined in the DBC file for the specified frame

**Examples:**
- `"0/790"` - Frame 790 on CAN Bus 0 (for CANBUS_RAW)
- `"0/120/RPM"` - RPM signal from frame 120 on CAN Bus 0
- `"1/256/EngineTemp"` - EngineTemp signal from frame 256 on CAN Bus 1

---

## configuration/script_path
**Type:** string  
**Required:** No

Path to a Lua script file on the SD card. The script can contain callbacks invoked at different stages of sensor processing.

Path should be absolute from the SD card root.

See the [User Script](User-Script.md) documentation for detailed information on script structure and available callbacks.

**Examples:**
- `"/scripts/sensor_processing.lua"`
- `"/custom/temperature_correction.lua"`

---

## configuration/sampling_rate_ms
**Type:** integer (milliseconds)  
**Required:** Yes

Defines how frequently the sensor is evaluated, in milliseconds. Must be a non-negative integer.

**Special case:** Setting to `0` excludes the sensor from the evaluation schedule, but it remains available for logging, expressions, and user scripts.

**Examples:**
- `100` - Evaluate every 100ms (10 Hz)
- `1000` - Evaluate every second (1 Hz)
- `0` - Not scheduled (passive sensor)

---

## configuration/interpolation_method
**Type:** enum  
**Required:** For PHYSICAL_ANALOG  
**Default:** "NONE" for other sensor types

Defines the method used to interpolate values from the calibration table.

**Available methods:**
- `"NONE"` - Only used when the field is not applicable
- `"LINEAR"` - Linear interpolation between table points
- `"CUBIC_SPLINE"` - Cubic spline interpolation for smooth curves

**Note:** Only applies to PHYSICAL_ANALOG sensor types. Ignored for all other types.

---

## configuration/calibration_table
**Type:** array of objects  
**Required:** For PHYSICAL_ANALOG  
**Minimum entries:** 2  
**Default:** Empty array for other sensor types

Lookup table mapping voltage readings to calibrated sensor values. Used to convert raw analog voltage to meaningful measurements.

Each entry contains:
- `"voltage"` - Float value representing sensor output voltage
- `"value"` - Float value representing the actual sensor reading at that voltage

**Notes:**
- Voltage values do not need to be in any particular order
- Minimum of 2 entries required
- Values outside the table range will be extrapolated based on the interpolation method

**Example:**
```json
[
    {"voltage": 0.5, "value": -40.0},
    {"voltage": 2.5, "value": 20.0},
    {"voltage": 4.5, "value": 125.0}
]
```

---

## configuration/expression
**Type:** string  
**Required:** For VIRTUAL_ANALOG and VIRTUAL_INDICATOR  
**Optional:** For other sensor types (except CANBUS_RAW)  
**Not supported:** CANBUS_RAW

Mathematical expression used to calculate or transform sensor values. Expressions are evaluated using the [muparser](https://github.com/beltoforion/muparser) library.

**Expression rules:**
1. Must be a valid mathematical expression
2. Reference other sensors by wrapping their ID in curly braces: `{sensor_id}`
3. Reference the sensor's own raw value using `x` or `{x}`
4. Referenced sensors must exist in the configuration
5. Must not have cyclic dependencies (e.g., sensor_1 depends on sensor_2, and sensor_2 depends on sensor_1)

**Examples:**
- `"x * 1.8 + 32"` - Convert Celsius to Fahrenheit
- `"{coolant_temp} + 2"` - Add offset to another sensor
- `"{voltage} / {current}"` - Calculate resistance
- `"{rpm} > 3000"` - Boolean expression (for VIRTUAL_INDICATOR)
- `"({temp1} + {temp2}) / 2"` - Average of two sensors

**Validation:**
When a configuration is loaded, all expressions are validated to ensure:
- Syntax is correct
- All referenced sensors exist
- No cyclic dependencies exist

If validation fails, the entire configuration is rejected.

---

# Notes

- All configuration fields must be present in the JSON
- Fields not applicable to a sensor type can be empty (empty strings `""`, `0` for integers, `[]` for calibration_table)
- Configuration validation occurs when the JSON file is loaded
- Invalid configurations are rejected entirely
- All sensor IDs must be unique within a configuration file
- Configuration files must use ASCII encoding only