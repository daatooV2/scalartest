# Result


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `summary`                                                        | [Optional[models.Summary]](../models/summary.md)                 | :heavy_minus_sign:                                               | N/A                                                              |
| `scores`                                                         | List[[models.ModerationScore](../models/moderationscore.md)]     | :heavy_minus_sign:                                               | N/A                                                              |
| `findings`                                                       | List[[models.ModerationFinding](../models/moderationfinding.md)] | :heavy_minus_sign:                                               | N/A                                                              |
| `transcript`                                                     | List[[models.TranscriptSegment](../models/transcriptsegment.md)] | :heavy_minus_sign:                                               | N/A                                                              |
| `output_files`                                                   | List[[models.FileObject](../models/fileobject.md)]               | :heavy_minus_sign:                                               | N/A                                                              |
| `report_url`                                                     | *OptionalNullable[str]*                                          | :heavy_minus_sign:                                               | N/A                                                              |