# QuoteMetadataFilter

Restricts a market data rule to quotes whose metadata field holds a required value.  The rule reads the latest quote in its quote interval as usual. When that quote does not pass the filter,  the rule has found no quote and the next rule is tried.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **str** | The name of a metadata field declared in the Quote market data field configuration.  The name is matched exactly, including case. | 
**operator** | **str** | How the quote&#39;s value for the field is compared: &#39;eq&#39; requires it to equal Value, and &#39;in&#39; requires it  to equal one of Values. A quote with no value for the field does not match. | 
**value** | **str** | The required value when Operator is &#39;eq&#39;. Compared exactly, including case. Not given when Operator is &#39;in&#39;. | [optional] 
**values** | **List[str]** | The accepted values when Operator is &#39;in&#39;, at most 20. Compared exactly, including case. Not given when Operator is &#39;eq&#39;. | [optional] 
## Example

```python
from lusid.models.quote_metadata_filter import QuoteMetadataFilter
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

field: StrictStr = "example_field"
operator: StrictStr = "example_operator"
value: Optional[StrictStr] = "example_value"
values: Optional[List[StrictStr]] = # Replace with your value
quote_metadata_filter_instance = QuoteMetadataFilter(field=field, operator=operator, value=value, values=values)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

