# NextPeriodApportionmentMember

One share class's factor, with the opening NAV and dealing it comes from where its method splits by them.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**share_class_short_code** | **str** | The short code of the share class. | 
**opening_nav** | **float** | The share class&#39;s NAV at the valuation point, which opens the next period. Absent where the method does not split by it. | [optional] 
**dealing** | **float** | The share class&#39;s net dealing booked in the next period when the factors were recalculated: subscriptions, redemptions, switches and distribution reinvestments. Absent where the method does not split by it. | [optional] 
**base_value** | **float** | The value the factor is the share class&#39;s part of: for prior NAV plus dealing, the opening NAV plus the dealing. Absent for a method that sets the factor directly. | [optional] 
**factor** | **float** | The share class&#39;s part of the next period&#39;s income for withholding tax. | 
## Example

```python
from lusid.models.next_period_apportionment_member import NextPeriodApportionmentMember
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

share_class_short_code: StrictStr = "example_share_class_short_code"
opening_nav: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
dealing: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
base_value: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
factor: Union[StrictFloat, StrictInt] = # Replace with your value
next_period_apportionment_member_instance = NextPeriodApportionmentMember(share_class_short_code=share_class_short_code, opening_nav=opening_nav, dealing=dealing, base_value=base_value, factor=factor)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

