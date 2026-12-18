# TaxTakeOnReconciliationResponse

The reconciliation of a chargeable gains take-on: what LUSID holds against the take-on as loaded, one row for each check.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**effective_at** | **datetime** | The take-on date the reconciliation was read at. | [optional] 
**as_at** | **datetime** | The asAt the reconciliation was read at. | [optional] 
**is_company** | **bool** | True when the Fund is a company, so the checks cover each of its member funds within the return. | [optional] 
**summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 
**checks** | [**List[TaxTakeOnCheckRow]**](TaxTakeOnCheckRow.md) | The checks, one row for each item compared. | [optional] 
## Example

```python
from lusid.models.tax_take_on_reconciliation_response import TaxTakeOnReconciliationResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund_id: Optional[ResourceId] = # Replace with your value
effective_at: Optional[datetime] = # Replace with your value
as_at: Optional[datetime] = # Replace with your value
is_company: Optional[StrictBool] = # Replace with your value
is_company:Optional[StrictBool] = None
summary: Optional[TaxTakeOnCheckSummary] = None
checks: Optional[List[TaxTakeOnCheckRow]] = # Replace with your value
tax_take_on_reconciliation_response_instance = TaxTakeOnReconciliationResponse(fund_id=fund_id, effective_at=effective_at, as_at=as_at, is_company=is_company, summary=summary, checks=checks)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

