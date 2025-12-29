# Webhook


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                                                                 | *str*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |
| `url`                                                                | *str*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |
| `events`                                                             | List[[models.WebhookEvents](../models/webhookevents.md)]             | :heavy_check_mark:                                                   | N/A                                                                  |
| `status`                                                             | [models.WebhookStatus](../models/webhookstatus.md)                   | :heavy_check_mark:                                                   | N/A                                                                  |
| `secret`                                                             | *OptionalNullable[str]*                                              | :heavy_minus_sign:                                                   | Used to sign webhook requests (shown only on creation).              |
| `created_at`                                                         | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_check_mark:                                                   | N/A                                                                  |
| `updated_at`                                                         | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_check_mark:                                                   | N/A                                                                  |