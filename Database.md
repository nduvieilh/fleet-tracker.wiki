# Structure #

## Vehicles ##
The vehicles table contains each vehicle your app is synced with.

| name     | required | type (traditional) | comments                                      |
| -------- | -------- | ------------------ | --------------------------------------------- |
| id       | yes      | INTEGER (INT)      | Primary Key                                   |
| name     | yes      | TEXT (VARCHAR)     | User Friendly name associated with vehicle    |
| vin      | no       | TEXT (VARCHAR)     | VIN can be used to auto grab data             |
| make     | no       | TEXT (VARCHAR)     | Vehicle make                                  |
| model    | no       | TEXT (VARCHAR)     | Vehicle model                                 |
| year     | no       | TEXT (VARCHAR)     | Vehicle year                                  |
| color    | no       | TEXT (VARCHAR)     | Vehicle color                                 |
| plate    | no       | TEXT (VARCHAR)     | Used to easily identify car from dispatch     |
| state    | no       | TEXT (VARCHAR)     | State associated with plate registration      |
| active   | yes      | NUMERIC (BOOLEAN)  | Determines if a vehicle has been soft-deleted |
| created  | yes      | NUMERIC (DATETIME) | Date and time of created                      |
| modified | yes      | NUMERIC (DATETIME) | Date and time of last modified                |
| deleted  | no       | NUMERIC (DATETIME) | Date and time of deleted                      |

## Trips ##
The trips table is used to join with position, temps, and other associated tables.

| name       | required | type (traditional) | comments                                             |
| ---------- | -------- | ------------------ | ---------------------------------------------------- |
| id         | yes      | INTEGER (INT)      | Primary key                                          |
| vehicle_id | yes      | INTEGER (INT)      | Foreign key linking to vehicles table                |
| start_time | no       | NUMERIC (DATETIME) | Date and time when the trip started                  |
| end_time   | no       | NUMERIC (DATETIME) | Date and time when the trip ended                    |
| synced     | no       | NUMERIC (BOOLEAN)  | Has this trip data been synced with a remote server  |
| view_count | yes      | INTEGER (INT)      | How many times has this trip been reviewed (locally) |
| active     | yes      | NUMERIC (BOOLEAN)  | Determines if a trip has been soft-deleted           |
| created    | yes      | NUMERIC (DATETIME) | Date and time of created                             |
| modified   | yes      | NUMERIC (DATETIME) | Date and time of last modified                       |
| deleted    | no       | NUMERIC (DATETIME) | Date and time of deleted                             |


## Position ##
The position table stores the current position of the device using the android location API.  This table is updated most frequently to get the most resolution out of the position, gyro, and accelerometer data.  

*Note*: If data did not change since the last created date then a new entry will be ignored to save device storage space.

| name       | required | type (traditional) | comments                                           |
| ---------- | -------- | ------------------ | -------------------------------------------------- |
| id         | yes      | INTEGER (INT)      | Primary key                                        |
| trip_id    | yes      | INTEGER (INT)      | Foreign key to trips table                         |
| lat        | yes      | REAL (DOUBLE)      | Latitudinal position on earth from GPS in degrees  |
| lon        | yes      | REAL (DOUBLE)      | Longitudinal position on earth from GPS in degrees |
| bearing    | no       | REAL (FLOAT)       | Bearing (direction) from GPS in degrees            |
| altitude   | no       | REAL (DOUBLE)      | Altitude (height) in from GPS in meters            |
| accuracy   | no       | REAL (FLOAT)       | Estimated accuracy from GPS in meters              |
| speed      | no       | REAL (FLOAT)       | Speed over ground from GPS in meters/second        |
| satellites | no       | INTEGER (INT)      | Number of currently connected to satellites        |
| accel_x    | yes      | REAL (FLOAT)       | Acceleration in the x dimension in m/s2            |
| accel_y    | yes      | REAL (FLOAT)       | Acceleration in the y dimension in m/s2            |
| accel_z    | yes      | REAL (FLOAT)       | Acceleration in the z dimension in m/s2            |
| gyro_x     | yes      | REAL (FLOAT)       | Vector of rotation in the x direction in rad/s     |
| gyro_y     | yes      | REAL (FLOAT)       | Vector of rotation in the y direction in rad/s     |
| gyro_z     | yes      | REAL (FLOAT)       | Vector of rotation in the z direction in rad/s     |
| created    | yes      | NUMERIC (DATETIME) | Date and time of created                           |


## Temps ##
The temps table stores different temperatures of the vehicle (if available) to keep track of temperature spikes and to diagnose issues with proper cooling.  For an entry to be made at least one of the temperatures must be set.

*Note*: If data did not change since the last created date then a new entry will be ignored to save device storage space.

| name           | required | type (traditional) | comments                       | PID            | Bytes  |
| -------------- | -------- | ------------------ | ------------------------------ | -------------- | ------ |
| id             | yes      | INTEGER (INT)      | Primary key                    |                |        |
| trip_id        | yes      | INTEGER (INT)      | Foreign key to trips table     |                |        |
| engine_coolant | no       | REAL (FLOAT)       | -40 - 215 * C                  | 05 (67)        | 1 (3)  |
| intake_air     | no       | REAL (FLOAT)       | -40 - 215 * C                  | 0F (68)        | 1 (7)  |
| catalyst_temp  | no       | REAL (FLOAT)       | Average of all sensors (max 4) | 3C, 3D, 3E, 3F | 2 each |
| ambient_air    | no       | REAL (FLOAT)       | -40 - 215 * C                  | 46             | 1      |
| engine_oil     | no       | REAL (FLOAT)       | -40 - 210 * C                  | 5C             | 1      |
| turbocharger   | no       | REAL (FLOAT)       | Average of all sensors (max 2) | 75 (76)        | 7 (7)  | 
| created        | yes      | NUMERIC (DATETIME) | Date and time of created       |                |        |