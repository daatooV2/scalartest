# Reports
(*reports*)

## Overview

### Available Operations

* [create_moderation_report](#create_moderation_report) - Create a moderation report from a job result

## create_moderation_report

Create a moderation report from a job result

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.reports.create_moderation_report(job_id="<id>", format_=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Format.JSON, include_evidence=False, locale="en")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `job_id`                                                                | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `format_`                                                               | [models.Format](../../models/format_.md)                                | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `include_evidence`                                                      | *Optional[bool]*                                                        | :heavy_minus_sign:                                                      | N/A                                                                     |
| `locale`                                                                | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | N/A                                                                     |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.CreateModerationReportResponse](../../models/createmoderationreportresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |