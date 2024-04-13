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