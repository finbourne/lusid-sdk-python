# TaxChangeField

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the figure, for example Units, Cost, IndexedCost, ChargeableGain, Amount, ProvisionAmount, Status or Leaf. | 
**before** | **float** | The figure at fromAsAt, where it is a number. Absent when the item was not known at fromAsAt. | [optional] 
**after** | **float** | The figure at toAsAt, where it is a number. Absent when the item was not known at toAsAt. | [optional] 
**before_text** | **str** | The figure at fromAsAt, where it is not a number. Absent when the item was not known at fromAsAt. | [optional] 
**after_text** | **str** | The figure at toAsAt, where it is not a number. Absent when the item was not known at toAsAt. | [optional] 
**changed** | **bool** | Whether the figure differs between the two as-at times. | 
## Example

```python
from lusid.models.tax_change_field import TaxChangeField
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

name: StrictStr = "example_name"
before: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
after: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
before_text: Optional[StrictStr] = "example_before_text"
after_text: Optional[StrictStr] = "example_after_text"
changed: StrictBool = # Replace with your value
changed:StrictBool = True
tax_change_field_instance = TaxChangeField(name=name, before=before, after=after, before_text=before_text, after_text=after_text, changed=changed)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

