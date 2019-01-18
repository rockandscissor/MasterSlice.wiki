These are the built in theme functions that simplify common developer tasks to reduce the amount of code that needs to be written. Like everything in this theme they are optional and can be commented out or removed from the source file if not needed.

[ms_get_icon](#ms_get_icon-string-resourcefilename-) - _Get a specified favicon from the current set_  
[ms_get_color](#ms_get_color-string-storedcolorname--masterslice-) - _Get a stored colour from the theme palette_  

***
***

### `ms_get_icon( string $resourceFilename )`

Retrieves the full path of the specified icon from the current favicon set.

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

***
***

### `ms_get_color( string $storedColorName = 'masterslice' )`

Retrieves the hex code of the specified colour from the stored theme colours.


***

### Description

The hex code returned is based on the option set in stored theme colours and by default is set to MasterSlice orange if no string is specified.

***

### Parameters

`$storedColorName`
  _(string) (optional) Name of a stored colour from the theme palette._

***

### Return

  _(string) CSS formatted hex code

***

### Source

File: functions/theme-functions.php

```php
ms_get_color($storedColorName = 'masterslice') {

}
```

### Changelog

Version | Description
------- | -----------
0.1 | Introduced