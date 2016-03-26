# Structure #

## Vehicles ##
The vehicles table contains each vehicle your app is synced with.

| name     | required | type | comments |
| -------- | -------- | ---  | --- |
| id       | yes      |  |  |
| name     | yes      |  |  |
| vin      | no       |  |  |
| make     | no       |  |  |
| model    | no       |  |  |
| year     | no       |  |  |
| color    | no       |  |  |
| plate    | no       |  |  |
| active   | yes      |  |  |
| created  | yes      |  |  |
| modified | yes      |  |  |
| deleted  | no       |  |  |


## Trips ##
The trips table is used to join with position, temps, and other associated tables.

| name | required | type | comments |
| --- | --- | --- | --- |
| id |
| vehicle_id |
| start_time |
| end_time |
| synced |
| view_count |
| active |
| created |
| modified |
| deleted |


## Position ##
The position table stores the current position of the device using the android location API.  This table is updated most frequently to get the most resolution out of the position, gyro, and accelerometer data.  

*Note*: If data did not change since the last timestamp then a new entry will be ignored to save device storage.

| name | required | type | comments |
| --- | --- | --- | --- |
| id |
| trip_id |
| lat |
| lon | 
| bearing | 
| altitude |
| accuracy |
| speed |
| satellites | 
| a_x |
| a_y | 
| a_z |
| g_x |
| g_y |
| g_z |
| created |


## Temps ##
The temps table stores different temperatures of the vehicle (if available) to keep track of temperature spikes and to diagnose issues with proper cooling.  For an entry to be made at least one of the temperatures must be set.

*Note*: If data did not change since the last created date then a new entry will be ignored to save device storage space.

| name           | required | type | comments                       | PID            | Bytes  |
| -------------- | -------- | ---- | ------------------------------ | -------------- | ------ |
| id             | yes      |      |                                |                |        |
| trip_id        | yes      |      |                                |                |        |
| engine_coolant | no       |      | -40 - 215 * C                  | 05 (67)        | 1 (3)  |
| intake_air     | no       |      | -40 - 215 * C                  | 0F (68)        | 1 (7)  |
| catalyst_temp  | no       |      | Average of all sensors (max 4) | 3C, 3D, 3E, 3F | 2 each |
| ambient_air    | no       |      | -40 - 215 * C                  | 46             | 1      |
| engine_oil     | no       |      | -40 - 210 * C                  | 5C             | 1      |
| turbocharger   | no       |      |                                | 75 (76)        | 7 (7)  | 
| created        | yes      |      |                                |                |        |