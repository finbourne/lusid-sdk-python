# SetComplianceV3PortfolioAssignmentRequest

The V3 compliance rules to attach to a portfolio, replacing those attached to it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | [**List[ResourceId]**](ResourceId.md) |  | 
## Example

```python
from lusid.models.set_compliance_v3_portfolio_assignment_request import SetComplianceV3PortfolioAssignmentRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

rule_ids: List[ResourceId] = # Replace with your value
set_compliance_v3_portfolio_assignment_request_instance = SetComplianceV3PortfolioAssignmentRequest(rule_ids=rule_ids)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

