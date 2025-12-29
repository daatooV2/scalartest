# Users
(*users*)

## Overview

### Available Operations

* [get_me](#get_me) - Get current user profile

## get_me

Get current user profile

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.users.get_me()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GetMeResponseBody](../../models/getmeresponsebody.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 401              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |