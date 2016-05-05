# Master Checklist #
Below is the master checklist of things todo before each stage release
- Stage 1: CSC 424 project
- Stage 2: App store release
- Stage 3: Dispatch companion app release and future development


## Stage 1 ##
Stage 1 will be completed for CSC 424 (Capstone) as my senior project.

### Initial setup ###
- [x] Create initial app 
- [x] Setup github account
	- [ ] Pick a license
	- [ ] Create readme
- [x] Database
	- [x] Create tables
		- [x] vehicles
		- [x] trips
		- [x] vitals
		- [x] temps
		- [x] positions
	- [x] Queries
		- [x] Duplicate status
		- [x] Remove duplicates
		- [x] Insert test data
	- [x] Setup ORMlite
	- [x] Document structure
		- [x] Table layout
		- [x] Column details
		- [x] PID locations/size
	- [x] onCreate
	- [x] onRefresh
- [ ] Wire-framing
	- [ ] Vehicle list
	- [ ] Trip list
	- [ ] Trip explorer
		- [x] Map page
		- [x] Graph/Data page
		- [ ] Export page
- [ ] Documentation
	- [ ] Data recording to remove redundancy
	- [ ] Building back missing data


### Class stuff ###
- [ ] Create presentation
	- [ ] Introduction, describe app
	- [ ] How it works 
		- [ ] Stage 1 - [ ] Reading in sample trips
			- [ ] Rebuilding data
		- [ ] Stage 2 - [ ] Creating the recording process, publish app
			- [ ] Saving storage space
				- [ ] Not duplicate data
				- [ ] Split recording with 
		- [ ] Stage 3 - [ ] Future development
	- [ ] Interesting problems to overcome
		- [ ] Trip resolution
			- [ ] Switched from distance based to time based
		- [ ] Activity to Fragment communication through the ViewPagerAdapter
	- [ ] Stage 2 - [ ] how am I going to release it
	- [ ] Stage 3 - [ ] Monetization 
	- [ ] Demo
- [ ] Create report
	- [ ] Introduction, what is the purpose of your app
	- [ ] Technique detail
	- [ ] Functionality description
	- [ ] Summary
	- [ ] Future work
- [ ] Package source code
	- [ ] In-line documentation



### Vehicles ###
- [x] Create Garage singleton
	- [x] loadVehicles
	- [x] unloadVehicles
	- [x] getVehicle(int vehicleId)
- [x] Create vehicle object
	- [x] Configure for ORMlite
	- [x] loadTrips
	- [x] unloadTrips
	- [x] getTrip(int tripId)
	- [x] removeTrip(int tripId)
- [ ] MainActivity - Contains a list of vehicles
	- [x] Create ListView
	- [ ] Redesign ListView 
	- [ ] Long press to view/edit/delete
	- [ ] Zero-data case

### Trips ###
- [x] Create trip object
	- [x] Configure for ORMlite
	- [x] loadEntries
	- [x] unloadEntries
	- [x] addEntry
	- [x] addEntries
	- [x] removeEntry
	- [x] calculateExtremes
		- [x] Entry largest
		- [x] Entry smallest
	- [x] mostRecent(Dates[])
	- [x] leastRecent(Dates[])
- [ ] VehicleActivity - Contains a list of trips
	- [x] Create ListView
	- [ ] Redesign ListView
	- [x] Configure parent reference in manifest.xml
	- [ ] Long press to edit/delete
	- [ ] Zero-data case


### Trip ###
- [ ] TripActivity
	- [x] Configure parent reference in manifest.xml
	- [x] ViewPager
		- [x] SparseArray with WeakReference to fragments to implement Activity to Fragment communication
		- [x] getFragment()
		- [x] onRefresh()
	- [ ] Fragments
		- [ ] TripMapFragment
			- [x] Map data based on Trip Resolution
			- [ ] Filter selector
				- [ ] Update map with selected filter
					- [ ] POI
					- [ ] Temps
					- [x] RPMs
					- [x] Fuel consumption
					- [ ] Gears
		- [ ] TripInfoFragment
			- [x] Quick Stats
				- [x] Top speed
				- [x] Average MPG
				- [x] Time Moving
				- [x] Time Stationary
			- [ ] Driving Record
				- [ ] Stops (hard stops)
				- [ ] Turns (hard turns)
				- [ ] Accelerations (hard accelerations)
			- [ ] Zero-data case

#### Vital Object ####
- [x] Configure for ORMlite
- [x] equals
- [x] largest(Vitals[])
- [x] smallest(Vitals[])

#### Temp Object ####
- [x] Configure for ORMlite
- [x] equals
- [x] largest(Temps[])
- [x] smallest(Temps[])

#### Position Object ####
- [x] Configure for ORMlite
- [x] equals
- [x] largest(Positions[])
- [x] smallest(Positions[])


### Settings ###
- [ ] General settings
	- [ ] Units
- [ ] Vehicle settings
	- [ ] Add vehicle
	- [ ] Edit vehicle
- [x] Trip settings
	- [x] Add action bar to prefenceActivity
	- [x] Trip resolution (min time between each entry on map)


## Stage 2 ##
Stage 2 will be completed after class but before initial release to the app store.

### Continued setup ###
- [ ] Re-brand
	- [ ] New name
	- [ ] New logo
- [ ] Create release website
	- [ ] Explain the app
		- [ ] Show it working
		- [ ] Link to github
		- [ ] Link to app store
	- [ ] List of compatible devices
		- [ ] Links to buy
		- [ ] List any potential problems

### Vehicles ###
- [ ] Adding vehicle
	- [ ] Adding via VIN identification
		- [ ] Manual entry
		- [ ] Automatic scan via OBD II reader


### Trips ###
- [ ] VehicleActivity
	- [ ] Tabbed view
		- [ ] Trips - [ ] List of trips
		- [ ] Vehicle info on the current vehicle


### Trip ###
- [ ] Trip object
	- [ ] isSynced() - [ ] Returns trip sync status
	- [ ] sync(bool force) - [ ] Attempts to synchronize trip with remote server
- [ ] TripActivity
	- [ ] Fragments
		- [ ] TripInfoFragment
			- [ ] Links to graphActivity
				- [ ] Graph Explorer
				- [ ] HP & Torque vs RPM
				- [ ] Shift points
		- [ ] Export fragment
			- [ ] Sync
				- [ ] Sync to external (From format in settings)
					- [ ] Prompt for format/settings
					- [ ] Prompt for password
			- [ ] Export
				- [ ] Prompt for format/settings
				- [ ] Setup share intent
				- [ ] Types
					- [ ] CSV
					- [ ] XLSX
					- [ ] KML
					- [ ] GeoJSON

### Recording ###
- [ ] Background service
- [ ] Persistent notification
	- [ ] Detect when car is shut off
- [ ] Accessing sensors
	- [ ] Location
	- [ ] Accelerometer
	- [ ] Gyroscope
	- [ ] Bluetooth OBD reader


### Settings ###
- [ ] General Settings
	- [ ] Sync settings
		- [ ] Remote server
- [ ] Bluetooth adapter settings
	- [ ] Add device
		- [ ] Connection info
		- [ ] Test Connection
			- [ ] Prompt to add/update car if vin matches
	- [ ] Edit device
	- [ ] Remove device
	- [ ] Configure device
		- [ ] Auto connect (requires additional permissions)


## Stage 3 ##
Stage three will consist of various enhancements and changes that will get submitted as updates.  These will not happen in any particular order and certainly not all at once.  This is meant to represent a grab bag of all other ideas to put into future development.

### Continued setup ###
- [ ] Setup "Dispatch" companion app

### Trip ###
- [ ] Export fragment
	- [ ] Sync
		- [ ] Sync to dispatch (using non-redundant format)

### Recording ###
- [ ] Lower power record
- [ ] Choosing data to record


### Settings ###
- [ ] General Settings
	- [ ] Sync settings
		- [ ] Dispatch account