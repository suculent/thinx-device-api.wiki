This is internal feature in development. Similarly to AWS Lambda, it's a cloud-based JavaScript function, executed when your device updates its `status` attribute. 

As a user, you will be allowed to manage such functions and attach them to your device.

# Description

Status transformer is a JavaScript function, that takes at least one parameter (`status` as string), and is expected to process it and return a human-readable value.
Optionally, the function can receive a limited device descriptor, that should help you identifying the device using UDID or Alias.
And one more thing... keep in mind, that you can also perform URL requests as well as a webhook to integrate any other service outside THiNX. 

# Example

## Device

IoT device is sending its battery voltage. The value is prefixed by `0xba` (battery) and encoded to a float value. Keep in mind, that the device has an ARM CPU while the cloud is running on x86 machine - therefore there's a difference in endianness of the value.

> See the device code at https://github.com/suculent/thinx-example-battery-uart-wifi

## Status Transformer

```

//
// Sample tag byte->float parser
// Expected value is 0xbaXXXXXXXX where XXXXXXXX are 4 bytes float battery voltage
// (You may decide on your own tag length or structure, this is just an example.)
//

var transformer = function(status, device) {

    // Check the prefix for 'ba'
    const tag = ststr.substr(0, 2); // start, length
    var icon = "";
    if (tag == "ba") {
      const hex_voltage = ststr.substr(2, ststr.length - 2);						
      const voltage = hexToFloat(flipHexString("0x" + hex_voltage, 8));
      if (voltage < 3.4) { 
        icon = "#!"; // show yellow warning sign when battery is bellow specified level
      }
      return "Battery " + voltage + " V" + icon;
    } else {
      return status; // in case return value is undefined, original status will be displayed
    }

    //
    // Convenience functions
    //

    // Convert between endians			
    var flipHexString = function(hexValue, hexDigits) {
      var h = hexValue.substr(0, 2);
      for (var i = 0; i < hexDigits; ++i) {
        h += hexValue.substr(2 + (hexDigits - 1 - i) * 2, 2);
      }
      return h;
    };

    // Convert hexadecimal value to float
    var hexToFloat = function(hex) {
      var s = hex >> 31 ? -1 : 1;
      var e = (hex >> 23) & 0xFF;
      return s * (hex & 0x7fffff | 0x800000) * 1.0 / Math.pow(2, 23) * Math.pow(2, (e - 127));
    };

};
```