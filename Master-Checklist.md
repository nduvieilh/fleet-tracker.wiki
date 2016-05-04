Below is the master checklist
# h1 #
## h2 ##
### h3 ###
#### h4 ####

## Setup ##
- [ ] Create and save vehicles
- [x] Create vehicles database
- [x] Create test data for database
- [ ] Create vehicles interface
    - [x] Design list page
        - [ ] Zero data case - setup blutooth adapter or new vehicle
    - [ ] Design vehicle creation page
        - [ ] Scan for vin to auto fill info
- [ ] Create settings pages
    - [ ] Trip review settings
        - [ ] Trip resolution
    - [ ] General settings
        - [ ] Add vehicle
        - [ ] Unit settings
        - [ ] 
    - [ ] Settings list page
    - [ ] Units settings
    - [ ] Blutooth adapter settings
- [ ] VIN decoding (to get more info)
    - [ ] Apply for edmunds api key
    - [ ] Setup api call
- [ ] Setup recording background service
    - [ ] Create notification for control
    - [ ] Create background service

## Recording ##
- [ ] Database
    - [x] Create database tables
        - [x] Trips
        - [x] Position
        - [x] Temps
        - [x] Vitals
    - [x] Create database layout and test file
    - [ ] onCreate and onRefresh
- [ ] Connect to OBD reader

## Review (Trip View) ##
- [ ] Create interface
    - [ ] Map View
    - [ ] Graph View
    - [ ] Export View
- [ ] Setup map
    - [ ] Retrieve data from trip class
    - [ ] Google maps
- [ ] Map filters
    - [ ] Points of interest
        - [ ] Hard breaking
        - [ ] Hard acceleration
        - [ ] Hard turning
    - [ ] Fuel consumption
    - [ ] Gears
    - [ ] RPMs
    - [ ] Temps
- [ ] Graphs
    - [ ] RPM vs Speed
    - [ ] Torque / HP vs RPM
    - [ ] Time moving and time sitting still counters

## Report ##
- [ ] Create export options in trip class
    - [ ] Types
        - [ ] CSV
        - [ ] KML
        - [ ] JSON
    - [ ] Setup share intent
- [ ] Send to dispatch (requires external server to be setup)
- [ ] Send to remote
    - [ ] FTP