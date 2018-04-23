Set this callback on developer.sigfox.com.

* Change `owner` to your Owner ID, you'll find this in User Profile page.

* Set `Authentication` header to one of your API Keys.

* Set HTTP type to POST with application/json content type

## Uplink

```
{
	"registration": {
		"mac": "SIGFOX{device}",
		"status": "{data}",
		"firmware": "Sigfox",
		"version": "1.0.0",
		"alias": "{device}",
		"owner": "<enter-your-owner-id>",
		"platform": "sigfox",
		"snr": "{snr}",
		"rssi": "{rssi}",
		"station": "{station}",
		"lat": "{lat}",
		"lon": "{lng}"
	}
}
```

## Downlink

Downlink callbacks are served from the `status` variable. Point the downlink HTTP POST callback from backend.sigox.com with following payload:

```
{
  "registration": {
    "mac": "SIGFOX{device}",
    "firmware": "Sigfox",
    "version": "1.0.0",
    "alias": "{device}",
    "owner": "<enter-your-owner-id>",
    "platform": "sigfox",
    "snr": "{snr}",
    "rssi": "{rssi}",
    "station": "{station}",
    "lat": "{lat}",
    "lon": "{lng}",
    "ack": "{ack}"
  }
}
```

To send some data to your SigFox when requested, store it in your `device.status` variable using Status Transformer, e.g.

```
//
// Sample SigFox Downlink Transformer
//

var transformer = function(status, device) {
    var response = 54321;
    var bytes = response.hex();
    console.log("SFDL:"+bytes);
    return bytes;
};
```