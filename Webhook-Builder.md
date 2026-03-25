## Webhook Builder

Standalone webhook client for sending messages via Discord webhooks.

---

### Quick Start
### Send a text message with embed

```php
use Naneynonn\Webhook\WebhookClient;
use Naneynonn\Webhook\WebhookMessage;
use Naneynonn\Builder\EmbedBuilder;

$webhook = new WebhookClient('url');

$webhook->send(
  WebhookMessage::create()
    ->content('Check this out:')
    ->username('My Webhook')
    ->addEmbed(
      EmbedBuilder::create()
        ->title('Server Status')
        ->description('All systems operational')
        ->color(0x57F287)
        ->addField('Uptime', '99.9%', inline: true)
        ->addField('Latency', '42ms', inline: true)
        ->timestamp(date('c'))
    )
);
```

---

### Send a Components V2 message

> **Note:** When using `componentsV2()`, `content` and `embeds` are disabled — all content goes inside components.

> **Note:** Non-application webhooks cannot send interactive buttons (with `custom_id`). Use `Button::link()` instead.

```php
use Naneynonn\Webhook\WebhookClient;
use Naneynonn\Webhook\WebhookMessage;
use Naneynonn\Builder\Component\{TextDisplay, Section, Separator, Container, Thumbnail, ActionRow, Button};
use Naneynonn\Enums\SeparatorSpacing;

$webhook = new WebhookClient('url');

$webhook->send(
  WebhookMessage::create()
    ->componentsV2()
    ->addComponent(
      Container::create()
        ->accentColor(0x57F287)
        ->addComponent(TextDisplay::create('## Deploy Successful'))
        ->addComponent(Separator::create()->spacing(SeparatorSpacing::SMALL))
        ->addComponent(
          Section::create()
            ->addText('**App:** my-service')
            ->addText('**Version:** v2.4.1')
            ->addText('**Region:** eu-west-1')
            ->accessory(Thumbnail::create('https://example.com/check.png'))
        )
        ->addComponent(
          ActionRow::create()
            ->addComponent(Button::link('https://logs.example.com', 'View Logs'))
            ->addComponent(Button::link('https://dashboard.example.com', 'Dashboard'))
        )
    )
);
```

---

### Send with file attachments

Use `attachment://filename` in components to reference uploaded files.

```php
use Naneynonn\Webhook\WebhookClient;
use Naneynonn\Webhook\WebhookMessage;
use Naneynonn\Builder\Component\{TextDisplay, MediaGallery};

$webhook = new WebhookClient('url');

$webhook->sendWithFiles(
  WebhookMessage::create()
    ->componentsV2()
    ->addComponent(TextDisplay::create('## Weekly Report'))
    ->addComponent(
      MediaGallery::create()
        ->addItem('attachment://chart.png', 'Revenue chart')
        ->addItem('attachment://users.png', 'User growth')
    ),
  files: [
    ['filename' => 'chart.png', 'content' => file_get_contents('/path/to/chart.png')],
    ['filename' => 'users.png', 'content' => file_get_contents('/path/to/users.png')],
  ]
);
```

---

### Edit / Delete

```php
use Naneynonn\Webhook\WebhookClient;
use Naneynonn\Webhook\WebhookMessage;

$webhook = new WebhookClient('url');

// Send
$response = $webhook->send(
  WebhookMessage::create()->content('Hello'),
  wait: true
);

// Edit
$webhook->edit(
  $response['id'],
  WebhookMessage::create()->content('Updated!')
);

// Delete
$webhook->delete($response['id']);
```

