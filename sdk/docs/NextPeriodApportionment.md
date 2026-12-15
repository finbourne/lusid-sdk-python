# NextPeriodApportionment

The latest apportionment factors recalculated against a final valuation point, for the period after it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **int** | The version of the factors. Each recalculation against the valuation point adds a version; earlier ones are kept. | 
**calculated_as_at** | **datetime** | The asAt the factors were recalculated at. | 
**nodes** | [**List[NextPeriodApportionmentNode]**](NextPeriodApportionmentNode.md) | The factors for the fund, and for each allocation group the fund apportions within. | 
## Example

```python
from lusid.models.next_period_apportionment import NextPeriodApportionment
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

version: StrictInt = # Replace with your value
version: StrictInt = 42
calculated_as_at: datetime = # Replace with your value
nodes: List[NextPeriodApportionmentNode] = # Replace with your value
next_period_apportionment_instance = NextPeriodApportionment(version=version, calculated_as_at=calculated_as_at, nodes=nodes)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

