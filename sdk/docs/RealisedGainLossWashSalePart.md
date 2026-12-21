# RealisedGainLossWashSalePart

The shares of a realised-gain/loss leg that carried one wash sale adjustment and one holding period. A leg has  one part unless the tax lot it closed held shares that replaced an earlier loss beside shares that did not.  All amounts are in the portfolio currency.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**units** | **float** |  | [optional] 
**proceeds** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**book_cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**adjustment_released** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**released_wash_sale_id** | **str** |  | [optional] 
**tax_cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**disallowed_loss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**allowed_loss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**tax_gain_loss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**adjusted_holding_start_date** | **datetime** |  | [optional] 
**term** | **str** | Available values: Short, Long. | [optional] 
**status** | **str** | Available values: Final, Provisional. | [optional] 
**replacements** | [**List[RealisedGainLossWashSaleReplacement]**](RealisedGainLossWashSaleReplacement.md) |  | [optional] 
## Example

```python
from lusid.models.realised_gain_loss_wash_sale_part import RealisedGainLossWashSalePart
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

units: Optional[Union[StrictFloat, StrictInt]] = None
proceeds: Optional[CurrencyAndAmount] = None
book_cost: Optional[CurrencyAndAmount] = # Replace with your value
adjustment_released: Optional[CurrencyAndAmount] = # Replace with your value
released_wash_sale_id: Optional[StrictStr] = "example_released_wash_sale_id"
tax_cost: Optional[CurrencyAndAmount] = # Replace with your value
disallowed_loss: Optional[CurrencyAndAmount] = # Replace with your value
allowed_loss: Optional[CurrencyAndAmount] = # Replace with your value
tax_gain_loss: Optional[CurrencyAndAmount] = # Replace with your value
adjusted_holding_start_date: Optional[datetime] = # Replace with your value
term: Optional[StrictStr] = "example_term"
status: Optional[StrictStr] = "example_status"
replacements: Optional[List[RealisedGainLossWashSaleReplacement]] = None
realised_gain_loss_wash_sale_part_instance = RealisedGainLossWashSalePart(units=units, proceeds=proceeds, book_cost=book_cost, adjustment_released=adjustment_released, released_wash_sale_id=released_wash_sale_id, tax_cost=tax_cost, disallowed_loss=disallowed_loss, allowed_loss=allowed_loss, tax_gain_loss=tax_gain_loss, adjusted_holding_start_date=adjusted_holding_start_date, term=term, status=status, replacements=replacements)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

