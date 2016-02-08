* [Introduction](#introduction)
* [Public methods](#public-methods)
  * [updateRegister](#updateregister)
  * [getValue](#getvalue)
  * [controlOutput](#controloutput)
* [Available device subclasses](Device-subclasses)

# Introduction

Unlike other libraries created for [SWAP](https://github.com/panStamp/panstamp/wiki/Simple%20Wireless%20Abstract%20Protocol), uSWAP relies on a specific subclass for each device. Not having to deal with XML files, uSWAP needs to know in advance about the devices contained in the network. At the same time, uSWAP can not dynamically allocate devices in memory; each device is statically allocated during compilation, meaning that adding new devices implies rebuilding the entire application and re-flashing onto the target MCU.

uSWAP only supports regular SWAP registers, that is standard registers (device address, Tx interval, network id, etc) can not be set by this library. Instead, other configuration interfaces can be used (please take a look at our [Python tools](https://github.com/panStamp/panstamp/wiki/Python-tools)).

# Public methods,

In order for the devices to be visible and accessible from the user application, every device subclass needs to implement the following public methods:

## updateRegister

```C++
/**
 * updateRegister
 *
 * Update values in memory with new register information
 *
 * @param regId register id
 * @param value register value
 *
 * @return true if a valid register was updated. Return false otherwise
 */
 uint8_t updateRegister(uint8_t regId, SWDATA *value)
```

This method is automatically called by the SWAP stack whenever a status packet is received from the wireless device. The affected register and endpoints need to be updated here and then a MQTT message has to be transmitted showing the new values.

## getValue

```C++
/**
 * getValue
 *
 * Get endpoint value
 *
 * @param val Current value returned in string format
 * @param name Endpoint name
 *
 * @return true if a valid endpoint was found. Return false otherwise
 */
 uint8_t getValue(char *val, char *name)
```

_getValue_ is used to get the char* string representation of the endpoint whose name is passed as argument to the function.

## controlOutput

```C++
/**
 * controlOutput
 *
 * Control output value
 *
 * @param name endpoint name
 * @param value output value in string format
 *
 * @return true in case of command successfully transmitted. Return false otherwise
 */
virtual uint8_t controlOutput(char *name, uint8_t *buf) {return false;}
```

_controlOutput_ needs to be implemented only by those device subclasses with controllable endpoints (outputs or internal setpoints).