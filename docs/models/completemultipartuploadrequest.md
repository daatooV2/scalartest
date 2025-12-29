# CompleteMultipartUploadRequest


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `file_id`                                                               | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `upload_complete_request`                                               | [models.UploadCompleteRequest](../models/uploadcompleterequest.md)      | :heavy_check_mark:                                                      | N/A                                                                     |