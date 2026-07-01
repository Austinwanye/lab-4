# Lab: JSON for a Personal AI Assistant

## Checkpoint 1

student_name: string
grade_level: number
favorite_subject: string
uses_voice_mode: boolean
daily_study_minutes: number

## Checkpoint 2

No, `jq` did not change the meaning of the JSON.

`jq` changed the formatting by adding indentation, line breaks, and consistent spacing.

Pretty-printed JSON is easier for humans to read because each field is on its own line and nested data is indented.

## Checkpoint 3

An API might send compact JSON because it uses fewer characters, which can make network responses smaller and faster to send.

Compact JSON is the same data, just different formatting.

I would rather debug pretty JSON because it is easier to scan and understand.

## Checkpoint 4

`[0]` means the first item in an array.

The first item is not `[1]` because many programming tools count array positions starting at zero.

This command would show the second favorite tool:

```sh
jq .favorite_tools[1] assistant-profile.json
```

## Checkpoint 5

`jq .student_name assistant-profile.json` prints the value as JSON, so a string includes quotes.

`jq -r .student_name assistant-profile.json` prints the raw text without JSON quotes.

Raw output is useful in a shell script because the value can be stored, displayed, or passed into another command without extra quote characters.

## Checkpoint 6

Nesting means putting one JSON structure inside another, such as an object inside another object.

`.preferences.response_style` needs two names separated by a dot because `response_style` is inside the `preferences` object.

This command would extract only `max_answer_length`:

```sh
jq .preferences.max_answer_length assistant-profile.json
```

## Checkpoint 7

Mistake results:

- Removed a comma between two fields: `jq` reported a parse error because it expected another valid separator or structure.
- Added a trailing comma after the final field: `jq` rejected the extra comma because JSON does not allow trailing commas.
- Removed the quotes around a key: `jq` reported an invalid literal or object key problem because JSON keys must use double quotes.
- Changed `true` to `True`: `jq` rejected `True` because JSON booleans must be lowercase.
- Changed one double quote to a single quote: `jq` reported a string/quote parsing error because JSON strings must use double quotes.
- Deleted one closing brace: `jq` reported that the file ended before the object was complete.
- Changed an array `[` into an object `{`: `jq` reported a confusing parse error because the later array items no longer matched the new structure.
- Removed the colon after a key: `jq` reported a parse error because each key must be followed by a colon and a value.

The missing comma gave one of the clearest error messages because `jq` pointed out that it expected a separator between fields.

The changed array bracket was the most confusing because one small symbol changed the structure and caused later parts of the file to stop making sense.

Computers reject JSON that humans can still sort of understand because JSON has strict syntax rules. A program needs exact punctuation and spelling so it can parse the data the same way every time.

I fixed `broken.json` before submitting so it is valid JSON again.

## Checkpoint 8

My robot JSON describes the status of a classroom robot, including its identity, battery, online status, location, sensors, active tasks, and last command.

The string fields are `robot_id`, `current_location.building`, `sensor_readings.light_level`, each item in `active_tasks`, and `last_command_received`.

The number fields are `battery_percentage`, `current_location.room`, `sensor_readings.temperature_celsius`, and `sensor_readings.distance_centimeters`.

The boolean fields are `online` and `current_location.charging_station_nearby`.

I used an array in `active_tasks`.

I used nesting in `current_location` and `sensor_readings`.

`robot-status.json` and `robot-status-pretty.json` are easiest to read because they are formatted with indentation and line breaks.

`robot-status-compact.json` looks most like what might be sent across a network.
