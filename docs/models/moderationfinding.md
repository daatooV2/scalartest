# ModerationFinding


## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `type`                                                       | [models.Type](../models/type.md)                             | :heavy_check_mark:                                           | N/A                                                          |
| `message`                                                    | *str*                                                        | :heavy_check_mark:                                           | N/A                                                          |
| `confidence`                                                 | *OptionalNullable[float]*                                    | :heavy_minus_sign:                                           | N/A                                                          |
| `timestamp`                                                  | [OptionalNullable[models.Timestamp]](../models/timestamp.md) | :heavy_minus_sign:                                           | N/A                                                          |
| `region`                                                     | [OptionalNullable[models.Region]](../models/region.md)       | :heavy_minus_sign:                                           | N/A                                                          |
| `text_span`                                                  | [OptionalNullable[models.TextSpan]](../models/textspan.md)   | :heavy_minus_sign:                                           | N/A                                                          |
| `labels`                                                     | List[*str*]                                                  | :heavy_minus_sign:                                           | N/A                                                          |