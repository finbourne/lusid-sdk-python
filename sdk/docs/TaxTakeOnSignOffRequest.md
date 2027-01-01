# TaxTakeOnSignOffRequest

A request to sign off a chargeable gains take-on: the take-on date and the asAt of the reconciliation that was read.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_at** | **datetime** | The take-on date to sign off. | 
**as_at** | **datetime** | The asAt of the reconciliation that was read and is being signed off, as returned by GetTaxTakeOnReconciliation. | 
## Example

```python
from lusid.models.tax_take_on_sign_off_request import TaxTakeOnSignOffRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

effective_at: datetime = # Replace with your value
as_at: datetime = # Replace with your value
tax_take_on_sign_off_request_instance = TaxTakeOnSignOffRequest(effective_at=effective_at, as_at=as_at)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

