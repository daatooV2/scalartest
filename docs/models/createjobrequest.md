# CreateJobRequest


## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `type`                                             | [models.JobType](../models/jobtype.md)             | :heavy_check_mark:                                 | N/A                                                |
| `policy_id`                                        | *OptionalNullable[str]*                            | :heavy_minus_sign:                                 | If omitted, server default policy is used.         |
| `priority`                                         | [Optional[models.Priority]](../models/priority.md) | :heavy_minus_sign:                                 | N/A                                                |
| `webhook_id`                                       | *OptionalNullable[str]*                            | :heavy_minus_sign:                                 | Notify this webhook on job completion.             |
| `input`                                            | Dict[str, *Any*]                                   | :heavy_minus_sign:                                 | Job-specific input. See examples.                  |