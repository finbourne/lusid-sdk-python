# RecognisedLotAmortisation

The amortisation one tax lot recognised on a recognition date, on the units it held, in the holding currency and  in the portfolio currency at its cost rate, with the lot's acquisition date and the cost of those units.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_lot_id** | **str** |  | [optional] 
**units** | **float** |  | [optional] 
**amortisation** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**amortisation_portfolio_ccy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**acquisition_date** | **datetime** |  | [optional] 
**cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**cost_portfolio_ccy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
## Example

```python
from lusid.models.recognised_lot_amortisation import RecognisedLotAmortisation
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

tax_lot_id: Optional[StrictStr] = "example_tax_lot_id"
units: Optional[Union[StrictFloat, StrictInt]] = None
amortisation: Optional[AmortisationComponents] = None
amortisation_portfolio_ccy: Optional[AmortisationComponents] = # Replace with your value
acquisition_date: Optional[datetime] = # Replace with your value
cost: Optional[CurrencyAndAmount] = None
cost_portfolio_ccy: Optional[CurrencyAndAmount] = # Replace with your value
recognised_lot_amortisation_instance = RecognisedLotAmortisation(tax_lot_id=tax_lot_id, units=units, amortisation=amortisation, amortisation_portfolio_ccy=amortisation_portfolio_ccy, acquisition_date=acquisition_date, cost=cost, cost_portfolio_ccy=cost_portfolio_ccy)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

