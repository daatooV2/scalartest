# PolicyRules


## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `categories`                                                   | List[[models.PolicyCategories](../models/policycategories.md)] | :heavy_check_mark:                                             | N/A                                                            |
| `thresholds`                                                   | Dict[str, *float*]                                             | :heavy_check_mark:                                             | Category -> score threshold.                                   |
| `actions`                                                      | [models.PolicyActions](../models/policyactions.md)             | :heavy_check_mark:                                             | N/A                                                            |