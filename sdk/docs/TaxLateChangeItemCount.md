# TaxLateChangeItemCount

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **str** | The level of the tax records. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification. | 
**added** | **int** | The number of items at this level known only as the records stand. | 
**removed** | **int** | The number of items at this level known only when the return was finalised. | 
**changed** | **int** | The number of items at this level whose figures differ. | 
## Example

```python
from lusid.models.tax_late_change_item_count import TaxLateChangeItemCount
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

level: StrictStr = "example_level"
added: StrictInt = # Replace with your value
added: StrictInt = 42
removed: StrictInt = # Replace with your value
removed: StrictInt = 42
changed: StrictInt = # Replace with your value
changed: StrictInt = 42
tax_late_change_item_count_instance = TaxLateChangeItemCount(level=level, added=added, removed=removed, changed=changed)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

