# ValuationPointSettlementActivity

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**journal_entry_action** | **str** | Default for activity settled in the period. Reversal and TrueUp for the correction of activity dated in a period accepted before it: what was reported and is no longer so, and what replaced it. Available values: Default, Reversal, TrueUp. | 
**accounting_date** | **datetime** | The activity date of a Default row. The start of the period a Reversal or TrueUp row is reported in. | 
**original_valuation_point_code** | **str** | The valuation point whose period contains the activity date of a Reversal or TrueUp row. Not populated for a Default row. | [optional] 
**correction_reason** | **str** | Why a Reversal or TrueUp row is reported: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAdded, EventAmended, EventCancelled or EntitlementChanged. EventAdded is an event that did not exist when the period was accepted, and EventAmended one that did and has changed since. Not populated for a Default row. Available values: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAmended, EventCancelled, EntitlementChanged, EventAdded. | [optional] 
**settlement_currency** | **str** | The ISO code of the currency the cash settled in. For a settlement in lieu this is the currency paid. | [optional] 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**settlement_activity** | [**SettlementActivity**](SettlementActivity.md) |  | 
**properties** | [**Dict[str, ModelProperty]**](ModelProperty.md) | The requested properties of the instrument the activity settles, and of its portfolio. Not populated when none are asked for. | [optional] 
## Example

```python
from lusid.models.valuation_point_settlement_activity import ValuationPointSettlementActivity
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

journal_entry_action: StrictStr = "example_journal_entry_action"
accounting_date: datetime = # Replace with your value
original_valuation_point_code: Optional[StrictStr] = "example_original_valuation_point_code"
correction_reason: Optional[StrictStr] = "example_correction_reason"
settlement_currency: Optional[StrictStr] = "example_settlement_currency"
portfolio_id: ResourceId = # Replace with your value
settlement_activity: SettlementActivity = # Replace with your value
properties: Optional[Dict[str, ModelProperty]] = # Replace with your value
valuation_point_settlement_activity_instance = ValuationPointSettlementActivity(journal_entry_action=journal_entry_action, accounting_date=accounting_date, original_valuation_point_code=original_valuation_point_code, correction_reason=correction_reason, settlement_currency=settlement_currency, portfolio_id=portfolio_id, settlement_activity=settlement_activity, properties=properties)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

