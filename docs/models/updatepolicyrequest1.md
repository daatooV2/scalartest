# UpdatePolicyRequest1


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `policy_id`                                                             | *str*                                                                   | :heavy_check_mark:                                                      | N/A                                                                     |
| `idempotency_key`                                                       | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | Provide a unique key to make POST requests idempotent (safe to retry).<br/> |
| `update_policy_request`                                                 | [models.UpdatePolicyRequest](../models/updatepolicyrequest.md)          | :heavy_check_mark:                                                      | N/A                                                                     |