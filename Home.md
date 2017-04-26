
* * *

## Class: BTaps
Represents a PS-BTaps device

**btaddr**: `String` , Bluetooth address of device provided at construction
**timers**: `Array.&lt;BTapsTimer&gt;` , Timers on device, empty when disconnected
**enabled**: `Boolean` , Current state of the switch, always false when disconnected
**timers**: `Object` , switch state on device (true = On; false = Off)
### BTaps.connect() 

Connect to device

**Returns**: `Promise`, resolves on successful connection; rejected when device not found, serial channel not found on device, write timeout, write failure

### BTaps.disconnect() 

Disconnect from device


### BTaps.setSwitch(enabled) 

Set the state of the switch (On/Off)

**Parameters**

**enabled**: `Boolean`, if true, turn switch On; otherwise, turn it Off

**Returns**: `Promise`, resolves to device response Buffer; rejected if socket write fails or response timeout

### BTaps.setDateTimeNow() 

Synchronize the device to the current time

**Returns**: `Promise`, resolves to device response Buffer; rejected on write fail or response timeout

### BTaps.createTimer(timer) 

Create a timer on device

**Parameters**

**timer**: `BTapsTimer`, timer to set on device

**Returns**: `Promise`, resolves to device response; rejected on write fail or response timeout

### BTaps.modifyTimer(timer) 

Modify an existing device timer

**Parameters**

**timer**: `BTapsTimer`, timer to set on device

**Returns**: `Promise`, resolves to device response; rejected on write fail or response timeout

### BTaps.deleteTimer(timer) 

Delete a timer from device

**Parameters**

**timer**: `BTapsTimer | Number`, timer object or identifier to remove

**Returns**: `Promise`, resolves to device response; rejected on write fail or response timeout

### BTaps.getState() 

Request timers and enabled state stored on device

**Returns**: `Promise.&lt;State&gt;`, resolves to State; rejected on write fail or response timeout


## Class: BTapsTimer
Timer datatype for PS-BTaps1 switch

**id**: `Number` , Numeric identifier for timer, [0,255]
**name**: `String` , Text identifier for timer, upto 16 characters
**startTime**: `Array.&lt;Number&gt;` , Time the switch becomes enabled, [hour,minute]
**endTime**: `Array.&lt;Number&gt;` , Time the switch becomes disabled, [hour,minute]
**enabled**: `Boolean` , Timer active flag
**repeatDayByte**: `Number` , Days on which the timer should be repeated - 8-bit integer, bits 1-7 represent Monday thru Sunday (1=active, 0=inactive), bit 0 is always reserved (value = 0).


* * *










