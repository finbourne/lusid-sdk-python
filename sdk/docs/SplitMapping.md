# SplitMapping

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transaction_classes** | **List[str]** |  | 
**bucket_set** | **str** |  | 
**components** | **Dict[str, Optional[str]]** |  | 
**total_rate_rounding** | [**SplitRateRounding**](SplitRateRounding.md) |  | [optional] 
**post_dilution_to_fund** | **bool** |  | [optional] 
**variants** | **Dict[str, Optional[str]]** |  | [optional] 
**post_rounding_to_fund** | **bool** |  | [optional] 
## Example

```python
from lusid.models.split_mapping import SplitMapping
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

transaction_classes: List[StrictStr] = # Replace with your value
bucket_set: StrictStr = "example_bucket_set"
components: Dict[str, Optional[StrictStr]]
total_rate_rounding: Optional[SplitRateRounding] = # Replace with your value
post_dilution_to_fund: Optional[StrictBool] = # Replace with your value
post_dilution_to_fund:Optional[StrictBool] = None
variants: Optional[Dict[str, Optional[StrictStr]]] = None
post_rounding_to_fund: Optional[StrictBool] = # Replace with your value
post_rounding_to_fund:Optional[StrictBool] = None
split_mapping_instance = SplitMapping(transaction_classes=transaction_classes, bucket_set=bucket_set, components=components, total_rate_rounding=total_rate_rounding, post_dilution_to_fund=post_dilution_to_fund, variants=variants, post_rounding_to_fund=post_rounding_to_fund)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

