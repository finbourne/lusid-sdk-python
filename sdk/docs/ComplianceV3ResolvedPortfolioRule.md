# ComplianceV3ResolvedPortfolioRule

A V3 compliance rule that applies to a portfolio, and how it came to apply.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule** | [**ComplianceRuleV3Response**](ComplianceRuleV3Response.md) |  | [optional] 
**source** | **str** | Available values: Direct. | [optional] 
## Example

```python
from lusid.models.compliance_v3_resolved_portfolio_rule import ComplianceV3ResolvedPortfolioRule
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

rule: Optional[ComplianceRuleV3Response] = None
source: Optional[StrictStr] = "example_source"
compliance_v3_resolved_portfolio_rule_instance = ComplianceV3ResolvedPortfolioRule(rule=rule, source=source)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

