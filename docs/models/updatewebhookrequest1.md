# UpdateWebhookRequest1


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `webhook_id`                                                            | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `update_webhook_request`                                                | [models.UpdateWebhookRequest](../models/updatewebhookrequest.md)        | :heavy_check_mark:                                                      | N/A                                                                     |