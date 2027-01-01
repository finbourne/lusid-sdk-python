# TaxTakeOnSignOffDetails

The sign-off of a chargeable gains take-on: who signed it off, when, and the reconciliation they signed.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signed_off_by** | **str** | The identifier of the user who signed the take-on off. | [optional] 
**signed_off_at** | **datetime** | The datetime the take-on was signed off. | [optional] 
**take_on_date** | **datetime** | The take-on date that was signed off. While the sign-off is in force, no set holdings, adjust holdings or cancellation of either dated on or before it is accepted on a locked portfolio. | [optional] 
**reconciliation_as_at** | **datetime** | The asAt of the reconciliation that was signed off. | [optional] 
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 
**locked_funds** | [**List[ResourceId]**](ResourceId.md) | The scope and code of each fund whose portfolios the sign-off locks: the fund itself and, for a company, each member fund within its return. Every portfolio of each fund is locked, the fund&#39;s own portfolios as well as those its tax figures are read from. | [optional] 
## Example

```python
from lusid.models.tax_take_on_sign_off_details import TaxTakeOnSignOffDetails
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

signed_off_by: Optional[StrictStr] = "example_signed_off_by"
signed_off_at: Optional[datetime] = # Replace with your value
take_on_date: Optional[datetime] = # Replace with your value
reconciliation_as_at: Optional[datetime] = # Replace with your value
summary: Optional[TaxTakeOnCheckSummary] = None
locked_funds: Optional[List[ResourceId]] = # Replace with your value
tax_take_on_sign_off_details_instance = TaxTakeOnSignOffDetails(signed_off_by=signed_off_by, signed_off_at=signed_off_at, take_on_date=take_on_date, reconciliation_as_at=reconciliation_as_at, summary=summary, locked_funds=locked_funds)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

