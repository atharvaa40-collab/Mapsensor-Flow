# Map Sensor Flow — Assignment 01

## Objective
Create a conceptual architecture showing the path from an energy sensor to data storage and dashboard display, using the supplied fictional practice data.

## Files
- `architecture.png` — sensor-to-storage-and-display architecture diagram.
- `working-output.csv` — validated working copy of the supplied practice data; original columns and values are preserved.
- `validation-results.csv` — three validation cases with expected result, observed result, pass/fail and evidence.
- `validation-summary.txt` — measured input profile, assumptions, test observations and limitations.

## Input fields
| Field | Meaning / unit |
|---|---|
| `timestamp` | ISO date/time |
| `sensor_id` | Synthetic sensor identifier; preserve as text |
| `watts` | Fictional power value in watts (W) |
| `voltage` | Fictional voltage value in volts (V) |
| `status` | Fictional status: open, pending or closed |

## Architecture explanation
1. **Sensor layer:** an energy/electrical measurement sensor produces electrical measurements. In a real energy meter, power may be measured directly or calculated from voltage and current.
2. **Edge device:** signal conditioning and an ADC/microcontroller read the sensor and attach a timestamp and sensor identifier.
3. **Communication:** the edge device transfers telemetry over a network using a protocol such as MQTT or HTTP.
4. **Ingestion:** a receiver parses incoming records and validates required fields, data types and constraints.
5. **Storage:** valid records are stored in a database or time-series store for historical analysis.
6. **Display:** a web dashboard reads stored data and presents current values, trends and status information.

The diagram is conceptual. The supplied files do not identify actual hardware, protocol, database or dashboard products.

## Assumptions and validation rules
- Keep the original input unchanged; use a separate working copy.
- Do not silently fill missing values.
- `timestamp` must parse as ISO date/time.
- `sensor_id` must be non-empty text.
- `watts` must be numeric and non-negative.
- For this exercise only, `voltage` is assumed to be numeric and within 0–12 V. This is not a hardware specification.
- `status` must be `open`, `pending` or `closed`.

## Reproduction steps
1. Open `practice-data.csv` and `data-dictionary.csv`.
2. Check the field names, meanings and units.
3. Validate records using the rules above.
4. Save accepted records to `working-output.csv`.
5. Review `validation-results.csv` and `validation-summary.txt`.
6. Open `architecture.png` to review the end-to-end flow.

## Limitations
The data is fictional and static. It does not demonstrate live sensing, network transmission, database deployment or a functioning dashboard. The empty-input and negative-watts cases are simulated validation tests.
