# TaxReturnPriorPeriodLine

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period_id** | **str** | The label of the earlier period the line is for. | [optional] 
**line_a** | **float** | Line A of the earlier period as its records now give it, less line A as filed, less any part an earlier return already carried. | [optional] 
**line_d** | **float** | The deemed-disposal instalments of the earlier period as its records now give them, less those filed, less any part an earlier return already carried. | [optional] 
**line_lr** | **float** | Line LR of the earlier period as its records now give it, less line LR as filed, less any part an earlier return already carried. | [optional] 
**total** | **float** | The sum of the line A, line D and line LR differences for the earlier period. | [optional] 
## Example

```python
from lusid.models.tax_return_prior_period_line import TaxReturnPriorPeriodLine
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

period_id: Optional[StrictStr] = "example_period_id"
line_a: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
line_d: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
line_lr: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
total: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
tax_return_prior_period_line_instance = TaxReturnPriorPeriodLine(period_id=period_id, line_a=line_a, line_d=line_d, line_lr=line_lr, total=total)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

