# ComplianceV3PortfolioAssignmentResponse

The V3 compliance rules attached to a portfolio.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**rule_ids** | [**List[ResourceId]**](ResourceId.md) |  | [optional] 
**as_at** | **datetime** |  | [optional] 
## Example

```python
from lusid.models.compliance_v3_portfolio_assignment_response import ComplianceV3PortfolioAssignmentResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_id: Optional[ResourceId] = # Replace with your value
rule_ids: Optional[List[ResourceId]] = # Replace with your value
as_at: Optional[datetime] = # Replace with your value
compliance_v3_portfolio_assignment_response_instance = ComplianceV3PortfolioAssignmentResponse(portfolio_id=portfolio_id, rule_ids=rule_ids, as_at=as_at)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

