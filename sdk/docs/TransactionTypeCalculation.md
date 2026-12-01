# TransactionTypeCalculation

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The type of calculation to perform | 
**side** | **str** | The side to which the calculation is applied. For a PriceComponents calculation, the optional gross side: the residual is that side&#39;s amount less the total of the price components. Omit it when the type has no residual, such as a distribution. | [optional] 
**formula** | **str** | The formula used to derive the total consideration amount when it is not provided on the transaction | [optional] 
**transaction_fee_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**transaction_fee_capitalisation** | [**TransactionFeeCapitalisation**](TransactionFeeCapitalisation.md) |  | [optional] 
**units** | **str** | The units the per-unit price component rates are multiplied by. Only valid on PriceComponents calculations. Available values: Transaction (the transaction&#39;s units, the default) or UnitsInIssue (the share class&#39;s units in issue at the valuation point). Available values: Transaction, UnitsInIssue. | [optional] 
## Example

```python
from lusid.models.transaction_type_calculation import TransactionTypeCalculation
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

type: StrictStr = "example_type"
side: Optional[StrictStr] = "example_side"
formula: Optional[StrictStr] = "example_formula"
transaction_fee_id: Optional[ResourceId] = # Replace with your value
transaction_fee_capitalisation: Optional[TransactionFeeCapitalisation] = # Replace with your value
units: Optional[StrictStr] = "example_units"
transaction_type_calculation_instance = TransactionTypeCalculation(type=type, side=side, formula=formula, transaction_fee_id=transaction_fee_id, transaction_fee_capitalisation=transaction_fee_capitalisation, units=units)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

