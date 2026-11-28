# UpsertComplianceRuleGroupV3Request

A request to create or update a standalone V3 compliance rule group.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
## Example

```python
from lusid.models.upsert_compliance_rule_group_v3_request import UpsertComplianceRuleGroupV3Request
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: ResourceId
name: Optional[StrictStr] = "example_name"
description: Optional[StrictStr] = "example_description"
upsert_compliance_rule_group_v3_request_instance = UpsertComplianceRuleGroupV3Request(id=id, name=name, description=description)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

