# SettlementInstructionRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**settlement_instruction_id** | **str** | The instruction identifier. Unique within the portfolio. | 
**transaction_id** | **str** | The ID for the transaction being instructed. | 
**settlement_category** | **str** | A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | 
**instruction_type** | **str** | The type of instruction which can be Complete or CancelAutomatic. Complete means that the instruction is intended to completely settle a settlement bucket. CancelAutomatic means that it is intended to cancel Automatic settlement. Available values: Complete, CancelAutomatic, Partial. | [optional] 
**instrument_identifiers** | **Dict[str, Optional[str]]** | A set of instrument identifiers that can resolve the settlement instruction to a unique instrument. | 
**contractual_settlement_date** | **datetime** | The contractual settlement date. Used to match the instruction to the correct settlement bucket. Required when the portfolio&#39;s settlement method for the instruction&#39;s settlement category is Automatic, or when that category has an override settlement method, whatever value the override returns and whatever the transaction type. An instruction without the date is then refused. The date can be left out only when the settlement method for the category is Instructed and the category has no override settlement method. An instruction of type CancelAutomatic always needs the date, and it must equal the actual settlement date. A date that differs from the transaction&#39;s settlement date is accepted, but the instruction then does not match the settlement bucket and does not settle it. | [optional] 
**actual_settlement_date** | **datetime** | The date that settlement takes place. | 
**units** | **float** | The number of units for the instruction. | 
**sub_holding_key_overrides** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) | Allows one or more sub-holding keys to be overridden for any movement being settled by an instruction. Providing a key and value will set the sub-holding key to the specified value; Providing a key only will nullify the sub-holding key. Not referenced sub-holding keys will not be impacted.  | [optional] 
**custodian_account_override** | [**ResourceId**](ResourceId.md) |  | [optional] 
**instruction_to_portfolio_rate** | **float** | The exchange rate between the Settlement Instruction and Portfolio. | [optional] 
**settlement_in_lieu** | [**SettlementInLieu**](SettlementInLieu.md) |  | [optional] 
**properties** | [**List[PerpetualProperty]**](PerpetualProperty.md) | A list of unique settlement instruction properties and associated values to store for the instruction. Each property must be from the &#39;SettlementInstruction&#39; domain. | [optional] 
**apply_tolerance** | **bool** | Whether the portfolio&#39;s settlement tolerance may be applied to this instruction. If not provided, a new instruction defaults to true and an existing instruction keeps its current value. | [optional] 
## Example

```python
from lusid.models.settlement_instruction_request import SettlementInstructionRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

settlement_instruction_id: StrictStr = "example_settlement_instruction_id"
transaction_id: StrictStr = "example_transaction_id"
settlement_category: StrictStr = "example_settlement_category"
instruction_type: Optional[StrictStr] = "example_instruction_type"
instrument_identifiers: Dict[str, Optional[StrictStr]] = # Replace with your value
contractual_settlement_date: Optional[datetime] = # Replace with your value
actual_settlement_date: datetime = # Replace with your value
units: Union[StrictFloat, StrictInt] = # Replace with your value
sub_holding_key_overrides: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
custodian_account_override: Optional[ResourceId] = # Replace with your value
instruction_to_portfolio_rate: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
settlement_in_lieu: Optional[SettlementInLieu] = # Replace with your value
properties: Optional[List[PerpetualProperty]] = # Replace with your value
apply_tolerance: Optional[StrictBool] = # Replace with your value
apply_tolerance:Optional[StrictBool] = None
settlement_instruction_request_instance = SettlementInstructionRequest(settlement_instruction_id=settlement_instruction_id, transaction_id=transaction_id, settlement_category=settlement_category, instruction_type=instruction_type, instrument_identifiers=instrument_identifiers, contractual_settlement_date=contractual_settlement_date, actual_settlement_date=actual_settlement_date, units=units, sub_holding_key_overrides=sub_holding_key_overrides, custodian_account_override=custodian_account_override, instruction_to_portfolio_rate=instruction_to_portfolio_rate, settlement_in_lieu=settlement_in_lieu, properties=properties, apply_tolerance=apply_tolerance)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

