# TaxTakeOnCheckResponse

One check of a take-on reconciliation with the records behind each of its sides.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_id** | **str** | The identifier of the check, stable across reads of the same take-on. Pass it to GetTaxTakeOnReconciliationCheck to see the records behind the row. | [optional] 
**check_code** | **str** | The kind of check: HoldingPosition, NominalRollForward, PoolUnits, PoolRecordUnits, PoolRecordCost, PoolRecordIndexedCost, PoolRecordIndexedTo, Holding1982OriginalCost, Holding1982MarketValue, AdditionCost or AdditionIndexation. BroughtForwardVintage, BroughtForwardLosses and LoanRelationshipCarryingValue are reserved for checks against the prior return and are not produced yet. | [optional] 
**level** | **str** | What the row compares: Holding, Pool, PoolRecord or Addition. Fund is reserved for a figure of the fund as a whole and is not produced yet. | [optional] 
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**instrument_id** | **str** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] 
**pool_role** | **str** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] 
**record_id** | **str** | The identifier of the record within the holding, for example the date of a 1982 holding addition. Absent when the row covers the whole holding or pool record. | [optional] 
**compared_at** | **datetime** | The effective datetime the two sides are compared at: the datetime the take-on was loaded at, or the take-on date for a check that rolls the loaded position forward. | [optional] 
**expected** | **float** | The figure from the take-on as loaded. A cost or an indexed cost is the sum of the loaded lots with each lot rounded to the base currency of its portfolio as the take-on booked it. Absent on a check that compares dates. | [optional] 
**actual** | **float** | The figure LUSID holds. Absent on a check that compares dates. | [optional] 
**difference** | **float** | Actual less expected. Absent on a check that compares dates. | [optional] 
**tolerance** | **float** | The largest absolute difference that still passes: zero for units, 0.005 for amounts so that they agree to the penny. | [optional] 
**expected_date** | **datetime** | The date from the take-on as loaded, on a check that compares dates. | [optional] 
**actual_date** | **datetime** | The date LUSID holds, on a check that compares dates. | [optional] 
**status** | **str** | Pass, Fail or NotApplicable. | [optional] 
**message** | **str** | A description of what was compared and, on a failing check, of the break. | [optional] 
**expected_records** | [**List[TaxTakeOnCheckRecordRow]**](TaxTakeOnCheckRecordRow.md) | The records of the take-on as loaded that make up the expected figure. | [optional] 
**actual_records** | [**List[TaxTakeOnCheckRecordRow]**](TaxTakeOnCheckRecordRow.md) | The LUSID records that make up the actual figure. | [optional] 
## Example

```python
from lusid.models.tax_take_on_check_response import TaxTakeOnCheckResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

check_id: Optional[StrictStr] = "example_check_id"
check_code: Optional[StrictStr] = "example_check_code"
level: Optional[StrictStr] = "example_level"
fund_id: Optional[ResourceId] = # Replace with your value
portfolio_id: Optional[ResourceId] = # Replace with your value
instrument_id: Optional[StrictStr] = "example_instrument_id"
pool_role: Optional[StrictStr] = "example_pool_role"
record_id: Optional[StrictStr] = "example_record_id"
compared_at: Optional[datetime] = # Replace with your value
expected: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
actual: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
difference: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
tolerance: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
expected_date: Optional[datetime] = # Replace with your value
actual_date: Optional[datetime] = # Replace with your value
status: Optional[StrictStr] = "example_status"
message: Optional[StrictStr] = "example_message"
expected_records: Optional[List[TaxTakeOnCheckRecordRow]] = # Replace with your value
actual_records: Optional[List[TaxTakeOnCheckRecordRow]] = # Replace with your value
tax_take_on_check_response_instance = TaxTakeOnCheckResponse(check_id=check_id, check_code=check_code, level=level, fund_id=fund_id, portfolio_id=portfolio_id, instrument_id=instrument_id, pool_role=pool_role, record_id=record_id, compared_at=compared_at, expected=expected, actual=actual, difference=difference, tolerance=tolerance, expected_date=expected_date, actual_date=actual_date, status=status, message=message, expected_records=expected_records, actual_records=actual_records)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

