# RealisedGainLossWashSaleReplacement

The shares of one acquisition that replaced shares sold at a loss under the US wash sale rule, and the loss  moved into them.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wash_sale_id** | **str** |  | [optional] 
**transaction_id** | **str** |  | [optional] 
**tax_lot_id** | **str** |  | [optional] 
**acquisition_date** | **datetime** |  | [optional] 
**days_from_disposal** | **int** |  | [optional] 
**units** | **float** |  | [optional] 
**disallowed_loss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**adjusted_holding_start_date** | **datetime** |  | [optional] 
## Example

```python
from lusid.models.realised_gain_loss_wash_sale_replacement import RealisedGainLossWashSaleReplacement
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

wash_sale_id: Optional[StrictStr] = "example_wash_sale_id"
transaction_id: Optional[StrictStr] = "example_transaction_id"
tax_lot_id: Optional[StrictStr] = "example_tax_lot_id"
acquisition_date: Optional[datetime] = # Replace with your value
days_from_disposal: Optional[StrictInt] = # Replace with your value
days_from_disposal: Optional[StrictInt] = None
units: Optional[Union[StrictFloat, StrictInt]] = None
disallowed_loss: Optional[CurrencyAndAmount] = # Replace with your value
adjusted_holding_start_date: Optional[datetime] = # Replace with your value
realised_gain_loss_wash_sale_replacement_instance = RealisedGainLossWashSaleReplacement(wash_sale_id=wash_sale_id, transaction_id=transaction_id, tax_lot_id=tax_lot_id, acquisition_date=acquisition_date, days_from_disposal=days_from_disposal, units=units, disallowed_loss=disallowed_loss, adjusted_holding_start_date=adjusted_holding_start_date)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

