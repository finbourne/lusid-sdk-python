# TaxLateTransaction

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ResourceId**](ResourceId.md) |  | 
**transaction_id** | **str** | The identifier of the transaction. | 
**change_type** | **str** | What was done to the transaction. Available values: TransactionAdded, TransactionAmended, TransactionCancelled. | 
**instrument_id** | **str** | The LUSID unique identifier of the transaction&#39;s instrument. | 
**instrument_name** | **str** | The name of the transaction&#39;s instrument. | [optional] 
**transaction_type** | **str** | The type of the transaction. | 
**trade_date** | **datetime** | The trade date of the transaction. | 
**settlement_date** | **datetime** | The settlement date of the transaction. | 
**entered_at** | **datetime** | The asAt the change was made at. Absent where the records do not carry it. | [optional] 
**user_id** | **str** | The user who made the change. Absent where the records do not carry it. | [optional] 
**in_period** | **bool** | Whether the trade date is inside the tax period. A transaction dated before the period is listed as well, because it changes what the period opens with. | 
## Example

```python
from lusid.models.tax_late_transaction import TaxLateTransaction
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio: ResourceId
transaction_id: StrictStr = "example_transaction_id"
change_type: StrictStr = "example_change_type"
instrument_id: StrictStr = "example_instrument_id"
instrument_name: Optional[StrictStr] = "example_instrument_name"
transaction_type: StrictStr = "example_transaction_type"
trade_date: datetime = # Replace with your value
settlement_date: datetime = # Replace with your value
entered_at: Optional[datetime] = # Replace with your value
user_id: Optional[StrictStr] = "example_user_id"
in_period: StrictBool = # Replace with your value
in_period:StrictBool = True
tax_late_transaction_instance = TaxLateTransaction(portfolio=portfolio, transaction_id=transaction_id, change_type=change_type, instrument_id=instrument_id, instrument_name=instrument_name, transaction_type=transaction_type, trade_date=trade_date, settlement_date=settlement_date, entered_at=entered_at, user_id=user_id, in_period=in_period)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

