# Webhooks
(*webhooks*)

## Overview

### Available Operations

* [create_webhook](#create_webhook) - Create a webhook
* [list_webhooks](#list_webhooks) - List webhooks
* [get_webhook](#get_webhook) - Get a webhook
* [update_webhook](#update_webhook) - Update a webhook
* [delete_webhook](#delete_webhook) - Delete a webhook

## create_webhook

Create a webhook

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.webhooks.create_webhook(url="https://experienced-sailor.biz/", events=[
        theneo_srhyo_aegisai_moderation_media_processing_apii_python.Events.JOB_SUCCEEDED,
    ], status=theneo_srhyo_aegisai_moderation_media_processing_apii_python.CreateWebhookRequestStatus.ACTIVE)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `url`                                                                                     | *str*                                                                                     | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `events`                                                                                  | List[[models.Events](../../models/events.md)]                                             | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `idempotency_key`                                                                         | *Optional[str]*                                                                           | :heavy_minus_sign:                                                                        | Provide a unique key to make POST requests idempotent (safe to retry).<br/>               |
| `status`                                                                                  | [Optional[models.CreateWebhookRequestStatus]](../../models/createwebhookrequeststatus.md) | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `retries`                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                          | :heavy_minus_sign:                                                                        | Configuration to override the default retry behavior of the client.                       |

### Response

**[models.CreateWebhookResponse](../../models/createwebhookresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## list_webhooks

List webhooks

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.webhooks.list_webhooks(limit=25)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `cursor`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Pagination cursor.                                                  |
| `limit`                                                             | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Page size.                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ListWebhooksResponseBody](../../models/listwebhooksresponsebody.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 401              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## get_webhook

Get a webhook

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.webhooks.get_webhook(webhook_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `webhook_id`                                                        | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GetWebhookResponseBody](../../models/getwebhookresponsebody.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 401, 404         | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## update_webhook

Update a webhook

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.webhooks.update_webhook(webhook_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `webhook_id`                                                                              | *str*                                                                                     | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `idempotency_key`                                                                         | *Optional[str]*                                                                           | :heavy_minus_sign:                                                                        | Provide a unique key to make POST requests idempotent (safe to retry).<br/>               |
| `url`                                                                                     | *Optional[str]*                                                                           | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `events`                                                                                  | List[[models.UpdateWebhookRequestEvents](../../models/updatewebhookrequestevents.md)]     | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `status`                                                                                  | [Optional[models.UpdateWebhookRequestStatus]](../../models/updatewebhookrequeststatus.md) | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `retries`                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                          | :heavy_minus_sign:                                                                        | Configuration to override the default retry behavior of the client.                       |

### Response

**[models.UpdateWebhookResponse](../../models/updatewebhookresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401, 404         | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## delete_webhook

Delete a webhook

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    aegisai_moderation_media_processing_apii_python.webhooks.delete_webhook(webhook_id="<id>")

    # Use the SDK ...

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `webhook_id`                                                            | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 401, 404         | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |