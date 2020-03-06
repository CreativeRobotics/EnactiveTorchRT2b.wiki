# Software structure:

THe file "ETRT-DCU.h" contains all the main variables for the device plus some core functions to control aspects of the hardware such as enabling and disabling peripherals and voltage sources.

The majority of key variables are stored in two data structures calles 'settings' and 'device'.
The settings structure holds configuration data for the DCU such as wifi settings and  and the device structure contains data about the current state of the device including inputs and outputs, and configuration settings relating to data logging.

# Startup system.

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

The DCU_States tab contains handler functions for each state, with each returning a variable of type dcuState_t indicating the state the device should be in.

During startup the device will work through an initialisation process starting with powerint up peripherals like the SD card and the wireless module. Once done it will attempt to open a file called 'settings.txt' on the SD card and read the contents into the command system.

Any commands in the file will be applied at this stage, and if no file is found it will use the default settings.

Once the settings have been applied it will initialise the inertial measurement unit, and apply any calibration values to it, and if a wifi password and SSID have been set from the SD card it will attempt to connect - this may take several seconds.

When the startup procedure has completed the device enters the DCU_RUNNING_STANDBY state and will repeatedly call the updateIdle() function. A state called DCU_RUNNING_EXPERIMENT is also available, which calls a function called updateExperiment(). Currently these two stated perform exactly the same functions.

# System update

A function called updateSystem() handles all essential tasks for the device and needs to be called as reguarly as possible. This handles reading of the user controls, updating the command system, reading the battery voltage, and updating the real time clock millisecond counter. The real time clock counts in seconds, minutes and hours, so an additional function is used to allow the data log timestamps to have millisecond timing.

The updateSystem() function does not handle sensor input, haptic output or data logging.

IMPORTANT: We will refer to this core updater as the _system_ _update_ but this is intended to run in the background. The main operations of the device that handle data logging, sensor reading etc are handled by a different, slower, updating system called _device_ _update_

_system_ _update_ - Runs as fast as possible and handles background tasks.

_device_ _update_ - Runs at a user specified rate and handles any user code, data logging, sensor mapping etc.

# Device update

During the startup procedure, two inputs from the sensor head are measured in an attempt to determine the sensor type. Currently they are Sonar or Lidar.

When the updateIdle() function is called, it uses a function called updateNow() to check if it is time to update the rest of the device. This relies on a device setting called device.updateInterval which specifies in milliseconds the interval between device updates.

If updateNow() returns true, two functions are called:

updateUser() - This updates any user supplied code, or the default sensor to haptic mapping supplied with the default firmware.
  
updateDataLogs() - If enabled, this will update any data logs.



