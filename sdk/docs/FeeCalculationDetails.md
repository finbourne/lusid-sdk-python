# FeeCalculationDetails

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holdings** | [**List[FeeHoldingContribution]**](FeeHoldingContribution.md) | The holdings the calculation base selected, with what each contributed to it. Empty when nothing matched. | 
**warnings** | **List[str]** | Warnings raised while resolving the calculation base, such as a filter that matched no holdings or an instrument with no notional exposure, each of which resolved to zero rather than failing. | 
## Example

```python
from lusid.models.fee_calculation_details import FeeCalculationDetails
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

holdings: List[FeeHoldingContribution] = # Replace with your value
warnings: List[StrictStr] = # Replace with your value
fee_calculation_details_instance = FeeCalculationDetails(holdings=holdings, warnings=warnings)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

