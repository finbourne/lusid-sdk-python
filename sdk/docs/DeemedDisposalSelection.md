# DeemedDisposalSelection

A deemed disposal definition a Valuation Point applies, and how its deemed disposals are kept once the Valuation Point is final.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** | The scope of the deemed disposal definition. | 
**code** | **str** | The code of the deemed disposal definition. | 
**mode** | **str** | Defaults to &#39;Recalculate&#39;. How the deemed disposals of this definition are kept once the Valuation Point is final. &#39;Recalculate&#39; works them out again on every read, so a later correction reverses them and trues them up. &#39;Fixed&#39; keeps them as they were booked when the Valuation Point was made final. Available values: Recalculate, Fixed. | [optional] 
## Example

```python
from lusid.models.deemed_disposal_selection import DeemedDisposalSelection
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

scope: StrictStr = "example_scope"
code: StrictStr = "example_code"
mode: Optional[StrictStr] = "example_mode"
deemed_disposal_selection_instance = DeemedDisposalSelection(scope=scope, code=code, mode=mode)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

