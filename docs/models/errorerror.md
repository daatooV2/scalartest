# ErrorError


## Fields

| Field                                    | Type                                     | Required                                 | Description                              | Example                                  |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| `code`                                   | *str*                                    | :heavy_check_mark:                       | N/A                                      | BAD_REQUEST                              |
| `message`                                | *str*                                    | :heavy_check_mark:                       | N/A                                      | Invalid request payload                  |
| `details`                                | Dict[str, *Any*]                         | :heavy_minus_sign:                       | N/A                                      |                                          |
| `request_id`                             | *Optional[str]*                          | :heavy_minus_sign:                       | Server-generated request id for support. |                                          |