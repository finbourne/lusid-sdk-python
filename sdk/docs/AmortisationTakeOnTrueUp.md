# AmortisationTakeOnTrueUp

The true-up a reference amortised cost for a tax lot, such as another system's at take-on, makes on its date:  LUSID's amortised cost for the lot less the reference.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_lot_id** | **str** |  | [optional] 
**take_on_date** | **datetime** |  | [optional] 
**units** | **float** |  | [optional] 
**amortised_cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**reference_amortised_cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**true_up** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**true_up_portfolio_ccy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
## Example

```python
from lusid.models.amortisation_take_on_true_up import AmortisationTakeOnTrueUp
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

tax_lot_id: Optional[StrictStr] = "example_tax_lot_id"
take_on_date: Optional[datetime] = # Replace with your value
units: Optional[Union[StrictFloat, StrictInt]] = None
amortised_cost: Optional[CurrencyAndAmount] = # Replace with your value
reference_amortised_cost: Optional[CurrencyAndAmount] = # Replace with your value
true_up: Optional[CurrencyAndAmount] = # Replace with your value
true_up_portfolio_ccy: Optional[CurrencyAndAmount] = # Replace with your value
amortisation_take_on_true_up_instance = AmortisationTakeOnTrueUp(tax_lot_id=tax_lot_id, take_on_date=take_on_date, units=units, amortised_cost=amortised_cost, reference_amortised_cost=reference_amortised_cost, true_up=true_up, true_up_portfolio_ccy=true_up_portfolio_ccy)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

