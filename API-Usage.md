# Welcome to the geolocation wiki!

## API Usage

The Geolocation API is a wrapper API that calls the Google Geolocation API to return data as expected.

### Usage
Upon doing a post to the `http://127.0.0.1:8000/georesults/` using the following data as example:
```
{
	"apscan_data": [
		{
			"band": "2.4",
			"bssid": "9c:b2:b2:66:c1:be",
			"channel": "5",
			"frequency": 2432,
			"rates": "1.0 - 135.0 Mbps",
			"rssi": -44,
			"security": "wpa-psk",
			"ssid": "HUAWEI-B315-C1BE",
			"timestamp": 1522886948.0,
			"vendor": "HUAWEI TECHNOLOGIES CO.,LTD",
			"width": "20"
		}
}
```