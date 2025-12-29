# Auth
(*auth*)

## Overview

### Available Operations

* [create_token](#create_token) - Exchange credentials for an access token

## create_token

Exchange credentials for an access token

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.auth.create_token(request={
        "grant_type": theneo_srhyo_aegisai_moderation_media_processing_apii_python.GrantType.API_KEY,
        "api_key": "ak_live_xxxxxxxxxxxxxxxxx",
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `request`                                                               | [models.CreateTokenRequestBody](../../models/createtokenrequestbody.md) | :heavy_check_mark:                                                      | The request object to use for the request.                              |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.CreateTokenResponse](../../models/createtokenresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |