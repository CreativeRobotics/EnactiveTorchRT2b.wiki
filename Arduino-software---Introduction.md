Software structure:

THe file "ETRT-DCU.h" contains all the main variables for the device plus some core functions to control aspects of the hardware such as enabling and disabling peripherals and voltage sources.

The majority of key variables are stored in two data structures calles 'settings' and 'device'.
The settings structure holds configuration data for the DCU such as wifi settings and  and the device structure contains data about the current state of the device including inputs and outputs, and configuration settings relating to data logging.

Startup system.

The device start up procedure is handled by a state machine defined in the main loop() function. The following states are defined (but not all are used)

* DCU_SPEEPING
* DCU_GOINGTOSLEEP
* DCU_STARTING
* DCU_STARTING_SDHC
* DCU_STARTING_WIRELESS
* DCU_STARTING_IMU
* DCU_STARTING_OUTPUTS
* DCU_STARTING_INPUTS
* DCU_START_READING_SETTINGS
* DCU_READING_SETTINGS
* DCU_APPLYING_DEFAULTS
* DCU_CONNECTING_WIFI
* DCU_WAITING_FOR_WIFI
* DCU_FINISHED_STARTUP
* DCU_RESTARTING_SDHC
* DCU_RUNNING_STANDBY
* DCU_RUNNING_EXPERIMENT
