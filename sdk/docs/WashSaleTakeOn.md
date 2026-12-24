# WashSaleTakeOn

What a tax-lot taken on by a portfolio elected into the UsWashSales loss deferral regime already carries under  the US wash sale rule: the disallowed losses sitting in its shares and the date their holding period runs from
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adjustment** | **float** |  | 
**holding_start_date** | **datetime** |  | [optional] 
## Example

```python
from lusid.models.wash_sale_take_on import WashSaleTakeOn
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

adjustment: Union[StrictFloat, StrictInt]
holding_start_date: Optional[datetime] = # Replace with your value
wash_sale_take_on_instance = WashSaleTakeOn(adjustment=adjustment, holding_start_date=holding_start_date)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

