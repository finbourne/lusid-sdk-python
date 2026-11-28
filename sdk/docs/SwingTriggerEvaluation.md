# SwingTriggerEvaluation

How a Market swing trigger was evaluated at a valuation point.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fired** | **bool** | Whether the net cashflow was in the trigger&#39;s direction and above its threshold. | 
**threshold** | **float** | The trigger&#39;s threshold. | 
**metric** | **str** | What the threshold measured: NetCashflowAbsolute, NetCashflowPctOfNav or DilutionOfNav. | 
**measure** | **float** | For a DilutionOfNav trigger in the net cashflow&#39;s direction, the dilution of NAV measured, as a percentage of the previous valuation point&#39;s NAV. Absent when it could not be measured, for a trigger against the flow&#39;s direction, and for the other metrics, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav. | [optional] 
## Example

```python
from lusid.models.swing_trigger_evaluation import SwingTriggerEvaluation
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fired: StrictBool = # Replace with your value
fired:StrictBool = True
threshold: Union[StrictFloat, StrictInt] = # Replace with your value
metric: StrictStr = "example_metric"
measure: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
swing_trigger_evaluation_instance = SwingTriggerEvaluation(fired=fired, threshold=threshold, metric=metric, measure=measure)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

