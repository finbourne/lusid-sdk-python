# TaxTakeOnCheckRecordRow

One record behind a side of a take-on reconciliation check.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **str** | Expected for a record of the take-on as loaded, Actual for a LUSID record. | [optional] 
**record_type** | **str** | The kind of record: LoadedTaxLot, LoadedAddition, Transaction, TaxLot, Addition or Holding. | [optional] 
**record_id** | **str** | The identifier of the record: a loaded lot or addition, a transaction id or a tax lot id. | [optional] 
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**instrument_id** | **str** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] 
**pool_role** | **str** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] 
**var_date** | **datetime** | The date of the record: the purchase date of a lot, the date of an addition or the date of a transaction. | [optional] 
**units** | **float** | The units of the record, where it carries units. | [optional] 
**amount** | **float** | The amount of the record in the figure the check compares, where it carries one. | [optional] 
## Example

```python
from lusid.models.tax_take_on_check_record_row import TaxTakeOnCheckRecordRow
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

side: Optional[StrictStr] = "example_side"
record_type: Optional[StrictStr] = "example_record_type"
record_id: Optional[StrictStr] = "example_record_id"
fund_id: Optional[ResourceId] = # Replace with your value
portfolio_id: Optional[ResourceId] = # Replace with your value
instrument_id: Optional[StrictStr] = "example_instrument_id"
pool_role: Optional[StrictStr] = "example_pool_role"
var_date: Optional[datetime] = # Replace with your value
units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
tax_take_on_check_record_row_instance = TaxTakeOnCheckRecordRow(side=side, record_type=record_type, record_id=record_id, fund_id=fund_id, portfolio_id=portfolio_id, instrument_id=instrument_id, pool_role=pool_role, var_date=var_date, units=units, amount=amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

