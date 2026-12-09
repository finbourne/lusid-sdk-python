# RecResultSettlementActivityItem

A settlement-activity item within a rec result. Names the portfolio, the activity's instrument and the settled  transaction's resolved instrument alongside, for display.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**portfolio_display_name** | **str** | The display name of the item&#39;s portfolio, as it stood at the asAt the run read its data. Null where the run did not read it. | [optional] 
**activity_id** | **str** | The settlement activity identifier. | [optional] 
**activity_instrument_scope** | **str** | The scope of the settlement activity&#39;s instrument. Null where the source does not state one. | [optional] 
**activity_lusid_instrument_id** | **str** | The LUID of the settlement activity&#39;s instrument. Null where the source does not state it. | [optional] 
**activity_instrument_name** | **str** | The name of the settlement activity&#39;s instrument, as it stood at the asAt the run read its data. Null where the run did not resolve it. | [optional] 
**transaction_id** | **str** | The transaction identifier. | [optional] 
**transaction_instrument_scope** | **str** | The scope of the transaction&#39;s resolved instrument. Null where the source does not state one. | [optional] 
**transaction_lusid_instrument_id** | **str** | The LUID of the transaction&#39;s resolved instrument. Null where the source does not state it. | [optional] 
**transaction_instrument_name** | **str** | The name of the transaction&#39;s resolved instrument, as it stood at the asAt the run read its data. Null where the run did not resolve it. | [optional] 
**settlement_instruction_id** | **str** | The settlement instruction identifier. | [optional] 
**holding_impacts** | [**List[RecResultHoldingImpact]**](RecResultHoldingImpact.md) | The holdings, and where the source states them the tax lots, the item impacted. A distinct set ordered by holdingId, then taxLotId, then holdingType; may be empty. An input transaction has not run the movements engine and impacts nothing yet. | 
**item_type** | **str** | The polymorphic item-type discriminator: Holding, ValuedHolding, Transaction, SettlementActivity, RelationalDataPoint or the entity type of a LusidEntity rec. Names the item rather than the rec type: Holding and CashHolding recs produce Holding items, a Valuation rec produces ValuedHolding items, both transaction rec types produce Transaction items, and a relational dataset side produces RelationalDataPoint items whatever the rec type. A LusidEntity rec produces items of its entity type, for example Instrument items. Available values: SettlementActivity, Holding, Transaction, ValuedHolding, RelationalDataPoint, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | 
**rule_and_attribute_values** | **Dict[str, Optional[str]]** | The core rule, aggregate rule and supplemental attribute values for the item, keyed by name. | [optional] 
**writeback_suggestions** | [**List[WritebackSuggestion]**](WritebackSuggestion.md) | The writebacks suggested against this item, as configured by the matching ruleset&#39;s writebackConfigurations. Only ever populated on target-side items. Suggestions only: a user is expected to review them before acting. Required, but may be empty. | [readonly] 
## Example

```python
from lusid.models.rec_result_settlement_activity_item import RecResultSettlementActivityItem
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_id: ResourceId = # Replace with your value
portfolio_display_name: Optional[StrictStr] = "example_portfolio_display_name"
activity_id: Optional[StrictStr] = "example_activity_id"
activity_instrument_scope: Optional[StrictStr] = "example_activity_instrument_scope"
activity_lusid_instrument_id: Optional[StrictStr] = "example_activity_lusid_instrument_id"
activity_instrument_name: Optional[StrictStr] = "example_activity_instrument_name"
transaction_id: Optional[StrictStr] = "example_transaction_id"
transaction_instrument_scope: Optional[StrictStr] = "example_transaction_instrument_scope"
transaction_lusid_instrument_id: Optional[StrictStr] = "example_transaction_lusid_instrument_id"
transaction_instrument_name: Optional[StrictStr] = "example_transaction_instrument_name"
settlement_instruction_id: Optional[StrictStr] = "example_settlement_instruction_id"
holding_impacts: List[RecResultHoldingImpact] = # Replace with your value
item_type: StrictStr = "example_item_type"
rule_and_attribute_values: Optional[Dict[str, Optional[StrictStr]]] = # Replace with your value
writeback_suggestions: List[WritebackSuggestion] = # Replace with your value
rec_result_settlement_activity_item_instance = RecResultSettlementActivityItem(portfolio_id=portfolio_id, portfolio_display_name=portfolio_display_name, activity_id=activity_id, activity_instrument_scope=activity_instrument_scope, activity_lusid_instrument_id=activity_lusid_instrument_id, activity_instrument_name=activity_instrument_name, transaction_id=transaction_id, transaction_instrument_scope=transaction_instrument_scope, transaction_lusid_instrument_id=transaction_lusid_instrument_id, transaction_instrument_name=transaction_instrument_name, settlement_instruction_id=settlement_instruction_id, holding_impacts=holding_impacts, item_type=item_type, rule_and_attribute_values=rule_and_attribute_values, writeback_suggestions=writeback_suggestions)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

