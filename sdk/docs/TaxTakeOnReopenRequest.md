# TaxTakeOnReopenRequest

A request to reopen a signed-off chargeable gains take-on.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | The reason for reopening the take-on. It is kept on the take-on&#39;s history. | 
## Example

```python
from lusid.models.tax_take_on_reopen_request import TaxTakeOnReopenRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

reason: StrictStr = "example_reason"
tax_take_on_reopen_request_instance = TaxTakeOnReopenRequest(reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

