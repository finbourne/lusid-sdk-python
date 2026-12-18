# TaxTakeOnLoadedRecord

One record of a chargeable gains take-on as it was loaded: a tax lot, or an addition to a 1982 holding.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**record_id** | **str** | The identifier of the loaded record, unique within a response. | [optional] 
**record_type** | **str** | LoadedTaxLot for a tax lot of the take-on, LoadedAddition for an addition to a 1982 holding. | [optional] 
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**instrument_id** | **str** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] 
**pool_role** | **str** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] 
**loaded_effective_at** | **datetime** | The effective datetime the record was loaded at. | [optional] 
**loaded_as_at** | **datetime** | The asAt the record was loaded at. | [optional] 
**var_date** | **datetime** | The purchase date of a loaded lot, or the date of an addition. | [optional] 
**units** | **float** | The units of a loaded lot. Absent on an addition. | [optional] 
**cost** | **float** | The cost of a loaded lot in the portfolio&#39;s base currency, or the cost of an addition. | [optional] 
**indexation** | **float** | The indexation allowance loaded with the record. Absent when none was loaded. | [optional] 
**indexed_to** | **datetime** | The date the loaded indexation runs to. Absent when none was loaded. | [optional] 
**original_cost** | **float** | The original cost of a 1982 or 1965 holding. Absent when none was loaded. | [optional] 
**market_value1982** | **float** | The 31 March 1982 market value of a 1982 or 1965 holding. Absent when none was loaded. | [optional] 
**rebasing_election** | **bool** | Whether a rebasing election was loaded with the record. Absent when none was loaded. | [optional] 
**paid_cost** | **float** | The cost paid for an addition, where it differs from its cost. Absent when none was loaded. | [optional] 
## Example

```python
from lusid.models.tax_take_on_loaded_record import TaxTakeOnLoadedRecord
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

record_id: Optional[StrictStr] = "example_record_id"
record_type: Optional[StrictStr] = "example_record_type"
fund_id: Optional[ResourceId] = # Replace with your value
portfolio_id: Optional[ResourceId] = # Replace with your value
instrument_id: Optional[StrictStr] = "example_instrument_id"
pool_role: Optional[StrictStr] = "example_pool_role"
loaded_effective_at: Optional[datetime] = # Replace with your value
loaded_as_at: Optional[datetime] = # Replace with your value
var_date: Optional[datetime] = # Replace with your value
units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
cost: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
indexation: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
indexed_to: Optional[datetime] = # Replace with your value
original_cost: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
market_value1982: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
rebasing_election: Optional[StrictBool] = # Replace with your value
rebasing_election:Optional[StrictBool] = None
paid_cost: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
tax_take_on_loaded_record_instance = TaxTakeOnLoadedRecord(record_id=record_id, record_type=record_type, fund_id=fund_id, portfolio_id=portfolio_id, instrument_id=instrument_id, pool_role=pool_role, loaded_effective_at=loaded_effective_at, loaded_as_at=loaded_as_at, var_date=var_date, units=units, cost=cost, indexation=indexation, indexed_to=indexed_to, original_cost=original_cost, market_value1982=market_value1982, rebasing_election=rebasing_election, paid_cost=paid_cost)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

