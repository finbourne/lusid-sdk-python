# SettlementConfigurationCategory

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** | The method of settlement for the movements of the relevant type(s). A value of Instructed means that such movements can only be settled with a SettlementInstruction. A value of Automatic means that such movements will settle automatically but a SettlementInstruction will still override automatic settlement. Available values: Automatic, Instructed. | [optional] 
**calculate_instruction_to_portfolio_rate** | **bool** | An optional flag that allows for the calculation of the instruction to portfolio rate for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] 
**calculate_in_lieu_settlement_amount** | **bool** | An optional flag that allows for the calculation of the in lieu amount for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] 
**method_override** | [**SettlementConfigurationMethodOverride**](SettlementConfigurationMethodOverride.md) |  | [optional] 
**calculate_trade_date_to_settlement_fx_pn_l** | **bool** | An optional flag that allows for the calculation of the in lieu amount for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] 
**tolerance** | [**SettlementConfigurationTolerance**](SettlementConfigurationTolerance.md) |  | [optional] 
**differences_handled_by** | **str** | What handles a difference between the amount due and the amount settled. Can be set on DeferredCashReceipt only. Defaults to SettlementTolerance if not specified. A tolerance cannot be set with a value of WhtReclaimLifecycle. A value given when the portfolio is created is recorded as chosen. On an update, a value is recorded as chosen only if it differs from the one in force. Available values: SettlementTolerance, WhtReclaimLifecycle. | [optional] 
## Example

```python
from lusid.models.settlement_configuration_category import SettlementConfigurationCategory
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

method: Optional[StrictStr] = "example_method"
calculate_instruction_to_portfolio_rate: Optional[StrictBool] = # Replace with your value
calculate_instruction_to_portfolio_rate:Optional[StrictBool] = None
calculate_in_lieu_settlement_amount: Optional[StrictBool] = # Replace with your value
calculate_in_lieu_settlement_amount:Optional[StrictBool] = None
method_override: Optional[SettlementConfigurationMethodOverride] = # Replace with your value
calculate_trade_date_to_settlement_fx_pn_l: Optional[StrictBool] = # Replace with your value
calculate_trade_date_to_settlement_fx_pn_l:Optional[StrictBool] = None
tolerance: Optional[SettlementConfigurationTolerance] = None
differences_handled_by: Optional[StrictStr] = "example_differences_handled_by"
settlement_configuration_category_instance = SettlementConfigurationCategory(method=method, calculate_instruction_to_portfolio_rate=calculate_instruction_to_portfolio_rate, calculate_in_lieu_settlement_amount=calculate_in_lieu_settlement_amount, method_override=method_override, calculate_trade_date_to_settlement_fx_pn_l=calculate_trade_date_to_settlement_fx_pn_l, tolerance=tolerance, differences_handled_by=differences_handled_by)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

