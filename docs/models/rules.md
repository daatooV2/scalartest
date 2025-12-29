# Rules


## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `categories`                                       | List[[models.Categories](../models/categories.md)] | :heavy_check_mark:                                 | N/A                                                |
| `thresholds`                                       | Dict[str, *float*]                                 | :heavy_check_mark:                                 | Category -> score threshold.                       |
| `actions`                                          | [models.Actions](../models/actions.md)             | :heavy_check_mark:                                 | N/A                                                |