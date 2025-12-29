# Policies
(*policies*)

## Overview

### Available Operations

* [create_policy](#create_policy) - Create a moderation policy
* [list_policies](#list_policies) - List policies
* [get_policy](#get_policy) - Get a policy
* [update_policy](#update_policy) - Update a policy

## create_policy

Create a moderation policy

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.policies.create_policy(name="Default Safety Policy", rules={
        "categories": [
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.NUDITY,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.SEXUAL,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.VIOLENCE,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.GORE,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.HATE,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.HARASSMENT,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.SELF_HARM,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.DRUGS,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.WEAPONS,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.PROFANITY,
            theneo_srhyo_aegisai_moderation_media_processing_apii_python.Categories.PII,
        ],
        "thresholds": {
            "nudity": 0.75,
            "sexual": 0.8,
            "violence": 0.7,
            "gore": 0.6,
            "hate": 0.55,
            "harassment": 0.6,
            "self_harm": 0.5,
            "drugs": 0.65,
            "weapons": 0.7,
            "profanity": 0.7,
            "pii": 0.5,
        },
        "actions": {
            "on_flag": theneo_srhyo_aegisai_moderation_media_processing_apii_python.OnFlag.BLUR,
            "on_review_required": theneo_srhyo_aegisai_moderation_media_processing_apii_python.OnReviewRequired.QUARANTINE,
            "on_unknown": theneo_srhyo_aegisai_moderation_media_processing_apii_python.OnUnknown.QUARANTINE,
        },
    }, description="Blocks high-risk content; blurs/mutes medium-risk.")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `name`                                                                  | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `rules`                                                                 | [models.Rules](../../models/rules.md)                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `description`                                                           | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | N/A                                                                     |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.CreatePolicyResponse](../../models/createpolicyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## list_policies

List policies

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.policies.list_policies(limit=25)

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

**[models.ListPoliciesResponseBody](../../models/listpoliciesresponsebody.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 401              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## get_policy

Get a policy

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.policies.get_policy(policy_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `policy_id`                                                         | *str*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.GetPolicyResponseBody](../../models/getpolicyresponsebody.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 401, 404         | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## update_policy

Update a policy

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.policies.update_policy(policy_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `policy_id`                                                                             | *str*                                                                                   | :heavy_check_mark:                                                                      | N/A                                                                                     |
| `idempotency_key`                                                                       | *Optional[str]*                                                                         | :heavy_minus_sign:                                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/>             |
| `name`                                                                                  | *Optional[str]*                                                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `description`                                                                           | *OptionalNullable[str]*                                                                 | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `status`                                                                                | [Optional[models.UpdatePolicyRequestStatus]](../../models/updatepolicyrequeststatus.md) | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `rules`                                                                                 | [Optional[models.Rules]](../../models/rules.md)                                         | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `retries`                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                        | :heavy_minus_sign:                                                                      | Configuration to override the default retry behavior of the client.                     |

### Response

**[models.UpdatePolicyResponse](../../models/updatepolicyresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401, 404         | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |