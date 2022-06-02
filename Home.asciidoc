### `new MiBand(device[, options])`
- `device` <Object> as returned from node-ble
- `options` <Object>
  - `timeZone` <String> | <Number> `'+03:00'`, `'Europe/Berlin'` or `+180`
  - `place` <String> Name of place (for weather data)

### static async `MiBand.findDevice(mac[, timeout])`
- `mac` <String> `'00:11:22:33:44:55'`
- `timeout` <Number> Milliseconds until the search is cancelled
- Returns: `device` <Object> as returned from node-ble

### async `band.connect([options])`
- `options` _see above_
- Returns: Instance of class MiBand

### async `band.disconnect()`
Does not end the Node process.

### async `band.authenticate(key)`
- `key` <Buffer> secret 128-bit key (16 bytes long)
- Returns: Instance of class MiBand

### async `band.setLocalTime([date])`
- `date` <Date> | <MiDate> | <String> Date that will be written to the band including a timezone offset **Default:** `new Date()`
  Internally <MiDate> is used to store an arbitrary timezone offset, which can be specified usind RFC3339 notation.

### async `setDateFormat(format)`
- `format` <String> The format can be of the form: MM/dd/yyyy or dd.MM.yyyy

### async `setLocale(locale)`
- `locale` <String> en_US, de_DE

### async `setUserInfo(birthday, isFemale, height, weight, id)`
- `birthday` <Date> | <MiDate> | <String>
- `isFemale` <Boolean>
- `height` <Number> in cm
- `weight` <Number> in kg
- `id` <Number> internally unsigned 32-bit integer like 0xdeadbeef