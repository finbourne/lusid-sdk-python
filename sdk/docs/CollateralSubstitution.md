# CollateralSubstitution

A swap of collateral already posted for cheaper free collateral under one margin item: what to take back and what  to post in its place, with the daily cost before and after. Delivery never covers less than the recall. An item  the pass found no swap for is listed with the reason. Amounts are in the agreement's base currency.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **str** | The run whose allocation pass made the substitution. Filterable. | 
**outcome** | **str** | What the pass found: Swapped, NoPostedCollateral, NoFreeInventory, NoCheaperCollateral or BelowMinimum. Filterable. | 
**inventory_source** | **str** | Where the holdings were read from: RunStore for the proposal the run made. | 
**as_at** | **datetime** | The asAt the holdings and terms were read at. | 
**agreement_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**item** | **str** | The margin item the collateral is posted against. Filterable. | [optional] 
**counterparty** | [**CounterpartyIdentifier**](CounterpartyIdentifier.md) |  | [optional] 
**business_date** | **datetime** | The business date of the item&#39;s call, which a transaction for a line trades on. | [optional] 
**margin_account** | **str** | The code of the custodian account the item names for collateral we post, which a recall moves assets out of and a delivery moves them into. Null when the item names none. | [optional] 
**base_currency** | **str** | The agreement&#39;s base currency, which every amount is in. | 
**substituted_value** | **float** | The collateral value taken back, which the delivery replaces. Filterable. | 
**carry_before_per_day** | **float** | What the collateral posted under the item costs the fund a day before the swap, in the base currency. Filterable. | 
**carry_after_per_day** | **float** | What the collateral posted under the item costs a day after the swap, in the base currency. Filterable. | 
**saving_per_day** | **float** | What the swap saves a day: the carry before less the carry after. Zero when there is no swap. Filterable. | 
**recall** | [**List[CollateralAllocationLine]**](CollateralAllocationLine.md) | The posted assets to take back from the margin account, dearest first. | 
**deliver** | [**List[CollateralAllocationLine]**](CollateralAllocationLine.md) | The free assets to post in their place, cheapest first. Together they cover at least the value recalled. | 
**posted_excluded** | [**List[CollateralAllocationLine]**](CollateralAllocationLine.md) | Posted assets the swap could not consider, each with the constraint it failed. | 
## Example

```python
from lusid.models.collateral_substitution import CollateralSubstitution
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

run_id: StrictStr = "example_run_id"
outcome: StrictStr = "example_outcome"
inventory_source: StrictStr = "example_inventory_source"
as_at: datetime = # Replace with your value
agreement_id: Optional[ResourceId] = # Replace with your value
item: Optional[StrictStr] = "example_item"
counterparty: Optional[CounterpartyIdentifier] = None
business_date: Optional[datetime] = # Replace with your value
margin_account: Optional[StrictStr] = "example_margin_account"
base_currency: StrictStr = "example_base_currency"
substituted_value: Union[StrictFloat, StrictInt] = # Replace with your value
carry_before_per_day: Union[StrictFloat, StrictInt] = # Replace with your value
carry_after_per_day: Union[StrictFloat, StrictInt] = # Replace with your value
saving_per_day: Union[StrictFloat, StrictInt] = # Replace with your value
recall: List[CollateralAllocationLine] = # Replace with your value
deliver: List[CollateralAllocationLine] = # Replace with your value
posted_excluded: List[CollateralAllocationLine] = # Replace with your value
collateral_substitution_instance = CollateralSubstitution(run_id=run_id, outcome=outcome, inventory_source=inventory_source, as_at=as_at, agreement_id=agreement_id, item=item, counterparty=counterparty, business_date=business_date, margin_account=margin_account, base_currency=base_currency, substituted_value=substituted_value, carry_before_per_day=carry_before_per_day, carry_after_per_day=carry_after_per_day, saving_per_day=saving_per_day, recall=recall, deliver=deliver, posted_excluded=posted_excluded)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

