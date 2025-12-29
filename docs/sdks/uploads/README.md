# Uploads
(*uploads*)

## Overview

### Available Operations

* [create_file](#create_file) - Create a file record and get an upload URL
* [create_multipart_part_url](#create_multipart_part_url) - Get a presigned URL for one multipart upload part
* [complete_multipart_upload](#complete_multipart_upload) - Complete a multipart upload

## create_file

Create a file record and get an upload URL

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.uploads.create_file(purpose=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Purpose.INPUT, mime_type="video/mp4", size_bytes=23849234, filename="lecture_clip.mp4", checksum_sha256="e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855", metadata={
        "source": "qbit-studio",
        "lecture": "toc-part-3",
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `purpose`                                                               | [models.Purpose](../../models/purpose.md)                               | :heavy_check_mark:                                                      | N/A                                                                     |
| `mime_type`                                                             | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `size_bytes`                                                            | *int*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `x_request_id`                                                          | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | N/A                                                                     |
| `filename`                                                              | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | N/A                                                                     |
| `checksum_sha256`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Optional, recommended for integrity.                                    |
| `metadata`                                                              | Dict[str, *Any*]                                                        | :heavy_minus_sign:                                                      | N/A                                                                     |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.CreateFileResponse1](../../models/createfileresponse1.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 401              | application/json |
| models.Error     | 400, 429         | application/json |
| models.Error     | 500              | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## create_multipart_part_url

Get a presigned URL for one multipart upload part

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.uploads.create_multipart_part_url(file_id="<id>", upload_id="mpu_01HXYZ...", part_number=1)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `file_id`                                                               | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `upload_id`                                                             | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `part_number`                                                           | *int*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.CreateMultipartPartURLResponse](../../models/createmultipartparturlresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401, 404         | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |

## complete_multipart_upload

Complete a multipart upload

### Example Usage

```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.uploads.complete_multipart_upload(file_id="<id>", upload_id="<id>", parts=[
        {
            "part_number": 998479,
            "etag": "<value>",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `file_id`                                                               | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `upload_id`                                                             | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `parts`                                                                 | List[[models.MultipartPart](../../models/multipartpart.md)]             | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.CompleteMultipartUploadResponse](../../models/completemultipartuploadresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| models.Error     | 400              | application/json |
| models.Error     | 401, 404         | application/json |
| models.APIError  | 4XX, 5XX         | \*/\*            |