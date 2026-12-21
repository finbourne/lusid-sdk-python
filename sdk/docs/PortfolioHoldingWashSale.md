# PortfolioHoldingWashSale

What a holding of a portfolio elected into the UsWashSales loss deferral regime carries for tax beside its  book figures: the disallowed losses sitting in its shares, its tax cost, and the date the holding period of  those shares runs from. The holding's own cost and purchase date are not changed. All amounts are in the  portfolio currency.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adjustment** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**tax_cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**adjusted_units** | **float** |  | [optional] 
**adjusted_holding_start_date** | **datetime** |  | [optional] 
## Example

```python
from lusid.models.portfolio_holding_wash_sale import PortfolioHoldingWashSale
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

adjustment: Optional[CurrencyAndAmount] = None
tax_cost: Optional[CurrencyAndAmount] = # Replace with your value
adjusted_units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
adjusted_holding_start_date: Optional[datetime] = # Replace with your value
portfolio_holding_wash_sale_instance = PortfolioHoldingWashSale(adjustment=adjustment, tax_cost=tax_cost, adjusted_units=adjusted_units, adjusted_holding_start_date=adjusted_holding_start_date)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

