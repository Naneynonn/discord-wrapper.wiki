## [Application](https://discord.com/developers/docs/resources/application) and [Application Role Connection Metadata](https://discord.com/developers/docs/resources/application-role-connection-metadata)

### Get Current Application
#### Properties

| property | type |
|----------|------|
| `cache_ttl` | `?int` |

#### How to use
```php
$apps = $api->apps->getCurrentApplication();
```

### Edit Current Application
#### Properties
| property | type |
|----------|------|
| `params` | `array` |
| `cache_ttl` | `?int` |

#### How to use

```php
$apps = $api->apps->editCurrentApplication(params: []);
```

### Get Application Role Connection Metadata Records
#### Properties

| property | type |
|----------|------|
| `application_id` | `string` |
| `cache_ttl` | `?int` |

#### How to use

```php
$apps = $api->apps->getApplicationRoleConnectionMetadataRecords(application_id: 'application_id');
```

### Update Application Role Connection Metadata Records
#### Properties

| property | type |
|----------|------|
| `application_id` | `string` |
| `cache_ttl` | `?int` |

#### How to use

```php
$apps = $api->apps->updateApplicationRoleConnectionMetadataRecords(application_id: 'application_id');
```

## [Audit Log](https://discord.com/developers/docs/resources/audit-log)

### Get Guild Audit Log

#### Required Permission

- `VIEW_AUDIT_LOG`

#### Properties

| property | type |
|----------|------|
| `guild_id` | `string` |
| `params` | `array` |
| `cache_ttl` | `?int` |

#### How to use

```php
$audit = $api->audit->getGuildAuditLog(guild_id: 'guild_id', params: []);
```

## [Auto Moderation](https://discord.com/developers/docs/resources/auto-moderation)

### List Auto Moderation Rules For Guild

#### Required Permission

- `MANAGE_GUILD`  

#### Properties

| property | type |
|----------|------|
| `guild_id` | `string` |
| `cache_ttl` | `?int` |

#### How to use

```php
$automod = $api->automod->listAutoModerationRulesForGuild(guild_id: 'guild_id');
```

### Get Auto Moderation Rule

#### Required Permission

- `MANAGE_GUILD`  

#### Properties

| property | type |
|----------|------|
| `guild_id` | `string` |
| `rule_id` | `string` |
| `cache_ttl` | `?int` |

#### How to use

```php
$automod = $api->automod->getAutoModerationRule(guild_id: 'guild_id', rule_id: 'rule_id');
```

### Create Auto Moderation Rule

#### Required Permission

- `MANAGE_GUILD`  

#### Properties

| property | type |
|----------|------|
| `guild_id` | `string` |
| `params` | `array` |
| `reason` | `string` |
| `cache_ttl` | `?int` |

#### How to use

```php
$automod = $api->automod->createAutoModerationRule(guild_id: 'guild_id', params: [], reason: 'reason');
```

### Modify Auto Moderation Rule

#### Required Permission

- `MANAGE_GUILD`  

#### Properties

| property | type |
|----------|------|
| `guild_id` | `string` |
| `rule_id` | `string` |
| `params` | `array` |
| `reason` | `string` |
| `cache_ttl` | `?int` |

#### How to use

```php
$automod = $api->automod->modifyAutoModerationRule(guild_id: 'guild_id', rule_id: 'rule_id', params: [], reason: 'reason');
```

### Delete Auto Moderation Rule

#### Required Permission

- `MANAGE_GUILD`  

#### Properties

| property | type |
|----------|------|
| `guild_id` | `string` |
| `rule_id` | `string` |
| `reason` | `string` |
| `cache_ttl` | `?int` |

#### How to use

```php
$automod = $api->automod->deleteAutoModerationRule(guild_id: 'guild_id', rule_id: 'rule_id', reason: 'reason');
```

