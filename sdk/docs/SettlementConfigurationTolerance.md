# SettlementConfigurationTolerance

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**absolute_amount** | **float** | The largest difference tolerated, as an amount in the settlement currency. Must not be negative. | [optional] 
**percentage** | **float** | The largest difference tolerated, as a fraction of the amount due, so that 0.0001 is 0.01%. Must be between 0 and 1. | [optional] 
**difference_movement_name** | **str** | The movement name on the journal entry line that books a difference within the tolerance. Required if either the absolute amount or the percentage is greater than zero. | [optional] 
## Example

```python
from lusid.models.settlement_configuration_tolerance import SettlementConfigurationTolerance
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

absolute_amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
percentage: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
difference_movement_name: Optional[StrictStr] = "example_difference_movement_name"
settlement_configuration_tolerance_instance = SettlementConfigurationTolerance(absolute_amount=absolute_amount, percentage=percentage, difference_movement_name=difference_movement_name)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

