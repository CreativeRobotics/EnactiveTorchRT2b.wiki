This explains how the default code for updating the device works. This is the code that runs every time the updateUser() function is called.

UpdateUser() does the following:

`userButtonAction()`

This updates the user button and records if it has changed state and will call a buttonOnAction or buttonOffAction function depending on the state. It uses a configuration setting called buttonActionToggle which, when enabled, will call the on and off functions alternately each time the button is pressed to enable it to work as an on/off toggle.

`userSwitchAction()`

This updates the user slide switch, and logs if it has changed state.

`if(device.buttonActionToggle && device.buttonActionToggleState) mapSensors()`

The buttonActionToggle variable tells the device that it should toggle between states each time the user button is pressed. If buttonActionToggleState is true, it will call the mapSensors() function.

`else if(device.userButtonState == true)  mapSensors()`

If buttonActionToggle is not enables, then it calls the mapSensors() function only if the button is pressed.

`else noMapSensors()`

The noMapSensors() function ensures that all haptic outputs are set to zero.