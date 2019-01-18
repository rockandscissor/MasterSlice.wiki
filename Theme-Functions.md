### `ms_get_icon( string $resourceFilename )`

Retrieves the full path of the specified icon from the current favicon set.

***

### Description

The path returned is based on the option set in MasterSlice > Settings and by default is set to the masterslice favicon set.

To generate compatible favicon sets,  use a service like `https://realfavicongenerator.net`

***

### Parameters

`$resourceFilename`
  _(string) (required) Filename of favicon set file to retrieve._

***

### Return

  _(string) Full path to the specified filename relative to the theme

***

### Source

File: functions/theme-functions.php

```php
ms_get_icon($resourceFilename) {
  $icon_path = get_option('_ms_theme_icon_path', 'masterslice');
  return $icon_path;
}
```

### Changelog

Version | Description
------- | -----------
0.1 | Introduced