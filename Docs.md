# btaps-node

Pluggable BTaps Module



* * *

## Class: BTaps
Represents a PS-BTaps device


**btaddr**: `String` , Bluetooth address of device provided at construction
**timers**: `Array.<BTapsTimer>` , Timers on device, empty when disconnected
**enabled**: `Boolean` , Current state of the switch, always false when disconnected
### btaps-node.BTaps.connect() 

Connect to available bluetooth serial port on device

**Returns**: `Promise.<undefined, Error>`

### btaps-node.BTaps.disconnect() 

Disconnect from device


### btaps-node.BTaps.setSwitch(enabled) 

Set the state of the switch (On/Off)

**Parameters**

**enabled**: `Boolean`, if true, turn switch On; otherwise, turn it Off

**Returns**: `Promise.<Buffer, Error>`

### btaps-node.BTaps.setDateTimeNow() 

Synchronize the device to the current time

**Returns**: `Promise.<(Buffer|Error)>`

### btaps-node.BTaps.createTimer(timer) 

Create a timer on device

**Parameters**

**timer**: `BTapsTimer`, timer to set on device

**Returns**: `Promise.<(Buffer|Error)>`

### btaps-node.BTaps.modifyTimer(timer) 

Modify an existing device timer

**Parameters**

**timer**: `BTapsTimer`, timer to set on device

**Returns**: `Promise.<(Buffer|Error)>`

### btaps-node.BTaps.deleteTimer(timer) 

Delete a timer from device

**Parameters**

**timer**: `BTapsTimer | Number`, timer object or identifier to remove

**Returns**: `Promise.<(Buffer|Error)>`

### btaps-node.BTaps.getState() 

Request timers and enabled state stored on device

**Returns**: `Promise<(Object|Error)>`


## Class: BTapsTimer
Timer datatype for PS-BTaps1 switch

**id**: `Number` , Numeric identifier for timer, [0,255]
**name**: `String` , Text identifier for timer, upto 16 characters
**startTime**: `Array.<Number>` , Time the switch becomes enabled, [hour,minute]
**endTime**: `Array.<Number>` , Time the switch becomes disabled, [hour,minute]
**enabled**: `Boolean` , Timer active flag
**repeatDayByte**: `Number` , Days on which the timer should be repeated - 8-bit integer, bits 1-7 represent Monday thru Sunday (1=active, 0=inactive), bit 0 is always reserved (value = 0).


* * *










