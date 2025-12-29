# CreateFileRequest


## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `purpose`                              | [models.Purpose](../models/purpose.md) | :heavy_check_mark:                     | N/A                                    |
| `mime_type`                            | *str*                                  | :heavy_check_mark:                     | N/A                                    |
| `size_bytes`                           | *int*                                  | :heavy_check_mark:                     | N/A                                    |
| `filename`                             | *Optional[str]*                        | :heavy_minus_sign:                     | N/A                                    |
| `checksum_sha256`                      | *Optional[str]*                        | :heavy_minus_sign:                     | Optional, recommended for integrity.   |
| `metadata`                             | Dict[str, *Any*]                       | :heavy_minus_sign:                     | N/A                                    |