# ComplianceRunV3PortfolioOutcome

The outcome of a saved compliance run's result for one portfolio.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**outcome** | **str** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_portfolio_outcome import ComplianceRunV3PortfolioOutcome
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_id: Optional[ResourceId] = # Replace with your value
outcome: Optional[StrictStr] = "example_outcome"
compliance_run_v3_portfolio_outcome_instance = ComplianceRunV3PortfolioOutcome(portfolio_id=portfolio_id, outcome=outcome)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

