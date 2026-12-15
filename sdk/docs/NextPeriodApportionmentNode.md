# NextPeriodApportionmentNode

The factors for the fund, or for one allocation group within it, under its apportionment method.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allocation_group_code** | **str** | The allocation group the factors split within. Absent for the fund&#39;s own factors. | [optional] 
**apportionment_method** | **str** | The property key of the apportionment method the factors were calculated by. The fund&#39;s own factors are always prior NAV plus dealing. | 
**members** | [**List[NextPeriodApportionmentMember]**](NextPeriodApportionmentMember.md) | Each share class&#39;s factor, with the opening NAV and dealing it comes from where the method splits by them. | 
## Example

```python
from lusid.models.next_period_apportionment_node import NextPeriodApportionmentNode
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

allocation_group_code: Optional[StrictStr] = "example_allocation_group_code"
apportionment_method: StrictStr = "example_apportionment_method"
members: List[NextPeriodApportionmentMember] = # Replace with your value
next_period_apportionment_node_instance = NextPeriodApportionmentNode(allocation_group_code=allocation_group_code, apportionment_method=apportionment_method, members=members)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

