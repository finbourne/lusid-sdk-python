# RealisedGainLossWashSale

The US wash sale figures the engine worked for a realised-gain/loss leg of a portfolio elected into the  UsWashSales loss deferral regime: the loss disallowed and the loss that stands, the tax cost and the tax gain  or loss, whether the figures can still change, and the parts of the leg with their holding period and the  shares that replaced them. The leg's own cost and realised figures are the book figures and are not changed.  All amounts are in the portfolio currency.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**disallowed_loss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**allowed_loss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**adjustment_released** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**tax_cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**tax_gain_loss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**status** | **str** | Available values: Final, Provisional. | [optional] 
**parts** | [**List[RealisedGainLossWashSalePart]**](RealisedGainLossWashSalePart.md) |  | [optional] 
## Example

```python
from lusid.models.realised_gain_loss_wash_sale import RealisedGainLossWashSale
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

disallowed_loss: Optional[CurrencyAndAmount] = # Replace with your value
allowed_loss: Optional[CurrencyAndAmount] = # Replace with your value
adjustment_released: Optional[CurrencyAndAmount] = # Replace with your value
tax_cost: Optional[CurrencyAndAmount] = # Replace with your value
tax_gain_loss: Optional[CurrencyAndAmount] = # Replace with your value
status: Optional[StrictStr] = "example_status"
parts: Optional[List[RealisedGainLossWashSalePart]] = None
realised_gain_loss_wash_sale_instance = RealisedGainLossWashSale(disallowed_loss=disallowed_loss, allowed_loss=allowed_loss, adjustment_released=adjustment_released, tax_cost=tax_cost, tax_gain_loss=tax_gain_loss, status=status, parts=parts)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

