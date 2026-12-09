# ComplianceV3ResolvedPortfolioRulesResponse

The V3 compliance rules that apply to a portfolio, each with its definition and how it came to apply.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**as_at** | **datetime** |  | [optional] 
**rules** | [**List[ComplianceV3ResolvedPortfolioRule]**](ComplianceV3ResolvedPortfolioRule.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_v3_resolved_portfolio_rules_response import ComplianceV3ResolvedPortfolioRulesResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_id: Optional[ResourceId] = # Replace with your value
as_at: Optional[datetime] = # Replace with your value
rules: Optional[List[ComplianceV3ResolvedPortfolioRule]] = None
compliance_v3_resolved_portfolio_rules_response_instance = ComplianceV3ResolvedPortfolioRulesResponse(portfolio_id=portfolio_id, as_at=as_at, rules=rules)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

