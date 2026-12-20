# AmortisationComponents

An amount of amortisation and the components it falls under: premium, original issue discount, market discount and  acquisition premium. The components add up to the total.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**premium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**original_issue_discount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**market_discount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**acquisition_premium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
## Example

```python
from lusid.models.amortisation_components import AmortisationComponents
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

total: Optional[CurrencyAndAmount] = None
premium: Optional[CurrencyAndAmount] = None
original_issue_discount: Optional[CurrencyAndAmount] = # Replace with your value
market_discount: Optional[CurrencyAndAmount] = # Replace with your value
acquisition_premium: Optional[CurrencyAndAmount] = # Replace with your value
amortisation_components_instance = AmortisationComponents(total=total, premium=premium, original_issue_discount=original_issue_discount, market_discount=market_discount, acquisition_premium=acquisition_premium)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

