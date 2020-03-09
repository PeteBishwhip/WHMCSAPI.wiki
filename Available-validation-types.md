The following is a list of available validation types.

To ensure any input passed for sending to the WHMCS API (that is set and not null) is validated correctly, you can add the variable to the `ADDITIONAL_REQUIREMENTS` constant in the function class:

```
public const ADDITIONAL_REQUIREMENTS = [
    'variable' => 'array',
    'anotherVariable' => [
        'a string', 'Another string', 'One more',
    ],
];
```

| Validation Type             | Check                                                           |
|:----------------------------|:----------------------------------------------------------------|
| array                       | Ensures the variable is an array using `is_array()`.            |
| base64serializedarray.      | Ensures a base64-encoded, serialized array was passed.          |
| boolean                     | Ensures either `true` or `false` has been passed.               |
| datetime                    | Ensures a MySQL datetime has been passed. (YYYY-MM-DD HH:MM:SS) |
| date                        | Ensures a MySQL date has been passed. (YYYY-MM-DD)              |
| email                       | Ensures a correctly formatted email address has been passed.    |
| float                       | Ensures a `float` has been passed (e.g `1.23`)                  |
| ipaddress                   | Ensures a valid IP address was passed.                          |
| numeric                     | Ensures an integer or complete-numerical value was passed.      |
| string[] (Array of strings) | Ensures passed value matches one the specified strings.         |