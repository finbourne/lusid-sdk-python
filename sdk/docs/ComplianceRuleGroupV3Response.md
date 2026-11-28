# ComplianceRuleGroupV3Response

A standalone V3 compliance rule group as returned by the API: its identity, name, description and version.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_rule_group_v3_response import ComplianceRuleGroupV3Response
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: Optional[ResourceId] = None
name: Optional[StrictStr] = "example_name"
description: Optional[StrictStr] = "example_description"
version: Optional[Version] = None
links: Optional[List[Link]] = None
compliance_rule_group_v3_response_instance = ComplianceRuleGroupV3Response(id=id, name=name, description=description, version=version, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

