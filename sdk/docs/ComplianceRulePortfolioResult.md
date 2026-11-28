# ComplianceRulePortfolioResult

A rule's result for one portfolio it was assigned to.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ComplianceRuleResultPortfolioDetail**](ComplianceRuleResultPortfolioDetail.md) |  | 
**status** | **str** |  | 
**group_counts** | [**ComplianceBreakdownGroupCounts**](ComplianceBreakdownGroupCounts.md) |  | 
**group_ids** | **List[int]** |  | 
## Example

```python
from lusid.models.compliance_rule_portfolio_result import ComplianceRulePortfolioResult
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio: ComplianceRuleResultPortfolioDetail
status: StrictStr = "example_status"
group_counts: ComplianceBreakdownGroupCounts = # Replace with your value
group_ids: List[StrictInt] = # Replace with your value
compliance_rule_portfolio_result_instance = ComplianceRulePortfolioResult(portfolio=portfolio, status=status, group_counts=group_counts, group_ids=group_ids)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

