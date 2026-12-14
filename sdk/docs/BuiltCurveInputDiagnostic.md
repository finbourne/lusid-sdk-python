# BuiltCurveInputDiagnostic

How well a built curve reproduces one of the instruments it was built from.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | **str** | The input instrument, by type and maturity. | [optional] 
**maturity** | **datetime** | The maturity of the input instrument. | [optional] 
**quote** | **float** | The quote given for the instrument. | [optional] 
**built_value** | **float** | The value the built curve gives the instrument, on the same terms as the quote. | [optional] 
**difference** | **float** | The built value less the quote. | [optional] 
## Example

```python
from lusid.models.built_curve_input_diagnostic import BuiltCurveInputDiagnostic
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

input: Optional[StrictStr] = "example_input"
maturity: Optional[datetime] = # Replace with your value
quote: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
built_value: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
difference: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
built_curve_input_diagnostic_instance = BuiltCurveInputDiagnostic(input=input, maturity=maturity, quote=quote, built_value=built_value, difference=difference)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

