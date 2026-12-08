# SettlementInstructionRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**settlement_instruction_id** | **str** |  | 
**transaction_id** | **str** |  | 
**settlement_category** | **str** | Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | 
**instruction_type** | **str** | Available values: Complete, CancelAutomatic, Partial. | [optional] 
**instrument_identifiers** | **Dict[str, Optional[str]]** |  | 
**contractual_settlement_date** | **datetime** |  | [optional] 
**actual_settlement_date** | **datetime** |  | 
**units** | **float** |  | 
**sub_holding_key_overrides** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) |  | [optional] 
**custodian_account_override** | [**ResourceId**](ResourceId.md) |  | [optional] 
**instruction_to_portfolio_rate** | **float** |  | [optional] 
**settlement_in_lieu** | [**SettlementInLieu**](SettlementInLieu.md) |  | [optional] 
**properties** | [**List[PerpetualProperty]**](PerpetualProperty.md) |  | [optional] 
**apply_tolerance** | **bool** |  | [optional] 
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
units: Union[StrictFloat, StrictInt]
sub_holding_key_overrides: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
custodian_account_override: Optional[ResourceId] = # Replace with your value
instruction_to_portfolio_rate: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
settlement_in_lieu: Optional[SettlementInLieu] = # Replace with your value
properties: Optional[List[PerpetualProperty]] = None
apply_tolerance: Optional[StrictBool] = # Replace with your value
apply_tolerance:Optional[StrictBool] = None
settlement_instruction_request_instance = SettlementInstructionRequest(settlement_instruction_id=settlement_instruction_id, transaction_id=transaction_id, settlement_category=settlement_category, instruction_type=instruction_type, instrument_identifiers=instrument_identifiers, contractual_settlement_date=contractual_settlement_date, actual_settlement_date=actual_settlement_date, units=units, sub_holding_key_overrides=sub_holding_key_overrides, custodian_account_override=custodian_account_override, instruction_to_portfolio_rate=instruction_to_portfolio_rate, settlement_in_lieu=settlement_in_lieu, properties=properties, apply_tolerance=apply_tolerance)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

