# Upload


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `type`                                                               | [models.CreateFileResponseType](../models/createfileresponsetype.md) | :heavy_check_mark:                                                   | N/A                                                                  |
| `url`                                                                | *str*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |
| `expires_at`                                                         | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_check_mark:                                                   | N/A                                                                  |
| `headers`                                                            | Dict[str, *str*]                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `multipart`                                                          | [OptionalNullable[models.Multipart]](../models/multipart.md)         | :heavy_minus_sign:                                                   | N/A                                                                  |