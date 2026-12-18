# TransactionSettlementBucket

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**settlement_category** | **str** | A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | 
**lusid_instrument_id** | **str** | The LusidInstrumentId of the instrument being settled. | 
**instrument_scope** | **str** | The Scope of the instrument being settled. | 
**contractual_settlement_date** | **datetime** | The contractual settlement date. Used to match the instruction to the correct settlement bucket. | [optional] 
**contracted_units** | **float** | The contracted units. | [optional] 
**settled_units** | **float** | The settled units. | [optional] 
**unsettled_units** | **float** | The unsettled units. | [optional] 
**overdue_units** | **float** | The overdue units. | [optional] 
**configured_settlement** | **str** | The effective method of settlement for the settlement bucket. This reflects any transaction-level settlement method overrides, falling back to the portfolio&#39;s SettlementConfiguration if no override applies. Available values: Automatic, Instructed, NotApplicable. | [optional] 
**status** | **str** | The Status of the settlement bucket - &#39;Settled&#39;, &#39;Part Settled&#39; or &#39;Unsettled&#39;. Available values: Unsettled, PartSettled, Settled, None. | 
**settlement_instructions** | [**List[TransactionSettlementInstruction]**](TransactionSettlementInstruction.md) | The settlement instructions received for this settlement bucket. | [optional] 
**movements** | [**List[TransactionSettlementMovement]**](TransactionSettlementMovement.md) | The movements for the settlement bucket. | [optional] 
**custodian_account_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tolerance_difference_units** | **float** | Where an instruction within the portfolio&#39;s settlement tolerance closed the bucket, the cash that moved less the amount owed: negative for a shortfall on a receivable, positive for a shortfall on a payable. Otherwise zero. | [optional] 
**tolerance_in_force** | [**SettlementToleranceInForce**](SettlementToleranceInForce.md) |  | [optional] 
## Example

```python
from lusid.models.transaction_settlement_bucket import TransactionSettlementBucket
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

settlement_category: StrictStr = "example_settlement_category"
lusid_instrument_id: StrictStr = "example_lusid_instrument_id"
instrument_scope: StrictStr = "example_instrument_scope"
contractual_settlement_date: Optional[datetime] = # Replace with your value
contracted_units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
settled_units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
unsettled_units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
overdue_units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
configured_settlement: Optional[StrictStr] = "example_configured_settlement"
status: StrictStr = "example_status"
settlement_instructions: Optional[List[TransactionSettlementInstruction]] = # Replace with your value
movements: Optional[List[TransactionSettlementMovement]] = # Replace with your value
custodian_account_id: Optional[ResourceId] = # Replace with your value
tolerance_difference_units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
tolerance_in_force: Optional[SettlementToleranceInForce] = # Replace with your value
transaction_settlement_bucket_instance = TransactionSettlementBucket(settlement_category=settlement_category, lusid_instrument_id=lusid_instrument_id, instrument_scope=instrument_scope, contractual_settlement_date=contractual_settlement_date, contracted_units=contracted_units, settled_units=settled_units, unsettled_units=unsettled_units, overdue_units=overdue_units, configured_settlement=configured_settlement, status=status, settlement_instructions=settlement_instructions, movements=movements, custodian_account_id=custodian_account_id, tolerance_difference_units=tolerance_difference_units, tolerance_in_force=tolerance_in_force)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

