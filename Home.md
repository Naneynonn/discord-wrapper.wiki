Discord Wrapper is an easy to use cacheable PHP wrapper.

Example of use:
```php
<?php

require 'vendor/autoload.php';

use Naneynonn\Api\Client as DiscordApiClient;

$config = [
  'bot' => [
    'token' => '',
  ]
];

$api = new DiscordApiClient($config);
$guild = $api->guild->getGuild(guild_id: '763291052341461022', params: ['with_counts' => true]);

echo $guild['name'];
// or
var_dump($guild);
```

## Cache
All GET requests are automatically cached for 10 minutes. If you need to disable this parameter, add `cache_ttl: NULL` to your request. You, also, can increase the cache time in seconds.
Example: 
```php
$api->guild->getGuild(guild_id: 'guild_id', params: ['with_counts' => true], cache_ttl: null);
```

## Proxy
Add this parameter to the config:
```php
$config = [
  'proxy' => [
    'http'  => 'http://localhost:8125', // Use this proxy with "http"
    'https' => 'http://localhost:9124', // Use this proxy with "https",
    'no' => ['.mit.edu', 'foo.com']    // Don't use a proxy with these
    ]
];``

## How to use
This wrapper almost completely copies the data from the original Discord API. All additional information can be found in the Discord documentation. The exception is the name of the resources. Application is shortened to Apps, and some sections are merged into a shorter one, such as Guild.