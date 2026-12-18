# TaxLateChangeCorrections

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_from** | **datetime** | The start of the tax period, which the ledger was read from. | 
**to** | **datetime** | The datetime the ledger was read to: the time of the request. | 
**reversal_total** | **float** | The capital gain or loss the reversal lines take out of the ledger: the sum of the reversal lines in the realised and unrealised gain and loss buckets, with a gain positive. | 
**true_up_total** | **float** | The capital gain or loss the true-up lines put into the ledger, with a gain positive. | 
**net_total** | **float** | The sum of reversalTotal and trueUpTotal. | 
**line_count** | **int** | The number of correction rows, however many are listed. | 
**lines** | [**List[TaxLateChangeCorrectionLine]**](TaxLateChangeCorrectionLine.md) | The correction lines summed to one row for each transaction, action and economic bucket, ordered by those. At most 500 are listed. | 
## Example

```python
from lusid.models.tax_late_change_corrections import TaxLateChangeCorrections
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

var_from: datetime = # Replace with your value
to: datetime = # Replace with your value
reversal_total: Union[StrictFloat, StrictInt] = # Replace with your value
true_up_total: Union[StrictFloat, StrictInt] = # Replace with your value
net_total: Union[StrictFloat, StrictInt] = # Replace with your value
line_count: StrictInt = # Replace with your value
line_count: StrictInt = 42
lines: List[TaxLateChangeCorrectionLine] = # Replace with your value
tax_late_change_corrections_instance = TaxLateChangeCorrections(var_from=var_from, to=to, reversal_total=reversal_total, true_up_total=true_up_total, net_total=net_total, line_count=line_count, lines=lines)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

